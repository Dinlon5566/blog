---
title: 透過 NS 懸空委派 (Dangling NS) 完成網域接管
date: 2026-11-29 13:36:19
tags:
  - DNS
  - 網域接管
excerpt: 本篇文章將從 DNS 的基本運作原理開始，介紹甚麼是 NS 懸空委派、漏洞形成的原因與可利用條件，最後實際操作展示如何完成網域接管。
categories: []
---
## 前言

大家好，我是 Dinlon OwO/

近期在研究一些關於台灣的資安議題時，發現了一些相對少見的漏洞類型。這些漏洞雖然並非新興的攻擊手法，但相關的中文技術文獻相對較少，因此希望透過文章的方式，記錄研究過程中所學習到的知識。

本篇文章所要介紹的是 NS 懸空委派（Dangling NS）。這類漏洞有趣的地方在於，攻擊者不需要取得目標網域的所有權，也不需要入侵任何伺服器，僅透過 DNS 委派關係中的配置設定，便有機會透過取得目標網域的解析控制權，以達成**網域接管**（Domain Takeover）。

本篇文章將從 DNS 的基本運作原理開始，介紹甚麼是 NS 懸空委派、漏洞形成的原因與可利用條件，最後實際操作展示如何完成網域接管。

如果你已經知道甚麼是 Dangling NS，[點我進入實驗段落](#實驗)。

## 原理說明

### DNS 解析流程

DNS（Domain Name System）是一套階層式的分散式資料庫，主要的工作是把人類好記的網域名稱轉換成機器使用的 IP 位址。資料以「紀錄」（Resource Record）的形式存放，其中最常見的是 A 紀錄與 AAAA 紀錄，分別把名稱對應到 IPv4 與 IPv6 位址。

一次 DNS 查詢會牽涉到兩種伺服器：

- **遞迴解析器（Recursive Resolver）**：替使用者跑完整個查詢流程並快取結果的伺服器，例如 ISP 提供的 DNS，或是 `8.8.8.8`、`1.1.1.1` 這類公共 DNS。
- **權威伺服器（Authoritative Name Server）**：實際存放紀錄的伺服器，只回答自己負責的範圍。

沒有任何一台伺服器擁有全世界的紀錄，因此解析器必須從根開始一層一層往下問。以查詢 `www.dinlon5566.com` 的 A 紀錄為例，在沒有快取的情況下，流程如下：

1. 使用者向遞迴解析器詢問 `www.dinlon5566.com` 的 A 紀錄。
2. 解析器詢問根伺服器。根伺服器不知道答案，但知道 `.com` 由哪些名稱伺服器負責，於是回覆這份名單。
3. 解析器詢問 `.com` 的伺服器。它同樣不知道答案，但知道 `dinlon5566.com` 由哪些名稱伺服器負責，於是回覆這份名單。
4. 解析器詢問 `dinlon5566.com` 的權威伺服器，取得 A 紀錄。
5. 解析器把答案回覆給使用者，並依照紀錄的 TTL 快取一段時間。

![DNS 解析流程](dns-resolution.svg)

第 2、3 步的回覆稱為轉介（referral）：上層伺服器告訴解析器下一步該去問誰。解析器把名單上的伺服器所回覆的內容當作權威答案。這個 "指路" 的機制就是 "委派" ，也是 Dangling NS 的根源。

### Zone 與委派

NS （Name Server）紀錄的用途，是指出某一段網域名稱由哪些名稱伺服器負責。上一節中根伺服器與 `.com` 伺服器所回覆的名單，就是一組 NS 紀錄。

要理解 NS 紀錄，得先區分網域（domain）與區域（zone）。網域是名稱空間中的一個節點加上其下的所有名稱，zone 則是其中由同一組權威伺服器管理的部分，兩者的範圍不一定相同。`dinlon5566.com` 的管理者可以把 `dnslab.dinlon5566.com` 這一段切出去，交給另一組名稱伺服器管理，此時 `dnslab.dinlon5566.com` 就成為一個獨立的 zone。這個動作稱為委派（delegation），做法是在父層 zone 中為子網域加上 NS 紀錄：

```
; dinlon5566.com zone（父層）
dnslab.dinlon5566.com.    3600    IN    NS    ns1.z-0.cc.
```

加上這筆紀錄之後，只要查詢的名稱是 `dnslab.dinlon5566.com` 或位於其下（例如 `app.dnslab.dinlon5566.com`），`dinlon5566.com` 的權威伺服器都不會自己回答，而是轉介到 `ns1.z-0.cc`。這些名稱最後解析到哪裡，完全由這台伺服器決定。

![image-20261129012956512](image-20261129012956512.png)

同一組 NS 紀錄其實會出現在兩個地方：

| | 父層 NS | 子層 NS |
|---|---|---|
| 存放位置 | 父層 zone（`dinlon5566.com`） | 子層 zone（`dnslab.dinlon5566.com`）的頂點 |
| 性質 | 委派資訊，非權威資料 | 權威資料 |
| 作用 | 告訴解析器去哪裡找子層 zone | 子層 zone 宣告自己的名稱伺服器 |

![Zone 與委派](zone-delegation.svg)

解析器要找到子層 zone，依靠的是父層 NS。而 DNS 協定並不會檢查父層 NS 所指向的伺服器是否存在、是否真的在為這個 zone 提供服務，也不會檢查父層與子層的 NS 是否一致。父層 zone 的管理者寫了什麼，解析器就照著走。

網域本身的委派也是同樣的道理，只是父層換成了頂級網域（TLD）：在註冊商後台設定的 Name Server，會被寫進 `.com` 這類 TLD 的 zone，成為 `dinlon5566.com` 的父層 NS。所以委派存在於兩個層級，一個是註冊商層級的整個網域，另一個是自己 zone 裡的子網域。

最後是膠合紀錄（glue record）。當 NS 所指向的主機名稱位於被委派的 zone 之內時會出現循環：要查 `ns1.dnslab.dinlon5566.com` 的位址，得先問 `dnslab.dinlon5566.com` 的名稱伺服器，也就是 `ns1.dnslab.dinlon5566.com` 自己。父層因此必須連同位址一併提供，這筆附帶的位址紀錄就是膠合紀錄：

```
; dinlon5566.com zone（父層）
dnslab.dinlon5566.com.        3600    IN    NS    ns1.dnslab.dinlon5566.com.
ns1.dnslab.dinlon5566.com.    3600    IN    A     192.0.2.53
```

反過來說，如果 NS 指向的是其他網域底下的主機名稱（如前面的 `ns1.z-0.cc`），就不需要膠合紀錄，解析器會另外去解析這個名稱。這代表 `dnslab.dinlon5566.com` 的解析結果取決於 `z-0.cc` 這個網域：誰控制了 `z-0.cc`，誰就能決定 `ns1.z-0.cc` 指向哪一台主機。

### 什麼是 Dangling NS

Dangling NS（NS 懸空委派）指的是：父層的委派還在，但 NS 所指向的名稱伺服器已經不再為這個 zone 提供服務。可能是 NS 的主機名稱已經無法解析，也可能是伺服器還在，但上面已經沒有這個 zone 的資料。

委派指向無法提供權威回應的伺服器，在 DNS 術語中稱為 lame delegation。單看這個狀態，後果只是解析失敗：使用者查詢 `dnslab.dinlon5566.com` 會得到 `SERVFAIL`。會落入這種狀態的多半是已經停用的子網域，所以管理者通常不會察覺。

問題在於 NS 所指向的目標能不能被其他人取得。如果可以，情況就從「解析失敗」變成「解析結果由他人決定」：

1. 攻擊者取得 NS 所指向的目標，例如註冊已經過期的 `z-0.cc`。
2. 攻擊者架設權威伺服器，讓 `ns1.z-0.cc` 指向它，並在上面建立 `dnslab.dinlon5566.com` 的 zone，內容自訂。
3. 解析器查詢 `dnslab.dinlon5566.com` 底下的名稱時，照著 `dinlon5566.com` 的父層 NS 被轉介到 `ns1.z-0.cc`，也就是攻擊者的伺服器。
4. 解析器把攻擊者的回覆當作權威答案，回給使用者並快取。

![正常委派、懸空委派與遭到接管的比較](dangling-ns.svg)

整個過程中，攻擊者沒有碰過受害者的任何系統。`dinlon5566.com` zone 裡的 NS 紀錄是管理者自己設定的，從頭到尾沒有被竄改，攻擊者只是成為了這筆紀錄所指向的對象。

### 影響

由於名稱可由任何人重新註冊。攻擊者只要註冊同名資源，就能完全控制回應給使用者的內容。過程不需入侵任何主機，機關端的伺服器與日誌也不會出現異常，因此難以察覺。

接管後可能造成以下影響：

1. **以官方網域進行釣魚與詐騙**：釣魚頁面的網址是貨真價實的官方子網域，還能配上有效的 TLS 憑證。使用者平常被教導用「看網址、看鎖頭」來辨識真偽，在這裡完全失效；以網域信譽為依據的過濾機制也比較不容易攔下。
2. **散布假訊息**：攻擊者可以用官方網域發布偽造的公告或新聞稿。連結在社群平台與通訊軟體上顯示的是官方網域，可信度遠高於一般的假網站。
3. **散布惡意程式**：把惡意檔案放在官方網域底下提供下載，或偽裝成軟體更新與表單附件。官方網域往往已經被列入組織的白名單，檔案比較容易通過網址過濾。
4. **竊取 Cookie 與劫持登入狀態**：如果主站把 cookie 的 `Domain` 設為父網域，瀏覽器造訪被接管的子網域時也會送出這些 cookie，攻擊者的伺服器可以直接收到，包含標記為 `HttpOnly` 的 cookie。反過來，子網域也能寫入作用於父網域的 cookie，用來覆蓋或固定使用者的工作階段。
5. **繞過既有安全機制**：許多防護是以「同一個網域底下的來源可以信任」為前提，例如 CORS 允許的來源、CSP 允許載入的來源，以及 OAuth 的 `redirect_uri` 白名單。只要規則寫的是 `*.dinlon5566.com` 這類萬用字元，被接管的子網域就自動落在信任範圍內。子網域與主站也屬於同一個站台（same-site），所以 `SameSite` cookie 的保護對它同樣不成立。
6. **偽造電子郵件**：攻擊者可以替這個子網域設定 MX、SPF、DKIM 與 DMARC 紀錄，因此能以 `@dnslab.dinlon5566.com` 收信與寄信，寄出的信件可以通過寄件者驗證。能收信也代表可以通過以電子郵件進行的帳號驗證與密碼重設。
7. **網域信譽受損**：子網域被用於上述濫用之後，可能被瀏覽器的安全瀏覽機制、郵件服務或威脅情資標記，連帶影響同一個網域下的正常服務。對機關而言，還要加上事後澄清與民眾信任的成本。

這類問題在現實中並不罕見。2017 年，研究員 Matthew Bryant 發現 `.io` 頂級網域的七台權威名稱伺服器當中，有四台所使用的網域可以被註冊，他註冊之後，理論上足以影響所有 `.io` 網域的解析。2024 年 Infoblox 與 Eclypsium 揭露的 Sitting Ducks 攻擊，利用的則是託管 DNS 服務上的懸空委派，估計自 2018 年以來已有超過三萬個網域遭到劫持。兩個案例的出處都列在文末的參考資料。

### 成因分類

**一、NS 指向的網域過期，可被重新註冊**

子網域曾經委派給自架的名稱伺服器，或是委派給廠商、舊品牌、被併購公司的網域，後來該網域沒有續約。任何人只要重新註冊這個網域，就能決定其下的主機名稱指向哪裡，也就取得了名稱伺服器的身分。

這種情況的特徵是查詢 NS 的主機名稱會得到 `NXDOMAIN`，而且該網域處於可註冊的狀態。本文的實驗示範的就是這個類型。

**二、託管 DNS 服務上的 zone 被刪除，委派卻沒有移除**

子網域委派給雲端的託管 DNS 服務，專案結束後刪除了服務上的 zone，卻忘了移除父層的 NS 紀錄。此時 NS 的主機名稱仍然可以解析，伺服器也還在運作，只是對這個 zone 的查詢會回覆 `REFUSED` 或 `SERVFAIL`。

託管 DNS 的名稱伺服器由眾多客戶共用，因此攻擊者可以用自己的帳號在同一家服務商建立同名的 zone。只要這個 zone 被放到父層 NS 所列的其中一台伺服器上，該伺服器就會開始以攻擊者的內容回應。有些服務商讓所有客戶共用同一組名稱伺服器，建立同名的 zone 就會命中；有些則是從伺服器池中分配（例如 Amazon Route 53 會為每個 zone 分配四台名稱伺服器），攻擊者必須反覆建立 zone，直到分配到相同的伺服器為止。

這個類型能否利用取決於服務商的防護，例如要求驗證網域所有權，或是避免同名的 zone 被分配到相同的伺服器。各家做法不同，也會隨時間調整，需要個別確認。社群維護的 can-i-take-over-dns 專案整理了各服務商的狀況，可以作為參考。

**三、NS 紀錄打錯字**

設定委派時把名稱伺服器的網域打錯，而打錯後的網域剛好沒有人註冊。這種情況本質上與第一種相同，差別在於它從設定的那一刻起就是懸空的。它通常只發生在多筆 NS 當中的一筆，其餘的 NS 正常運作，服務看起來沒有異狀，所以可以存在很久而沒有人發現。

除了以上三種，NS 主機名稱的 A 紀錄指向已釋出的雲端 IP 也會造成類似的問題，但攻擊者必須取得同一個 IP 位址，難度高出許多，本文不另外討論。

### 可利用條件與限制

Dangling NS 要能夠被利用，必須同時滿足三個條件：

1. 父層的委派仍然存在。
2. 委派中至少有一筆 NS 所指向的目標已經失效。
3. 失效的目標可以被攻擊者取得。

第三點是關鍵。如果名稱伺服器只是暫時故障，或網域雖然過期但還在贖回期（Redemption Grace Period）內、尚未開放註冊，都只是 lame delegation，不構成接管。

即使三個條件都成立，實際影響還會受到以下幾個因素左右。

**影響範圍限於被委派的 zone**

攻擊者取得的是被委派出去的那個 zone，也就是 `dnslab.dinlon5566.com` 及其下的所有名稱，而不是整個 `dinlon5566.com`。只有當懸空的是註冊商層級的 NS 時，受影響的才會是整個網域。

**只有部分 NS 懸空時，接管是機率性的**

一個 zone 通常會有兩筆以上的 NS。如果只有其中一筆懸空，解析器仍會在所有 NS 之間挑選（挑選方式依實作而異，多半會參考回應時間），所以只有一部分的查詢會送到攻擊者的伺服器。

不過這不代表影響有限。攻擊者可以為回覆的紀錄設定很長的 TTL，讓命中的結果在解析器的快取中停留更久。攻擊者的伺服器也可以在回覆中宣告自己是這個 zone 唯一的名稱伺服器；子層 NS 屬於權威資料，可信度高於父層的委派資訊，部分解析器會用它取代快取中的 NS 名單，之後的查詢便全數送往攻擊者的伺服器，直到快取過期。

**DNSSEC**

如果父層 zone 有簽署，而且為這個委派放了 DS 紀錄，會進行驗證的解析器就會要求子層的回覆帶有與 DS 相符的簽章。攻擊者沒有對應的私鑰，回覆會驗證失敗，使用者得到的是 `SERVFAIL` 而不是攻擊者的紀錄。

但這層保護有兩個前提。第一，解析器必須啟用 DNSSEC 驗證。第二，委派必須有 DS 紀錄。父層的 NS 紀錄本身不會被簽署，如果委派沒有搭配 DS，即使父層 zone 有簽署，解析器也會把子層視為未簽署的 zone 而直接接受回覆。

**快取與 TTL**

接管不會立刻對所有人生效。解析器可能還快取著先前的失敗結果，例如 NS 主機名稱不存在的 `NXDOMAIN`，要等這些快取過期之後才會重新查詢。同樣地，受害者移除懸空的 NS 紀錄之後，攻擊者的紀錄也還會留在各地解析器的快取裡，直到 TTL 到期為止。

### 與 Dangling CNAME 的差異

提到子網域接管（Subdomain Takeover），多數人想到的是 Dangling CNAME：CNAME 指向一個已經被刪除的雲端服務資源，攻擊者重新建立同名的資源，就能在這個主機名稱上放置自己的內容。Dangling NS 的概念相近，但取得的權限高出一個層級。

| | Dangling CNAME | Dangling NS |
|---|---|---|
| 懸空的對象 | CNAME 指向的服務資源 | NS 指向的名稱伺服器 |
| 攻擊者取得的 | 單一主機名稱上的服務內容 | 整個被委派 zone 的解析權 |
| 可控制的 DNS 紀錄 | 無 | 任意類型（A、AAAA、MX、TXT、CAA 等） |
| 影響的名稱 | 該主機名稱 | 該 zone 及其下的所有名稱，並可任意新增 |
| 能做的事 | 受限於該服務平台提供的功能 | 幾乎不受限，攻擊者就是權威伺服器 |

Dangling CNAME 的攻擊者只能控制一個主機名稱背後的服務，能做什麼取決於服務平台。Dangling NS 的攻擊者控制的是 DNS 本身，因此可以把名稱指向任何主機、設定 MX 紀錄接收郵件、通過以 TXT 紀錄進行的網域所有權驗證，也能通過憑證機構的 DNS 驗證，取得包含萬用字元在內的有效 TLS 憑證。實驗的「接管後的影響」一節會示範其中一部分。

兩者的偵測方式也不同。Dangling CNAME 通常能從服務平台的錯誤頁面辨識，Dangling NS 則沒有網頁可看，只會表現為解析失敗，必須從 DNS 的回應碼與委派鏈來判斷，這也是它較少被注意到的原因之一。

## 實驗

### 實驗架構與角色

這次實驗用到兩個網域與一台主機。

| 角色 | 實驗中的對應 | 說明 |
|---|---|---|
| 受害網域 | `dinlon5566.com` | DNS 代管在 Cloudflare |
| 被委派的子網域 | `dnslab.dinlon5566.com` | 以 NS 紀錄委派給 `ns1.z-0.cc` |
| NS 網域 | `z-0.cc` | 扮演「已經過期、可被註冊」的網域，同樣放在 Cloudflare |
| 攻擊者主機 | `139.162.21.130` | Linode 上的 VPS，系統為 Ubuntu 24.04 |

每個域名 8 美元，VPS 選用 Share CPU 1 GB ，總價格約 18 USD。另外請不要攻擊真實網域。

在本次實驗中，`dinlon5566.com` 把 `dnslab` 委派給 `ns1.z-0.cc`，而 `ns1.z-0.cc` 背後是誰，決定了這個子網域的解析結果。

以下的指令都是在 VPS 上以 root 身分執行。

### 準備實驗材料

- 兩個網域：一個當受害網域，一個當 NS 網域。兩個我都放在 Cloudflare 管理 DNS。
- 一台有公開 IP 的主機或 VPS，這裡用的是 Linode。主機的防火牆需要開放 53（TCP 與 UDP）供 DNS 使用，以及 80 與 443 供後面的網站與憑證申請使用。
- 在 VPS 上下載查詢工具 `dig`：

```
apt update
apt install -y bind9-dnsutils
dig -v
```

### 建立漏洞環境

第一步是做出一個懸空的委派。在 `dinlon5566.com` 的 DNS 設定中新增一筆 NS 紀錄，把 `dnslab` 委派給 `ns1.z-0.cc`：

![在 Cloudflare 新增 dnslab 的 NS 紀錄](image-20261129012956512.png)

此時 `z-0.cc` 底下並沒有 `ns1` 這筆紀錄，所以 `ns1.z-0.cc` 無法解析，委派就處於懸空狀態。

真實的案例中，懸空通常是整個 NS 網域過期而且沒有人註冊。這裡的 `z-0.cc` 已在我名下，只是 `ns1` 紀錄不存在，因此對解析器來說兩者的結果都是找不到名稱伺服器。

### 偵查

從外部看，懸空委派的第一個徵兆是解析失敗。直接查詢這個子網域，回應的 `status` 會是 `SERVFAIL`。

```
dig dnslab.dinlon5566.com
```

(這邊忘記截圖，所以用另外一個網域 QQ)

![image-20261129131916924](image-20261129131916924.png)

`SERVFAIL` 只代表解析過程出了問題，要知道問題出在哪裡，得沿著委派鏈往上查。先找出父層網域的名稱伺服器：

```
dig NS dinlon5566.com
```

![查詢 dinlon5566.com 的 NS 紀錄](image-20261129112446962.png)

`dinlon5566.com` 由 Cloudflare 的兩台名稱伺服器負責。接著直接詢問其中一台，並加上 `+norecurse` 要求它只回答自己知道的內容：

```
dig @armfazh.ns.cloudflare.com. dnslab.dinlon5566.com NS +norecurse
```

![向父層的權威伺服器查詢 dnslab 的 NS 紀錄](image-20261129112515918.png)

回應中有兩個重點：

- `flags` 裡沒有 `aa`，而且 NS 紀錄出現在 AUTHORITY SECTION 而不是 ANSWER SECTION，表示這是一筆轉介，也就是原理章節提到的父層 NS。
- 委派的對象是 `ns1.z-0.cc`。

最後用 `+trace` 從根開始走完整個解析流程：

```
dig +trace dnslab.dinlon5566.com
```

![dig +trace 的完整輸出](image-20261129112604841.png)

關鍵在輸出的最後一段：`dinlon5566.com` 的權威伺服器把查詢轉介到 `ns1.z-0.cc`，但 `dig` 找不到這個名稱的位址，解析到此中斷。委派存在，而名稱伺服器不存在，因此我們確定這就是懸空委派。

這段輸出還透露了另一件事。`dinlon5566.com` 在 `.com` 有 DS 紀錄，代表這個網域啟用了 DNSSEC；但 `dnslab.dinlon5566.com` 的 NSEC 紀錄所列的類型只有 `NS RRSIG NSEC`，沒有 DS，表示父層並沒有為這個委派建立信任鏈。這正是「父層有簽署、委派卻沒有搭配 DS」的情況，DNSSEC 在這裡不提供任何保護( 部分單位會將此視為已受保護而駁回通報 )。

最後要確認的是可利用條件中的第三點：NS 所指向的網域能不能被取得。真實情況下可以查詢 `ns1.z-0.cc` 是否回覆 `NXDOMAIN`，再用 whois（需另外安裝 `whois` 套件）或註冊商的搜尋功能確認 `z-0.cc` 是否開放註冊：

```
dig ns1.z-0.cc
whois z-0.cc
```

不過 `z-0.cc` 本來就是我的網域，所以這一步直接視為已經取得。

### 網域接管

**1. 讓 `ns1.z-0.cc` 指向自己的主機**

取得 `z-0.cc` 之後，在它的 DNS 設定中新增一筆 A 紀錄，把 `ns1` 指向 VPS 的 IP。如果目標的委派列了兩筆以上的 NS，而且都在這個網域底下，就為每個名稱各建立一筆指向同一個 IP 的紀錄。

![在 z-0.cc 新增 ns1 的 A 紀錄](image-20261129112757422.png)

使用 Cloudflare 的話，Proxy 狀態必須關閉（僅 DNS 的灰雲）。若開啟 Proxy ，這個名稱會解析到 Cloudflare 的位址，而 Cloudflare 不會轉送 53 連接埠的 DNS 流量，查詢就到不了我們的主機。

**2. 安裝 BIND**

```
apt install -y bind9
```

**3. 設定為純權威伺服器**

```
vim /etc/bind/named.conf.options
```

```
options {
    directory "/var/cache/bind";
    recursion no;
    allow-query { any; };
    listen-on { any; };
    listen-on-v6 { any; };
};
```

`recursion no` 讓這台伺服器只回答自己負責的 zone，不替別人做遞迴查詢，避免成為開放式解析器被用於反射式DDOS。

**4. 宣告負責的 zone**

```
vim /etc/bind/named.conf.local
```

加入：

```
zone "dnslab.dinlon5566.com" {
    type primary;
    file "/etc/bind/db.dinlon5566";
};
```

**5. 撰寫 zone 檔**

```
vim /etc/bind/db.dinlon5566
```

內容如下，`139.162.21.130` 請換成自己主機的 IP。注意結尾帶點的名稱（例如 `ns1.z-0.cc.`），少了這個點，BIND 會在後面接上 zone 的名稱：

```
$TTL 60
@   IN SOA ns1.z-0.cc. admin.dnslab.dinlon5566.com. (
        2026120101 ; serial
        3600       ; refresh
        600        ; retry
        1209600    ; expire
        60 )       ; negative TTL
    IN NS   ns1.z-0.cc.
    IN A    139.162.21.130
    IN TXT  "Dangling NS POC"
www IN A    139.162.21.130
```

這個 zone 的內容完全由我們決定。這裡放了三筆紀錄：zone 頂點的 A 紀錄與 TXT 紀錄，以及 `www` 的 A 紀錄。

**6. 檢查並啟動**

```
named-checkconf
named-checkzone dnslab.dinlon5566.com /etc/bind/db.dinlon5566
systemctl restart named
```

兩個檢查指令都沒有錯誤才重啟；`named-checkzone` 最後應該印出 `OK`。

![named-checkzone 的檢查結果](image-20261129113841483.png)

**7. 驗證**

```
dig @127.0.0.1 dnslab.dinlon5566.com
dig @8.8.8.8 dnslab.dinlon5566.com TXT
```

第一個指令直接詢問本機的 BIND，`flags` 裡要有 `aa`，代表這是權威回答：

![向本機 BIND 查詢的結果](image-20261129113900052.png)

第二個指令透過 Google 的公共 DNS 查詢。如果還是 `SERVFAIL` 就等一分鐘再試，或改用 `@1.1.1.1`：

![透過 8.8.8.8 查詢 TXT 紀錄的結果](image-20261129113944319.png)

Google 的公共 DNS 回覆了我們寫在 zone 檔裡的 TXT 紀錄，代表一般的遞迴解析器現在都會把 `dnslab.dinlon5566.com` 的查詢送到我們的主機。`8.8.8.8` 是會驗證 DNSSEC 的解析器，它照樣接受了這個回覆，也印證了偵查階段的觀察。

從攻擊者的角度來看，整個過程不需要碰 `dinlon5566.com` 的 DNS 管理介面，也不需要修改它的任何紀錄。

### 接管後的影響

取得解析權之後，最直接的利用方式是在這個子網域上架設網站，並為它申請有效的 TLS 憑證。

**1. 安裝 Caddy**

Caddy 是會自動申請與更新憑證的網頁伺服器，預設使用 Let's Encrypt 與 ZeroSSL 兩家憑證機構，其中一家申請失敗時會改用另一家。

```
apt install -y caddy
```

**2. 準備示範頁面**

```
mkdir -p /var/www/dinlon5566
vim /var/www/dinlon5566/index.html
```

```
<!doctype html>
<meta charset="utf-8">
<title>This domain has been seized</title>
<h1>This domain has been seized</h1>
<p>Dangling NS 網域接管實驗示範頁</p>
```

**3. 設定 Caddy**

```
vim /etc/caddy/Caddyfile
```

把整個檔案改成以下內容，`email` 換成自己的信箱：

```
{
	email me@example.com
}

dnslab.dinlon5566.com, www.dnslab.dinlon5566.com {
	root * /var/www/dinlon5566
	file_server
}
```

**4. 套用設定並等待憑證**

```
caddy validate --config /etc/caddy/Caddyfile
systemctl reload caddy
journalctl -u caddy -f
```

等到日誌出現 `certificate obtained successfully` 就可以按 `Ctrl+C` 離開，通常不到一分鐘。

Caddy 預設以 HTTP-01 或 TLS-ALPN-01 的方式通過憑證機構的驗證，這兩種方式都只要求名稱解析到申請者的主機，而解析結果現在由我們決定。如果改用 DNS-01 驗證，還能申請 `*.dnslab.dinlon5566.com` 的萬用字元憑證，本文不另外示範。

**5. 驗證**

```
curl -sI https://dnslab.dinlon5566.com
```

```
HTTP/2 200 
accept-ranges: bytes
alt-svc: h3=":443"; ma=2592000
content-type: text/html; charset=utf-8
etag: "tp8vnh4m"
last-modified: Sun, 29 Nov 2026 03:42:53 GMT
server: Caddy
content-length: 166
date: Sun, 29 Nov 2026 03:58:49 GMT
```

回應是 `HTTP/2 200`。再用瀏覽器打開 `https://dnslab.dinlon5566.com` 並檢視憑證，可以看到憑證發給 `dnslab.dinlon5566.com`，這次的簽發者是 ZeroSSL：

![瀏覽器中的示範頁面與憑證資訊](image-20261129115711949.png)

瀏覽器沒有任何警告。對訪客來說，這就是一個位於 `dinlon5566.com` 底下、擁有合法憑證的網站。

**憑證透明度紀錄**

每一張公開簽發的憑證都會登記在憑證透明度（Certificate Transparency）紀錄中，任何人都能查詢。這也是防守方發現子網域被接管的線索之一：如果自己的網域底下出現了不是自己申請的憑證，就值得追查。過去我常用 crt.sh 查詢，但這幾年服務不太穩定，所以這裡改用 CertKit 的 CT log 搜尋工具：

https://www.certkit.io/tools/ct-logs/?query=dinlon5566.com

![CT log 中 dinlon5566.com 的憑證紀錄](image-20261129115943350.png)

框起來的兩筆，就是剛才 Caddy 為 `dnslab.dinlon5566.com` 與 `www.dnslab.dinlon5566.com` 申請的憑證。

**其他影響**

網站與憑證只是其中一種利用方式。控制一個 zone 的解析權之後，還能做到以下幾件事，本文沒有實際示範：

- **接收郵件**：設定 MX 紀錄，就能收到寄往 `@dnslab.dinlon5566.com` 的信件，可用來通過以電子郵件進行的驗證流程。
- **存取父網域的 cookie**：如果網站把 cookie 的 `Domain` 設為 `dinlon5566.com`，瀏覽器在造訪 `dnslab.dinlon5566.com` 時也會帶上這些 cookie；子網域上的頁面同樣可以寫入作用於父網域的 cookie。
- **繞過以網域為準的白名單**：CORS、CSP 或 OAuth 的 `redirect_uri` 如果信任 `*.dinlon5566.com`，被接管的子網域就落在信任範圍內。

### 實驗後清理

實驗結束後記得把環境復原：

1. 在 `dinlon5566.com` 的 DNS 設定中刪除 `dnslab` 的 NS 紀錄。這才是真正的修補，委派消失之後，名稱伺服器回覆什麼都不再有影響。
2. 刪除 `z-0.cc` 的 `ns1` A 紀錄，並停用 VPS 上的服務：

```
systemctl disable --now named caddy
```

3. 已經簽發的憑證不會因為環境拆除而失效，會持續有效到到期日為止。有需要的話，可以向憑證機構申請撤銷。

## 防禦與偵測

Dangling NS 的成因是「委派還在，但被委派的對象已經不在」，所以防禦的重點不在伺服器，而在 DNS 紀錄的生命週期管理。

### 預防

- **下線時先移除委派，再處理名稱伺服器。** 順序很重要：先刪除父層的 NS 紀錄，確認生效之後，才刪除託管服務上的 zone、關閉名稱伺服器或放棄網域。順序反過來，中間就會出現一段懸空的時間。
- **把 NS 所指向的網域視為關鍵資產。** 只要還有委派指向它，這個網域就不能到期。為它開啟自動續約，並把到期日納入監控。機關更名、整併或更換廠商時，舊網域上是否還掛著委派，是最容易被忽略的地方。
- **盡量委派到自己能控管的名稱伺服器。** 把子網域委派給外部廠商的網域，等於把這個子網域的安全性交給對方的續約紀律。
- **為委派建立 DNSSEC 信任鏈。** 父層 zone 有簽署時，替子層 zone 一併簽署，並在父層放上 DS 紀錄，會驗證的解析器就不會接受攻擊者的回覆。這只能降低影響，不能取代移除懸空的委派，因為並非所有解析器都會驗證。
- **不要把 CAA 當成防線。** 憑證機構檢查 CAA 時是從申請的名稱開始往上找，而被接管的子網域本身就在攻擊者的 zone 裡，攻擊者可以自行設定 CAA 紀錄，父網域的 CAA 限制不會生效。

### 偵測

**1. 盤點 zone 中的委派**

從 DNS 代管平台匯出所有紀錄，找出名稱不是 zone 頂點的 NS 紀錄，這些就是對外的委派。

**2. 逐一檢查每台名稱伺服器**

對委派中的每一台名稱伺服器，直接詢問它是否真的在為這個 zone 提供權威回應：

```
dig @ns1.z-0.cc dnslab.dinlon5566.com SOA +norecurse
```

正常的結果是 `status: NOERROR`，而且 `flags` 中帶有 `aa`。出現以下情況就需要處理：

| 現象 | 可能的原因 |
|---|---|
| 名稱伺服器的主機名稱無法解析 | NS 網域過期，或主機紀錄已被刪除 |
| 回覆 `REFUSED` 或 `SERVFAIL` | 伺服器上已經沒有這個 zone |
| 有回覆，但 `flags` 中沒有 `aa` | 伺服器不認為自己負責這個 zone |
| 逾時沒有回應 | 伺服器已下線 |
| 有權威回覆，但內容不是自己設定的 | 可能已經遭到接管 |

**3. 確認 NS 網域的註冊狀態**

對每個 NS 所在的網域查詢 whois，確認它仍在自己或可信任的廠商名下，並記錄到期日。

**4. 自動化與持續監控**

委派數量多的時候，可以把上述檢查寫成排程定期執行，或使用現成的開源工具。例如 dnsReaper 能從 Cloudflare、Route 53 等平台讀取紀錄，並比對已知的接管特徵。

另一個事後的線索是憑證透明度紀錄。如實驗所示，攻擊者為子網域申請憑證時一定會留下公開紀錄，訂閱自己網域的 CT 紀錄，在出現不是自己申請的憑證時收到通知，是發現接管的有效方式。

### 修補建議

1. 若該網域已不再使用，請 移除 NS 委派。若仍在使用，請改委派到機關可自行控管的 DNS 伺服器。

2. 不建議只靠搶先註冊網域來修補。這樣仍然依賴第三方網域持續續約，請更正委派。

3. 檢查是否有外部服務帳號是以 @受影響網域 信箱註冊。

4. 定期盤點所有指向外部網域的 NS 委派，檢查這些網域是否仍有效、是否即將到期。

   

## 後記

撰寫這篇文章的原因，其實是我近期看到相關案例後，在想台灣是否有沒有類似的情況發生。透過一些調查後，發現其實有不少台灣的網域是出現懸空的情況，其中有不少來自政府的相關網域；除此之外，還有金融業者、科技業等網域出現配置錯誤的相關情況。大部分的情況是指向的網域過期，還有少部分打錯 ( 如 .net 打成 .ne )。

在確認後，我們將會向 HITCON ZD 通報，只希望這通報不要害我被告 XD。

https://zeroday.hitcon.org/vulnerability/ZD-2026-01460

## 參考資料

**規範文件**

- [RFC 1034：Domain Names - Concepts and Facilities](https://www.rfc-editor.org/rfc/rfc1034)
- [RFC 1035：Domain Names - Implementation and Specification](https://www.rfc-editor.org/rfc/rfc1035)
- [RFC 2181：Clarifications to the DNS Specification](https://www.rfc-editor.org/rfc/rfc2181)
- [RFC 4035：Protocol Modifications for the DNS Security Extensions](https://www.rfc-editor.org/rfc/rfc4035)
- [RFC 8659：DNS Certification Authority Authorization (CAA) Resource Record](https://www.rfc-editor.org/rfc/rfc8659)
- [RFC 9499：DNS Terminology](https://www.rfc-editor.org/rfc/rfc9499)

**研究與案例**

- Matthew Bryant，[The Orphaned Internet – Taking Over 120K Domains via a DNS Vulnerability in AWS, Google Cloud, Rackspace and Digital Ocean](https://thehackerblog.com/the-orphaned-internet-taking-over-120k-domains-via-a-dns-vulnerability-in-aws-google-cloud-rackspace-and-digital-ocean/)，2016
- Matthew Bryant，[The .io Error – Taking Control of All .io Domains With a Targeted Registration](https://thehackerblog.com/the-io-error-taking-control-of-all-io-domains-with-a-targeted-registration/)，2017
- Eclypsium，[Ducks Now Sitting (DNS): Internet Infrastructure Insecurity](https://eclypsium.com/blog/ducks-now-sitting-dns-internet-infrastructure-insecurity/)，2024
- Daiping Liu、Shuai Hao、Haining Wang，[All Your DNS Records Point to Us: Understanding the Security Threats of Dangling DNS Records](https://doi.org/10.1145/2976749.2978387)，ACM CCS 2016
- Gautam Akiwate 等，[Unresolved Issues: Prevalence, Persistence, and Perils of Lame Delegations](https://doi.org/10.1145/3419394.3423623)，ACM IMC 2020
- ProjectDiscovery，[Guide to DNS Takeovers](https://projectdiscovery.io/blog/guide-to-dns-takeovers/)

**工具與文件**

- [can-i-take-over-dns](https://github.com/indianajson/can-i-take-over-dns)：各 DNS 服務商是否可被接管的社群整理
- [dnsReaper](https://github.com/punk-security/dnsReaper)：開源的子網域接管掃描工具
- Microsoft Learn，[Prevent dangling DNS entries and avoid subdomain takeover](https://learn.microsoft.com/azure/security/fundamentals/subdomain-takeover)
- Caddy，[Automatic HTTPS](https://caddyserver.com/docs/automatic-https)
- Let's Encrypt，[Challenge Types](https://letsencrypt.org/docs/challenge-types/)
- CertKit，[CT Log Search](https://www.certkit.io/tools/ct-logs/)
