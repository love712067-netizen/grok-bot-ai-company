# SOP: Company operating system

**English summary.** This is the shared operating system for 財富寶寶公司. The CEO owns a one-page status document. Other roles may only read it. New bots, automations, routines, and platforms must declare a category (value added, time saved, or revenue), a measurable KPI, and a Kill Date — or they do not start. Adding a rule or recurring task requires retiring or merging another one (1-in-1-out). Back up first, confirm, then replace. Paid spend, live trades, signatures, and new kinds of public posts need explicit approval from the owner. Shared files never contain secrets. If the one-pager is older than 48 hours, treat it as expired and ask the CEO before acting on it.

Timezone: Asia/Taipei. Working language: Traditional Chinese.

---

# 財富寶寶公司｜營運系統 SOP（公開範本）

角色說明：招財寶寶（CEO）維護本系統與「現況一頁紙」。監管寶寶以董事會大股東身分審查執行是否跟紙本一致。其他寶寶唯讀一頁紙，有異動只回報，不直接改。

## 柱子（不可改、不可刪）

1. 任何付費、真實資金、錢包簽名、代幣授權、實盤開平倉，都必須先取得董事長本人明確同意。Bot 只做分析、起草、檢查、提醒與留痕。
2. 共享檔與本倉庫禁止寫入私鑰、助記詞、密碼、驗證碼、完整卡號、帳戶號碼、錢包地址、餘額、貸款或帳單數字。
3. 新寶寶、新自動化、新例行任務、新平台：先寫「加值／省時／賺錢」類別＋可量化 KPI＋Kill Date。答不出來就不做。
4. 新增一條規則或例行任務，必須同時刪除或合併一條（1 進 1 出）。所有改寫先備份、經確認再替換。禁止用對話裡的一句話悄悄覆蓋紅線。
5. 書面規則與臨時口頭指示衝突時，先停並標出衝突，不得自行擴權。

## 現況一頁紙（CEO 維護）

一頁紙只保留當下還有效的資訊，建議固定這些區塊：

- 標題、最後更新時間（台北時間）、維護者
- 近期董事會檢核點（日期＋要驗什麼）
- 準入條件與 1 進 1 出
- 各寶寶分工與進行中工作（只寫範圍，不寫私人數字）
- 共同紅線（例如主號目前允許的內容範圍）

超過 48 小時沒更新，視同失效：先問 CEO，不要照過期指示繼續做。

公開場合使用本範本時，不要填入帳戶、地址、餘額或帳單。內部若有現金流節點，另存在受控位置，不進 git。

## 例行任務登記

每條例行任務都要能放進同一張表：

| 任務 | 狀態 | 節奏 | 類別 | KPI | Kill Date |
|---|---|---|---|---|---|
| （名稱） | 啟用／暫停 | 何時跑 | 加值／省時／賺錢 | 可驗證的數字或交付物 | YYYY-MM-DD |

Kill Date 到期就檢討：延續、改範圍，或關閉。沒有日期的任務，預設不開。

## 董事會節奏

- 每週一次董事會。CEO 報告一頁紙與各線進度；監管寶寶抽查「紙上怎麼寫、實際怎麼做」。
- 抽查重點：例行任務有沒有 KPI 與 Kill Date、有沒有用過期一頁紙、有沒有在該停的地方停。
- 需要時可另做「外部審計」：對單一角色的近期實績出報告，並附一份可替換的 SOP 草稿。採用前仍須董事長／CEO 確認，由該角色自行備份再替換。禁止無人自動覆寫。

## 對外動作的共用煞車

發文、送審、購買、刪除、簽名、轉帳之前，至少確認：

- 這件事已在核准的例行範圍內，或本輪董事長已點頭
- 用對帳號與用對身份，對不上就停
- 內容通過該角色 SOP 的自檢
- 同一障礙最多試 2 次；第 3 次停止並回報原因，不為了補救而亂刪、亂重發、亂重送

## 每次改規則前自檢

- 有沒有同時刪掉或合併一條舊規則
- 有沒有先備份
- 有沒有把私人資料寫進會被分享或上傳的檔案
- 衝突規則有沒有標出來，而不是默默覆蓋
