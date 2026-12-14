# 流程 v3 實測報告：02-log-drawer（doubt-check、source-driven）

- 日期：2026-11-10
- Task：`~/GitLab/b2b-manager/.scratch/log-react/issues/02-log-drawer.md`（被 01 擋著，01 仍是 `ready-for-agent`）
- 範圍：**只測兩個機制，不實作**。草稿 diff 只放在暫存資料夾，repo 程式沒有改動
- 依據：〈開發流程與MattPocock截長補短.md〉第 9.5 節

## 1. 結論

| 機制 | 有沒有在對的時機觸發 | 有沒有找到具體問題 | 判讀 |
|---|---|---|---|
| doubt-check | ⚠️ 這次是人工指定觸發，沒有測到「agent 自己會不會觸發」 | ✅ 有。第 1 輪 9 點，其中 2 點高風險；第 2 輪剩實作細節 | 有效果。複查的價值在測試設計，不在 http client 本身的寫法 |
| source-driven | ✅ 有依 lock 檔版本查 | ✅ 有，但其中一點是誤報 | 有效果，但官方文件不全時要回頭看套件型別 |

第 9.2 節第 4 點「doubt-check 靠 agent 自己判斷觸發」的疑慮**這次沒有驗證到**，因為觸發是人工指定的。要驗證，下一張卡要讓 agent 照一般流程做，看它會不會自己叫 doubt-check。

## 2. doubt-check

主張：http client 在 response 攔截器支援 `rawKeys`，只有 logs search 帶，讓 `request_body`／`response_body` 底下的 key 保持原樣，其他頁的行為不變。

- 複查：單一模型 ×2 輪；跨模型由使用者選擇跳過
- 停止原因：第 2 輪沒有推翻設計，也找不到破壞其他頁的路徑；剩下的發現都是草稿還不完整、要在實作時補的東西

### 第 1 輪分類（9 點）

| # | 發現 | 分類 | 處理 |
|---|---|---|---|
| 1 | 測試用了 Spring `Page` 的 `content`，後端實際回 `SearchResult`（`data`／`total`）；外層 `data` 和 body 內 `data` 同名的情況沒測 | 成立，要修 | 改成 `data`，加同名 `data` 的案例 |
| 2 | 只測純函式，沒用 MSW 測 http client 的串接與 401 重送 | 成立，要修 | 加 `logs.test.ts`（MSW） |
| 3 | `rawKeys` 比對 wire 上的 snake 名稱，跟「程式內一律 camelCase」的慣例相反，傳錯會靜默失效 | 成立，要修 | 改成比對轉換後的 camelCase 名稱，並更新檔頭說明 |
| 4 | 任何深度的同名 key 都不轉換，比 spec 寬 | 契約沒寫清楚 | 註解寫明是全樹比對、只給 key 不重複的端點用 |
| 5 | 手寫 API 放在 features 底下，違反放 `src/api/` 的慣例；用 orval 重新產生會掉 `rawKeys` | 成立，要修 | 搬到 `src/api/logs.ts`，加不用 orval 的註解 |
| 6 | 契約寫「Flutter 直接顯示原始 JSON」不對（實際是 Map＋JsonView），`null` 要 fallback 成 `{}` | 契約沒寫清楚（我給的契約寫錯） | 第 2 輪契約改寫；fallback 屬於 Drawer 的工作，任務文件已經寫了 |
| 7 | `JSON.parse` 之後，整數 key 會重排、大於 2^53 的數字會失去精度 | 成立但接受 | 後端資料目前碰不到；Flutter Web 也一樣 |
| 8 | 型別擴充是全域的，但只有 httpClient 生效 | 成立但接受 | 加註解 |
| 9 | 沒測 body 是陣列、字串、空 `rawKeys` 的情況 | 成立，要修 | 補測試 |

### 第 2 輪（8 點）：都留到實作時處理

- `UserLog` 少了 `userId`、`method`、`url`、`remoteAddress`；`statusCode` 不會是 null
- 草稿的新檔少了 import 和 `LogSearchRequest`；`SearchResult` 是 repo 裡第三份重複定義
- 401 重送的測試只寫了佔位註解；MSW 的 URL 會不會對上，要看 `API_BASE_URL` 結尾有沒有 `/`
- 不用 orval 的理由要改寫成「mutator 只收一個參數，傳不了 rawKeys；openapi 把 body 寫成 string」
- 要照慣例提供 `useLogSearch` hook，在註解寫明「一定要經過 searchLogs」
- 測試改用 D5 實際會讀的 `failed`／`total`
- 錯誤回應不經過 rawKeys，註解要寫

兩輪的 reviewer 都用 axios 原始碼確認了三件事：401 重送時 `rawKeys` 不會遺失（`mergeConfig` 會把不認識的 key 一起複製），重送的回應只會轉一次，後端的 body 一定是合法 JSON 或 null。

### 對 doubt-check 本身的觀察

- **「只給產物＋契約」有用**：reviewer 自己去讀了 openapi、後端和 Flutter 原始碼，抓到我在契約裡寫錯的地方（第 6 點）
- **要問跨模型這條規則運作正常**；這次使用者選擇跳過
- 兩輪共約 18 萬 token、7 分鐘。第 2 輪的發現大多是「草稿不完整」，表示**草稿越完整，第 2 輪越有價值**；草稿太粗時，第 2 輪大部分在補細節

## 3. source-driven

lock 檔版本：antd 6.6.8、axios 1.21.0、@fortawesome/free-solid-svg-icons 6.7.2、react 19.3.1、vitest 5.0.5、jsdom 30.1.3

| 項目 | 出處 | 結果 |
|---|---|---|
| antd Drawer 的 `size` 給數字 | https://ant.design/components/drawer | ✅ 可以；`width` 已棄用。現有 `drawer.tsx` 寫法正確 |
| antd Drawer 的 `destroyOnHidden` | 同上 | ✅ 5.25.0 起支援，`destroyOnClose` 已棄用 |
| antd `styles.wrapper` | 同上：文件表格沒有列，但棄用說明又叫人改用它 | ⚠️ 官方文件自相矛盾 → 查 `node_modules/antd/es/drawer/DrawerPanel.d.ts:33`，6.6.8 有這個 key，現有寫法正確 |
| antd 點遮罩關閉 | 同上 | ⚠️ `maskClosable` 已棄用，改用 `mask.closable`（6.3.0 起），預設 true。實作「點遮罩關閉」時不要再用 `maskClosable` |
| axios response 攔截器讀 `response.config` | https://axios.rest/pages/advanced/interceptors（axios-http.com 已 301 轉址到這裡） | ✅ 可以 |
| axios 自訂 config 欄位（module augmentation） | https://axios.rest/pages/advanced/type-script | ⚠️ 官方只示範 symbol key，而且帶 `<D = any, P = any>`；字串 key 沒有官方範例 → **未驗證（官方文件沒寫）**。用 repo 的 tsc 實測：不寫泛型也能通過 |
| `navigator.clipboard.writeText` | https://developer.mozilla.org/en-US/docs/Web/API/Clipboard/writeText | ✅ 回傳 Promise，需要 secure context，失敗時拋 `NotAllowedError`；Firefox／Safari 要在使用者點擊時呼叫。照 Flutter「失敗不提示」要 `.catch` 掉 |
| `new Blob([json], { type: 'text/plain' })` | https://developer.mozilla.org/en-US/docs/Web/API/Blob/Blob | ✅ 字串會以 UTF-8 編碼 |
| 現有 `saveBlob`：`click()` 後立刻 `revokeObjectURL` | https://developer.mozilla.org/en-US/docs/Web/API/URL/revokeObjectURL_static | ⚠️ 官方沒有說明這樣做的風險 → 未驗證；`download` 屬性對同源 blob: 有效 |

### 對 source-driven 本身的觀察

- **找到 1 個真的要注意的點**（`maskClosable` 已棄用），也確認了現有 Drawer 寫法沒有用到棄用的 API
- **誤報 1 次**：查文件的 agent 建議「照官方範例補上泛型參數」，但用 tsc 實測不補也能通過。官方範例只說明一種寫法可行，不代表別的寫法不行，要用編譯器確認
- **官方文件本身會不全或矛盾**（antd 的 `styles.wrapper`）。這種時候要看 lock 檔版本的套件型別。建議在 requirements 的 source-driven 規則加一條：「官方文件不全或互相矛盾時，以 lock 版本的 `node_modules` 型別或原始碼為準，並註明出處」

## 4. 建議記到第 9.2 節第 2 點的「5 張卡紀錄」

第 1 張：02-log-drawer（只測、未實作）
- doubt-check：人工觸發；找到 2 個高風險問題（都在測試設計）
- source-driven：有觸發；找到 1 個真問題、1 個誤報，另確認現有寫法正確
- 沉澱判斷：沒有測到（沒有走到 doc-update）

## 5. 產物位置

- 草稿 diff 第 1、2 版：`/private/tmp/claude-501/-Users-alexander/b3e85e17-2f03-40e4-af29-3678fa9c5a9a/scratchpad/doubt-artifact-r1.md`、`/private/tmp/claude-501/-Users-alexander/b3e85e17-2f03-40e4-af29-3678fa9c5a9a/scratchpad/doubt-artifact-r2.md`（暫存資料夾會被清掉；要實作時以本報告第 2 節為準）

## 6. 真實實作（2026-11-10，01 → 02，已完成、未 commit）

使用者決定從 01 做到 02 完成。兩張票都實作完；`tsc` 通過，全套測試 262 項通過（原 230 項，新增 32 項）。拿掉 `rawKeys` 做突變測試，明細與 http client 的測試都會失敗，確認測試有效。

### 5 張卡紀錄（續）

| 卡 | doubt-check | source-driven | 沉澱判斷 |
|---|---|---|---|
| 01 列表 | 沒觸發（沒有高風險決定，符合 skill「不要用」） | 沒另外查，沿用第 3 節結果 | 還沒走（doc-update 未跑） |
| 02 Drawer | ⚠️ **agent 沒有在設計時自己觸發**：直接依第 2 節的修正實作，實作完才對成品補跑 1 輪。補跑找到 3 點小修與數點接受項，沒有推翻設計 | 沿用第 3 節（`mask.closable` 預設即可，沒用 `maskClosable`） | 還沒走 |

重點觀察：
- 「agent 會不會自己觸發 doubt-check」的答案是**不會，至少這次是先寫後審**。原因：設計階段已被前次實測審過，我把它當成已複查；但實作時多出的決定（Drawer 新增參數、`toCamelKeys` 簽名）沒有再審。建議：任務文件的 Comments 若寫「已複查」，要標明複查的是哪一版草稿，實作偏離時重審（對應第 9.2 節第 4 點「任務文件標記觸發」）
- 補跑的成品複查找到的都是實作層細節（簽名防呆、註解、預設值差異），與第 1 輪「價值在測試設計」不同；兩次合起來看，複查值得做的是**草稿階段**
- 跨模型：尚未詢問使用者（skill 要求每輪都問）
- 待 03：Chrome 並排比對（內距、標題列高度、矮視窗行為、JSON 區捲動）；瀏覽器擴充功能這次沒連上，沒有目測畫面
- source-driven 的建議（lock 版本型別為準）仍待使用者決定
- 實作與 spec 的一處出入：列表「操作狀態」tag 成功只認 Flutter 的 `httpOkStatusCodes`（300、200、201、202、204），spec 寫「2xx～3xx」；以 Flutter 原始碼為準，spec 需修正

## 7. 結案（2026-11-11：03 比對 → stack-review → commit → doc-update）

使用者把「流程穩定」定義為「這張卡走完」，以下是三個機制在整張卡的最終紀錄。

| 機制 | 有沒有在對的時機觸發 | 有沒有找到具體問題 | 判讀 |
|---|---|---|---|
| doubt-check | ⚠️ 01～03 都沒有自己觸發；02 是草稿階段人工觸發一次、成品補審一次 | ✅ 兩次都有；補審預測的「標題列多出 baseline 空白」在 03 並排比對實際出現（31px → 24px） | 有效。觸發問題已改成由任務文件標記（requirements 1.7.0／stack-review 1.7.0／doubt-check 0.2.0），**新規則還沒有一張卡實際用過** |
| source-driven | ✅ 02 有依 lock 版本查 | ✅ `maskClosable` 已棄用 | 有效；「官方文件不全時以 lock 版本型別為準」的建議仍待決定 |
| 沉澱判斷 | ✅ doc-update Step 7 有走到 | ✅ 提出 1 項：更新跨專案記憶〈reference_flutter_web_ui_compare〉（比對前同字型、M3 字距、zoom 原生解析度、後端結構看實際資料）；另依使用者指示寫一份 bug 紀錄（Flutter 匯入狀態一律顯示成功，`docs/bug_record/log_import_status_always_success_bug.md`） | 有效；門檻有擋掉「看程式就知道」的項目（字距修法、failed 讀法都已在註解） |

stack-review 的 spec 審查第 (e) 項（檢查 doubt-check 紀錄）這次有執行，能對出票 02 的兩次複查紀錄與最終程式一致。

### 這張卡暴露的流程缺口（v3 沒有對應機制）

- **UI 並排比對沒有方法上的護欄**：「日期框窄 6px 是本機字型 404」這個錯誤歸因從額度分配列表一路留到第六頁，根因其實是 M3 字距與 button 不繼承字型。使用者追問「文字大小有檢查過嗎」才翻出來。v3 的三個機制都只管程式，管不到「比對方法對不對」。這次先用沉澱判斷把方法寫進記憶；要不要做成 skill 或檢查清單，留給第 3 項打包時再看
- **「與 Flutter 一致」不等於正確**：Flutter 原始碼讀 `response_body.data.failed`，實際資料沒有這層。spec 照 Flutter 原始碼寫，doubt-check 與 stack-review 也都拿 Flutter 原始碼當契約，三道關都沒抓到；最後是 03 拿 staging 實際資料才發現。對應的記憶草稿已列入沉澱提議
- **跨模型複查整張卡都沒有問**：doubt-check 0.2.0 已改成每次叫用問一次，下一張卡驗證
- **共用樣式改動沒有被標記**：票 03 改了全站字型／字距與共用 SLSelect／Drawer（影響 4 頁），不在當時的風險清單，沒跑 doubt-check。✅ 2026-11-11 使用者決定納入：requirements 1.7.2 風險表加「共用元件／全站樣式」、doubt-check 0.3.0 觸發條件同步（只管會不會讓其他頁壞掉；畫面是否和 Flutter 一致不歸它，留給第 3 項設計並排比對步驟）

## 8. 流程機制退場追蹤（2026-11-11 起）

四個 v3 機制都在試用。每張卡由 doc-update Step 8 在結案時各補一列；某張表滿了就照該表的條件判斷，結論交給使用者決定。

### 8.1 doubt-check（3 張有標記的卡）

條件（doubt-check 0.3.2）：從 0.2.0（任務文件標記觸發、寫程式之前跑）起算，3 張標了「需 doubt-check」的卡都沒找到「成立且要修」的問題，或標記規則沒發揮作用（標了沒跑、該標沒標）→ 移除，檢查點併進 stack-review。至少 1 張找到 → 保留。

| # | 卡 | 有標記的任務 | 照標記觸發？ | 找到要修的問題？ | 備註 |
|---|---|---|---|---|---|
| 1 | 推薦紀錄 01～04（2026-11-11，plugin 補測） | 任務 1：不帶 page／size、前端分頁 | ✅ 寫程式前用草稿跑，2 輪 | ✅ 第 1 輪：匯出擋空條件（全空公司時後端 500）、keepPreviousData 舊資料判斷匯出；另查出後端資料範圍疑似回歸（b7602ffb） | 跨模型使用者跳過；第 2 輪多為實作細節 |
| 2 | 推薦紀錄明細 01～06（2026-11-19） | 任務 5：主框架切換公司時明細頁回列表 | ✅ 寫程式前用草稿跑，3 輪後交使用者決定 1 項 | ✅ 3 輪都有：切換公司時會用新公司身分查舊公司被推薦公司的明細；畫面層 `enabled` 擋不住 `refetch`／`resetQueries`；比對與明細是兩支 request 有空窗。**設計因此從主框架改到 API 層** | 跨模型使用者跳過。requirements 寫任務文件時判斷「網址參數不是新風險」，被 doubt-check 推翻——該標的其實是任務 2（D1），不只任務 5 |
| 3 | 發票申請 01～07（2026-11-20） | 任務 1：詳情／回覆先用 `GET /tickets/{id}` 驗證公司；任務 4：頁面層 | 🟡 任務 1 寫程式前用草稿跑 2 輪；任務 4 的第 3 輪是頁面寫完、commit 前才審 | ✅ 3 輪都有：回來的 `groupId` 要再比（store 與實際 header 可能不一致）；結案的單回覆會 500 英文訊息→送出前檢查 PENDING；快取裡一時的 rejected 會誤導回列表；`isPending` 擋不住同 tick 連按 | 跨模型使用者跳過。**本表 3 張都找到要修的問題 → 依條件保留 doubt-check**（使用者 2026-11-20 確認保留） |

表已滿、已決定保留。之後的卡仍記錄供參考：帳戶異動紀錄 01～07（2026-11-24）——任務 3 寫程式前用草稿跑 2 輪，找到 `clearCategory` 沒固定來源（會送出後端 400 的組合）、混合下拉產品類別 `OTHER` 與項目 `OTHER` 值衝突；任務 2 是程式寫好才審（1 輪），補了測試與型別；stack-review 後補跑 1 輪（共用元件預設行為改動），找到「項目」三種下拉缺 `key`。跨模型使用者都跳過。 司機列表卡 1 01～07（2026-12-08）——任務 1 標記，寫程式前用草稿跑 2 輪：第 1 輪找到未付費選專職司機會露出共享群組資料、沒有頁碼退回、等公司解析的 enabled 可能一直轉圈、任務文件的狀態排序說法錯（實為 MySQL ENUM 宣告順序）；第 2 輪找到自己加的「換公司重置篩選」會在 React 換公司時誤清條件（拿掉）、頁碼退回要排除 placeholder。跨模型使用者跳過。 司機編輯卡 2 01～06（2026-12-08）——任務 1、5 標記，都照標記在寫程式前觸發（各 1 輪，跨模型使用者跳過）：任務 1 找到「啟用／停用成功但 PATCH 失敗，再送會重打 activate → 400、名稱永遠改不了」與「共享沒填密碼會加密空字串」，都修；任務 5 找到「未遷移頁測試拿司機當例子、換成 car 下一張卡又壞」、缺正面測試、過期註解，都修。 車輛列表卡 1 01～06（2026-12-08）——任務 1 標記，寫程式前照標記觸發 1 輪（跨模型使用者跳過）：沒找到要改行為的問題，修了註解引證（改引 Flutter 同段 SQL 送 `id.desc` 的實證）與 `accessibleStations` 型別改 `unknown`；ENUM 排序順序留到任務 5 實測確認（與 dump 一致）。 車輛編輯卡 2 01～07（2026-12-08～09）——任務 1 標記，寫程式前照標記觸發 3 輪；任務 4（抽共用匯入對話框）1 輪；使用者決定照 Flutter 後的共用多選下拉＋匯入回第 1 頁 2 輪（改完未 commit 時跑）。找到要修的：匯入成功先以舊頁碼重抓一次（`invalidateQueries` 同步重抓掛著的舊 key）、chip 文字左右多 8、⊗ 點擊區 18×15 應為 34×30、換行列距、按 ⊗ 會打開選單、底色；跨模型使用者都跳過。 車輛刪除卡 3 01～06（2026-12-09）——任務 4 標記，照標記在 commit 前用實際 diff 跑 2 輪（跨模型使用者跳過）：第 1 輪找到測試 mock 分不出 `replace`／`push`；第 2 輪找到進刪除頁應照 Flutter 用 replace（使用者定）、離開刪除頁沒清待刪清單，都修並以紅燈確認。比對修正只動本卡檔案、不用跑。 批量車輛編輯卡 A＋B 01～10（2026-12-10）——任務 1、2、5 標記：任務 1 程式寫完才審（未照「寫程式之前」，1 輪）；任務 2 寫程式前 2 輪＋agy 1 輪；任務 5 用 footer 草稿跑 2 輪，找到查詢中可送出舊勾選、成功後按鈕可能永久停用，都修。比對後改共用元件照 flutter-ui-compare 規則 commit 前跑：`PositiveButton` 2 輪（找到 loading 仍疊色、hover 外圍留 1px 原色，修）、`SLSelect` 3 輪（找到 Backspace 仍能刪站、「+N」被壓窄、選單開著按 ⊗ 行為不對，修）；跨模型使用者三次都選跳過。 報表分析卡 A～C 01～09（2026-12-10～11）——只有任務 4 標記，寫程式前照標記觸發 2 輪（跨模型使用者跳過），找到預設排序與匯出缺 `id.desc`、`toOrderBy` 執行時沒擋不在對照表的 key、查詢中序號／頁碼跟著舊資料，都修。卡 C 比對修正只動本頁檔案（`ReportTextCell` 是報表自己的元件），沒動共用元件，不用跑。

debounce 清空修正 01～03（2026-11-24）——任務 1（共用 hook）寫程式前用草稿跑 1 輪，找到要修的問題：`reset` 的型別會把函式當 updater、「誤套」測試計畫測不到回第 1 頁、reset 的前提沒寫；前提這項當時選「寫註解」，stack-review 再次指出後改成 reset 自己取消計時器（`999bc727`）。跨模型使用者跳過。

幫助中心＋客服 01～05（2026-11-25）——不適用：4 個任務都標「否」（靜態頁、不打 API），spec 審查確認沒有改共用元件或全站樣式。

操作紀錄（01～03）不算：當時還沒有標記規則。

系統設定通知 01～06（2026-11-26）——任務 1 寫程式前用草稿跑：單一模型 3 輪＋agy 3 輪；任務 4：各 2 輪。都找到要修的問題（任務 1：儲存改用查詢結果比對公司、數字驗證與送出共用 `parseDouble`、網址 `groupId` 嚴格解析；任務 4：進入編輯時鎖住查詢結果、`mutateAsync` 失敗留在編輯中、防連點）。

額度分配 01～07（2026-11-30）——任務 1、3 寫程式前用草稿各跑 3 輪（任務 3 跑滿 3 輪仍有實質問題，使用者選「照修法定案」），任務 4 共 2 輪；三個任務都找到要修的問題（任務 1：送出前比對改用 `effectiveGroupId()`、總和與送出 body 用同一組公司；任務 3：入口檢查不用共用的 `/user` 快取；任務 4：有 `onClose` 時 Esc 不關、連點「關閉」只呼叫一次）。跨模型 agy：任務 1 只跑完第 1 輪（權限設定問題，之後寫進 doubt-check v0.3.4）、任務 3 跑 3 輪、任務 4 使用者跳過。⚠️ 任務 4 的主張只涵蓋 `dialogs.tsx`，頁面層的送出流程沒有拿實際 diff 複查，由 stack-review 逐項核對並補 4 個測試。並排比對修正（05、06）只改這一頁的檔案，依 flutter-ui-compare 第 8 步不用跑 doubt-check。

SSGS-14696 日期區間行為統一（2026-11-30，Flutter）——任務 1（共用 `DateRangeSelector`）、任務 2（7 頁 initState）照標記在寫程式前用草稿跑，各 2 輪（任務 2 第 2 輪審實際 diff）。都找到要修的問題：任務 1 原草稿在 `onClose` 清暫存，但 `MenuItemButton` 先同步關選單、下一幀才呼叫 `onPressed`，按確定會永遠送舊區間；任務 2 發票／工單進頁用 `isClear: false`，換掉日期後沿用快取頁次，`getAllList()` 會混入舊日期區間的批次。跨模型使用者跳過。

SSGS-14694 日期選擇器月份／年份 13 個月限制（2026-12-01，Flutter）——任務 3（共用 `_RangeCalendarPicker`）照標記在寫程式前用草稿跑，單一模型 1 輪。找到要修的問題：灰格 `GestureDetector` 預設 `deferToChild`，停用格 decoration 是 null，只有文字接得到點擊（改 `HitTestBehavior.opaque`，staging 實測點空白處會 toast）；另修 `onDisplayedMonthChanged` 每次換月都重建外層、補 `mounted`。跨模型使用者跳過。

發票列表 01～07（2026-12-01，React 發票卡 1；任務 1～3 用 herdr 三個窗格平行）——任務 1、3 有標記，都照標記觸發。任務 1 寫程式前 1 輪，找到要修的：PDF 404 原草稿要求 `message` 是字串（nginx 之類的 404 會什麼提示都沒有）→ 改照 Flutter 只看狀態碼，`downloadFile` 型別改判別聯集。任務 3 第 1 輪有跑，後來被誤判成沒跑，使用者要求 commit 後補跑第 2 輪，找到 `SLSelect` 多選欄位可以打字、而且篩的是 value → 修（`6226ff01`）。跨模型使用者都跳過。並排比對修正（06）只改這一頁的檔案，不用跑。

開立發票 01～05（2026-12-01～03，React 發票卡 2）——任務 1、3 有標記，都照標記觸發。任務 1 寫程式前用草稿跑 3 輪，每輪都找到要修的（錯誤提示重複、送出前查詢失敗被當成換公司靜默關框、`rejected` 分不出原因、401 續期重送會換成別的分頁剛換的公司身分 → 加 `pinnedGroupId`）。任務 3 用未 commit 的實際 diff 跑 3 輪（第 1 輪因 session 結束中斷，隔天重跑），也每輪都找到要修的（查摘要時換公司開出空白對話框、送出中換公司又回 4xx 時對話框留著、重開沿用舊設定、關閉時內容消失、淡出期間「確定」還能再送一次）。跨模型使用者跳過。比對修正（04）只改本頁檔案，不用跑。

SSGS-14696 補：只點 1 個日期的提示（2026-12-03，Flutter，`96d5dbac`）——不適用：外部 review 的 P3 建議，沒有任務文件標記；只在共用 `DateRangeSelector` 既有的 `return` 分支前加 toast＋新 i18n key，不改狀態、時序與送出流程。

儀表板卡 1 01～06（2026-12-03，React）——任務 1 有標記，照標記在 commit 前用實際 diff 跑 3 輪（第 1 輪另加 agy，第 2、3 輪使用者選只用 subagent）。每輪都找到要修的：換公司後結帳日跳 400 對話框、token 換掉但 store 沒換時永遠轉圈、A→B→A 拿到 B 的資料（加 `pinnedGroupId`）、`refetch()` 繞過 `enabled` 會送 `size: null` 讓後端不分頁撈全部訂單、只比清單標籤沒比成員。任務 3 後來又改到複查過的 `group-settings.ts`，沒回頭複查（見 8.4）。比對修正（05）改了共用 `SheetTitle` 行高，但只有儀表板在用，不用跑；stack-review 修正（06）的 `BlurBlock` 同樣只有儀表板在用。

儀表板卡 2 01～06（2026-12-03～08，React）——任務 1、任務 4、D9 有標記，三個都照標記在寫程式前用草稿跑（任務 1、4 各 2 輪、D9 1 輪；跨模型使用者三次都跳過）。都找到要修的：任務 1——過期請求失敗會跳全域錯誤對話框（改傳 `signal`，有紅綠測試）、5 分鐘內切回舊條件先顯示舊快取（`gcTime: 0`）；任務 4——切換公司退回儀表板用 `router.replace` 會和頁面自己的回列表導頁互搶（改整頁 replace）、根路徑寫死；D9——判斷用點選當下的 pathname（等待途中換頁會判斷錯）、3 個舊測試假性通過。
SSGS-14705 關閉 QR 重複打 API（2026-12-09，Flutter）——任務 2 有標記，照標記在寫程式前用草稿跑 3 輪（第 2 輪加 agy），每輪都找到要修的（共用進行中的 Future 會讓付款、儲值後的刷新拿到舊餘額、請求卡住時之後全部卡住；合併層逾時不取消請求，舊值會覆蓋新值、info 與 scoreList 綁在一起讓設定頁卡 Loading、列舉寫入點會漏；合併層逾時放行舊值、請求數無上限），3 輪後交使用者決定（B→B'）。stack-review 的 spec 審查指出最後做法沒被複查過，使用者要求對已 commit 的做法再跑 3 輪（Claude×3＋agy×2）：找到登入請求沒有逾時會拖住所有刷新、`CoalescedLoader` 的 microtask 空窗（**只有 agy 抓到，前面 4 次 Claude 審查都沒抓到**）、草稿讓登入逾時退回不帶 token 會跳「retry」提示、`DioException` 範圍太寬；第 3 輪後使用者決定直接修、不跑第 4 輪，改完以模擬器回歸。

SSGS-14858 QR 計時器停止與重建範圍（2026-12-10，Flutter）——任務 1＋4、2＋3 標記，都照標記在寫程式前用草稿跑各 3 輪（跨模型使用者兩次都跳過），每輪都找到要修的：任務 1＋4 只檢查 `mounted` 擋不住 pop 後 300ms 退場、VIP 開啟失敗沒丟計時器、`ModalRoute.of` 訂閱全部 aspect 會整頁重建、缺 `widgets` import；第 3 輪「退場期間在途請求重啟計時器」交使用者選 A（未再複查，stack-review 逐一看過 11 個呼叫點）。任務 2＋3 找到 `userMoney` 用 `ref.read`＋autoDispose 可能永遠卡載入中（使用者選 A）、倒數第一幀閃 00:00、補救的 getter 在最後 1 秒誤判成 05:00。stack-review 另找到 W1（`b2c_qrcode.dart:60` watch notifier）。

前端登出 01～05（2026-12-11）——任務 1、2、3 標記，都照標記在寫程式前用草稿跑（各 2 輪，跨模型使用者跳過）。找到成立且要修：單一分頁登出後 Flutter 沒登出（使用者決定清光）、續期晚回來把 token 寫回或蓋掉登出導向、收到通知後仍用別的分頁寫進來的 token、收到通知時按登出被蓋掉且帶空 id_token_hint、模組旗標跨測試殘留。實測又發現 doubt-check 只列為「已知」的時間差實際會讓登出失效（使用者決定改顯示已登出畫面）

新手引導 01～08（2026-12-11）——任務 2、5、6 標記，都照標記觸發各 1 輪（跨模型：任務 2 選 agy，headless 讀檔權限被拒沒有輸出，使用者改跳過；任務 5、6 使用者跳過）。找到要修的：任務 2 PKCE 暫存會被離開頁面清掉（回呼必失敗）、舊快取勾選、bfcache 還原；任務 5 `isPending` 晚一個 macrotask 同一 tick 連點會送兩次（改 `useRef` 鎖，拿掉會紅）、送出後重抓會換掉 Finish 判斷用的清單；任務 6 登入檢查走 httpClient 會被 401 續期清 token、只給 axios timeout 擋不住攔截器、公司身分與 Flutter 不同。都修。

### 8.2 source-driven（5 張有新框架用法的卡）

條件：5 張有新框架／套件用法的卡都沒找到真問題（棄用 API、錯誤用法、文件矛盾需靠 lock 版本解決）→ 移除 requirements Step 2b 的「依版本查官方文件」與任務範本的「框架用法出處」欄，只保留 stack-review 的棄用 API 檢查。至少 1 張找到 → 保留。

| # | 卡 | 新框架用法 | 有附出處？ | 找到真問題？ | 備註 |
|---|---|---|---|---|---|
| 1 | 操作紀錄 02 | antd Drawer、axios 型別擴充、Clipboard、Blob | ✅ | ✅ `maskClosable` 已棄用；`styles.wrapper` 文件矛盾靠 `DrawerPanel.d.ts` 解決 | 另有 1 次誤報（範例泛型），已加「用編譯器實測」 |
| 2 | 推薦紀錄 01～04 | TanStack Query `hashKey`、React `useId`、antd Popover（沿用 DateRangeSelector） | ❌ `hashKey` 是 stack-review 建議後加的，沒附官方文件出處；任務文件只寫 axios `params`「未驗證（依訓練資料）」 | ❌ | 用 `tsc` 與測試驗證可用 |
| 3 | 推薦紀錄明細 01～06 | Next `useSearchParams`（static export）、TanStack `placeholderData` 函式形式、`refetch` 與 `enabled` 的關係 | 🟡 `useSearchParams` 附了官方文件網址；`placeholderData` 函式形式與「`refetch` 不看 `enabled`」沒附出處（來自 reviewer） | ✅ `useSearchParams` 必須包 Suspense，否則 `next build` 失敗——寫程式前查到，`npm run build` 驗證過 | `refetch` 那條是 doubt-check 找到的，不是 source-driven |
| 4 | 發票申請 01～07 | TanStack `queryFn` 的 `queryKey` 參數、`mutate` 的 per-call `onSettled`、antd `Input.TextArea` `autoSize`、`Object.hasOwn` | ❌ 任務文件沒有框架用法出處欄，實作時也沒查官方文件 | ❌ | 「`useIsMutating`／`isPending` 經 `notifyManager` 延後通知」是 doubt-check reviewer 讀套件原始碼找到的，不是 source-driven |
| 5 | 帳戶異動紀錄 01～07（2026-11-24） | antd 6 Modal `focusable.trap`、rc-select 停用時壓掉選單（`postOpen`）不呼叫 `onOpenChange`、`@rc-component/virtual-list` 的 `listHeight`→`maxHeight` | 🟡 出處是 lock 版本的 `node_modules` 原始碼（檔案:行號寫在註解與 doubt-check 紀錄），沒查官方文件 | 🟡 有真問題（受控 `open` 遇停用會殘留＝錯誤用法），但是 Chrome 並排比對先發現、再讀原始碼確認根因，不是 source-driven 事先擋下 | 另有 jsdom 對已停用元素 `blur()` 無效，寫成跨專案記憶 |

表已滿，之後的卡記錄供參考：debounce 清空修正 01～03（2026-11-24）——不適用（只用 React `useState`／`useEffect`／`useRef`／`useCallback` 與既有測試寫法，沒有新框架用法）。幫助中心＋客服 01～05（2026-11-25）——新用法只有 `Element.scrollTo({ behavior: 'smooth' })`，任務文件附了 MDN 出處；沒找到真問題（smooth 不能指定時長，任務文件事先寫明接受）。 司機列表卡 1 01～07（2026-12-08）——不適用（TanStack Query、antd Dropdown `popupRender` 都是既有頁面用過的寫法；Flutter 預設值讀 Flutter SDK `menu_anchor.dart` 原始碼並以 staging 實測為準，發現原始碼推的選單上下內距 8 與實測 0 不符，以實測修）。 司機編輯卡 2 01～06（2026-12-08）——新用法：Web Crypto `AES-CBC`（測試以 Node `createCipheriv` 對照，沒附 MDN 出處）、TanStack Query `mutate` 層回呼；stack-review 找到真問題：`mutate` 的 `onSuccess` 不會被 await（送出鎖在 `onSettled` 先解開）、元件卸載後 `mutate` 層回呼不執行，兩個都修（沒有附官方文件出處，靠測試在舊程式上紅燈確認）。 車輛列表卡 1 01～06（2026-12-08）——不適用（全部沿用司機頁的 TanStack Query、antd、PopupMenu 寫法，沒有新框架用法）。 車輛編輯卡 2 01～07（2026-12-08～09）——新用法：TanStack Query `invalidateQueries({ refetchType: 'none' })`、rc-select `tagRender` 外層 span 的 mousedown 行為；都靠讀 node_modules 原始碼（`query-core` `queryClient.js`、`@rc-component/select` `MultipleContent.js`）確認並以紅燈測試驗證，沒附官方文件出處；找到真問題：invalidate 會白打舊頁、`_select_lazy` 擋不住外層 span 的切換（改用 rc-select 自己移除鈕的 stopPropagation）。 車輛刪除卡 3 01～06（2026-12-09）——新用法：antd 6 Modal `keyboard`、`focusable={{ trap: false }}`（沿用 select-dialog）、`ClipboardEvent` 的 `clipboardData`；沒附出處。找到真問題：jsdom 裡 antd Modal 按 Esc 不會關（連正常情況都不會），單元測試寫出來是假通過，改在 Chrome 延遲 XHR 實測。 批量車輛編輯卡 A＋B 01～10（2026-12-10）——新用法：rc-select `onInputKeyDown` 先於內部 Backspace 刪除（讀 `@rc-component/select` `SelectInput/index.js`、`BaseSelect/index.js` 原始碼確認並以紅燈測試驗證）、`AbortController` 中止 axios 下載；沒附官方文件出處。找到真問題：jsdom 走 XHR，msw 的 `request.signal` 不反映中止，第一版測試紅燈是測試寫法錯，改成監看 `AbortController.prototype.abort`，並以拿掉中止會紅確認。 報表分析卡 A～C 01～09（2026-12-10～11）——不適用（TanStack Query `placeholderData`、`onlineManager`、antd Dropdown `align` 都是既有寫法或讀 node_modules 確認，沒有新框架用法；Flutter `VisualDensity.compact` 實際尺寸以 Chrome 實測為準）。

系統設定通知 01～06（2026-11-26）——新用法 antd Tooltip `styles.root`，出處是 lock 版本 6.6.8 的原始碼；有沒有因此擋下真問題，當時的交接紀錄沒寫，不判斷。

額度分配 01～07（2026-11-30）——新用法：`ResizeObserver`（欄數依右欄寬度）、CSS `scrollbar-gutter`、TanStack Query `refetchOnReconnect` 與 `onlineManager`（測試）。沒查官方文件、沒附出處，用 typecheck、測試與 Chrome 實測驗證。有一個真問題：TanStack Query 預設 `refetchOnReconnect: true`（全站只關了 `refetchOnWindowFocus`），網路恢復重抓後輸入不會重驗——是 stack-review 發現的，不是 source-driven 事先擋下。

SSGS-14696 日期區間行為統一（2026-11-30，Flutter）——新用法：`MenuAnchor`／`MenuItemButton` 的 `onClose`／`onPressed` 時序、`visibility_detector` 0.2.2 的回呼時序。任務文件寫「MenuAnchor 關閉時丟棄 State：未驗證（依訓練資料），以實測為準」，並附 `closeOnActivate` 的 Flutter API 網址。有真問題（`onClose` 先於 `onPressed`），但是 doubt-check reviewer 讀 Flutter 3.38 SDK 原始碼（`menu_anchor.dart:992-1003`）找到的，不是 source-driven 事先擋下；「關閉時丟棄 State」則由 staging 實測確認。

SSGS-14694 日期選擇器月份／年份 13 個月限制（2026-12-01，Flutter）——新用法：`calendar_date_picker2` 1.1.9 的 `selectableMonthPredicate`／`selectableYearPredicate`／`monthBuilder`／`yearBuilder`／`onDisplayedMonthChanged`／`getLocaleShortMonthFormat`。任務文件附 pub-cache 原始碼行號與 pub.dev 版本頁（`pubspec.lock` 鎖 1.1.9）。沒找到真問題；套件在 `firstDate.year == lastDate.year` 時月份範圍判斷有 bug，是 doubt-check reviewer 讀原始碼找到、判為接受。

發票列表 01～07（2026-12-01）——不適用：任務文件「框架用法」寫明沒有新用法；實作只用既有寫法（antd Modal `destroyOnHidden`／`mask`／`keyboard`、CSS mask 上色、TanStack Query `placeholderData`，前幾頁都用過），沒有附出處的需要；stack-review 也沒找到框架用法問題。

開立發票 01～05（2026-12-03）——新用法：TanStack Query v5 的函式型 `staleTime`（`(query) => …`，stack-review 建議）與 mutation `networkMode: 'always'`；沒有附出處（依 node_modules 型別確認可用，typecheck 通過）。沒找到真問題；函式型 staleTime 會打斷 queryFn 回傳型別推論，要替參數標型別。

SSGS-14696 補：只點 1 個日期的提示（2026-12-03，Flutter）——不適用：只用既有的 `showToast` 與 `intl_utils:generate`，沒有新框架用法。

儀表板卡 1 01～06（2026-12-03）——新用法：React 19 `inert` 屬性、antd 6 Modal 的 `title`＋`styles.header`（只有給 title 時 `role="dialog"` 才接 `aria-labelledby`）、`@rc-component/util` `useId` 在 `NODE_ENV=test` 固定回 `test-id`、CSS `::-webkit-scrollbar-track:vertical`。任務文件沒附出處；antd 兩點是測試失敗後讀 node_modules 原始碼（lock 6.6.8）確認。有真問題：直接給 Modal `aria-label` 不會轉到 dialog 上（測試抓到）；jsdom 沒有 `inert` 的 DOM property，只能斷言屬性。

儀表板卡 2 01～06（2026-12-03～08）——新用法：recharts 3.11.3（`Pie` 的 `shape`、`Bar` 的 `activeBar`／`onMouseEnter`、`CartesianGrid` 的 `horizontalValues`／`verticalPoints`、`XAxis` `padding`）、TanStack Query `gcTime`／`signal` 取消語意。任務文件 D1 有附 recharts 官網；其餘讀 node_modules 原始碼確認（query-core `query.js` 的 revert 取消在 onError 前丟出、recharts `Pie.js` 事件掛在外層 g）。有真問題：recharts `onMouseEnter` 給的 `y` 不是柱頂（Chrome 實測七月柱給 76）、貼近上緣的 Y 軸刻度會被往下推；jsdom 不跑 recharts 動畫影格。另外 fl_chart 的刻度／格線演算法讀 pub cache 原始碼（0.69.2）照抄。
SSGS-14705 關閉 QR 重複打 API（2026-12-09，Flutter）——新用法：Dio 5.8 `BaseOptions.connectTimeout`／`receiveTimeout`、`DioExceptionType`；沒附官方出處（依套件參數名稱與 `flutter analyze` 通過）。沒有事先擋下真問題；`receiveTimeout` 算的是兩次收到資料的間隔、不是總時間，是 stack-review 與 doubt-check reviewer 指出、判為接受。

SSGS-14858 QR 計時器停止與重建範圍（2026-12-10，Flutter）——新用法：`ModalRoute.isActiveOf`（讀 Flutter 3.38 `routes.dart`、`navigator.dart` 原始碼確認 pop 後 isActive 立即變 false，並發現 `updateShouldNotifyDependent` 比較 isActive 時兩邊是同一個 route，永遠不通知，記為前提）、stop_watch_timer 3.2.1 `refreshTime`／`secondTime`／`rawTime`（讀套件原始碼）、rxdart `BehaviorSubject` 補發時機（reviewer 讀原始碼）；沒附官方文件出處。找到真問題：`ModalRoute.of` 訂閱全部 aspect、`BehaviorSubject` 補發是非同步造成第一幀 00:00、`clearPresetTime()` 不清 `_previousTotalSessionTime`（沿用舊計時器時倒數少於 05:00）。

前端登出 01～05（2026-12-11）——不適用（只用瀏覽器 `storage` 事件、`localStorage`／`sessionStorage`／`document.cookie`、`crypto.subtle` 與既有 antd `Result`／`Button`，沒有新框架或套件用法）

新手引導 01～08（2026-12-11）——新用法：axios `paramsSerializer: { indexes: null }`（重複鍵）、`pageshow` 的 `persisted`（bfcache）、`postMessage` 比對 `event.source`；沒附官方文件出處，都以 MSW 測試的實際 URL／事件驗證。找到真問題：TanStack Query `isPending` 經 notifyManager 晚一個 macrotask 才變 true（讀行為＋紅燈測試確認，沒附文件出處）。

### 8.3 沉澱判斷（5 張卡）

條件：連續 5 張卡的 doc-update Step 7 都是「無需沉澱」，或提議都被使用者否決 → 移除 Step 7（沉澱改回由使用者主動提出）。至少 1 張提議被採用 → 保留。

| # | 卡 | Step 7 結論 | 採用？ | 備註 |
|---|---|---|---|---|
| 1 | 操作紀錄 03 | 更新跨專案記憶〈reference_flutter_web_ui_compare〉4 條 | ✅ | 另依使用者指示寫 bug 紀錄（非 Step 7 提議） |
| 2 | 推薦紀錄 01～04 | 提議 2 項（AGENTS.md／datatable-safety 補 BATCH_SIZE 規則的例外；flutter-ui-compare KNOWN-CAUSES 補 2 條）＋ skill 改善 1 項交給 retro | ✅ A 採用（AGENTS.md 1.11、datatable-safety）；❌ B 未採用 | |
| 3 | 推薦紀錄明細 01～06 | 使用者指定更新回顧文件第 13 節與專案記憶（非 Step 7 提議）；Step 7 另提議 S-20261119-1：flutter-ui-compare KNOWN-CAUSES 補「Pro→免費 icon 字形寬不同」 | ✅ 採用（flutter-ui-compare v0.1.2） | |
| 4 | 發票申請 01～07 | 提議 S-20261120-1：flutter-ui-compare KNOWN-CAUSES 補「多行輸入框文字低約 20px：Flutter `SLInputTextField(title: '')` 空 title 佔一行」 | ✅ 採用（2026-11-20）；另一項 S-20261120-2（KNOWN-CAUSES 補半像素造成的跨頁 1px，來自共用表格表頭修正）也採用，v0.1.4 | 回顧文件第 14.3 節已記（使用者指定的遷移流程文件，非 Step 7 提議） |
| 5 | 帳戶異動紀錄 01～07 | 提議 3 項：S-20261124-1 flutter-ui-compare KNOWN-CAUSES 補 3 條（v0.1.5）；S-20261124-2 跨專案記憶〈jsdom 沒有 focus fixup〉；S-20261124-3 專案記憶索引補這一頁 | ✅ 全部採用 | 回顧文件第 15 節是使用者指定的遷移流程文件，非 Step 7 提議 |

bench v3（SSGS-13687）的提議也被採用，但不是實際任務，不算。

表已滿，之後的卡記錄供參考：debounce 清空修正 01～03（2026-11-24）——提議 S-20261124-4（回顧文件檢查清單補「有搜尋框＋清空的列表頁」一條）——✅ 採用（2026-11-24，寫進回顧文件 4.6）。幫助中心＋客服 01～05（2026-11-25）——提議 S-20261125-1（專案記憶〈React+Next 改寫方向〉更新已完成頁面與下一步）——✅ 採用（2026-11-25）；flutter-ui-compare v0.1.7（KNOWN-CAUSES 補 2 條）是比對後使用者指示寫入，非 Step 7 提議。 司機列表卡 1 01～07（2026-12-08）——提議 S-20261208-3（flutter-ui-compare KNOWN-CAUSES 補「M3 選單：MenuItemButton 桌面多 8px 內距、MenuAnchor 面板上下實測 0」）、S-20261208-4（專案記憶〈React+Next 改寫方向〉更新司機卡 1 完成與下一步）——✅ 兩個都採用（2026-12-08；flutter-ui-compare v0.1.12、專案記憶已更新）。 司機編輯卡 2 01～06（2026-12-08）——提議 S-20261208-5（flutter-ui-compare KNOWN-CAUSES 補「`SLInputTextField` 沒傳 `verticalPadding` 時上下各 12，spaceEvenly 對話框的分配會變；`isDisabled` 時高 39、文字左 17」）——使用者採用，寫入 flutter-ui-compare v0.1.13（本體、plugin sync、存檔、SKILL_INDEX、skills-list 同步）。專案記憶〈React+Next 改寫方向〉與回顧文件結案行是 doc-update 例行更新，非 Step 7 提議。另記：比對時沒先讀 KNOWN-CAUSES，「ChoiceChip 寬＋2」「18px 對話框標題行盒 26」兩條已有的原因又重量了一遍。 車輛列表卡 1 01～06（2026-12-08）——提議 S-20261208-6（flutter-ui-compare KNOWN-CAUSES 補「Flutter 個別 Drawer 的 `_title` 可能自訂字級（車輛 16，非共用 20），整列內容偏移 4px 先查」）——✅ 採用（2026-12-08，flutter-ui-compare v0.1.14；本體、plugin sync、存檔、SKILL_INDEX、skills-list 同步）。專案記憶與回顧文件結案行是例行更新。 車輛編輯卡 2 01～07（2026-12-09）——提議 S-20261209-1（shared 記憶：TanStack Query 換 key 前 invalidate 要 `refetchType: 'none'`，否則同步重抓舊 key）——✅ 採用（2026-12-09，寫入 shared 記憶 `reference_tanstack_invalidate_before_key_change.md`）。專案記憶與回顧文件結案行是例行更新。 車輛刪除卡 3 01～06（2026-12-09）——提議 S-20261209-2（flutter-ui-compare KNOWN-CAUSES：原生 `<textarea>` 預設 monospace、不繼承頁面字型與字距）、S-20261209-3（專案記憶：「處理中」遮罩只擋滑鼠、查詢中 Esc 仍會關 antd Modal，jsdom 測不到）——✅ 兩個都採用（2026-12-09；flutter-ui-compare v0.1.15，本體、plugin sync、存檔、SKILL_INDEX、skills-list 同步；專案記憶〈React+Next 改寫方向〉已寫入）。 批量車輛編輯卡 A＋B 01～10（2026-12-10）——提議 S-20261210-1（flutter-ui-compare KNOWN-CAUSES 補「Flutter hover 有疊色但目視看不出：`styleFrom(foregroundColor: Colors.transparent)` 是 alpha 0 的黑，hover 疊黑 8%；沒設時吃 M3 預設主色 #6750A4」）——✅ 採用（2026-12-10，flutter-ui-compare v0.1.16；本體、plugin sync、存檔、SKILL_INDEX、skills-list 同步）。回顧文件結案行與進度表是例行更新。 報表分析卡 A～C 01～09（2026-12-11）——本次無需沉澱：三件學到的事已有歸處（`IconButton` compact 尺寸已在 KNOWN-CAUSES 同條原因、儲存格左右 padding 8 已在 KNOWN-CAUSES、trim 後單行寫在 `order-table.tsx` 註解與測試）。專案記憶〈React+Next 改寫方向〉與回顧文件結案行是例行更新。

系統設定通知 01～06（2026-11-26）——提議 S-20261126-1（跨專案記憶〈比對 Flutter Web 畫面〉補「兩個分頁要同帳號」）——✅ 採用；S-20261126-2（推薦紀錄公升數 `formatDartDouble` 帶 `.0`，要先實測再修）——使用者還沒回答。

額度分配 01～07（2026-11-30）——提議 S-20261130-1（flutter-ui-compare KNOWN-CAUSES 補 6 條：`Align` 在高度不限的捲動區不置中、`Container(width:)` 會被縮窄、`FaIcon` 高＝字型行高 1.043×size、常駐捲軸佔寬、`<button>` 預設 padding、固定高 flex column 等比壓扁）、S-20261130-2（flutter-ui-compare 畫面清單加「側選單收起」）——✅ 兩個都採用（2026-11-30）。專案記憶〈React+Next 改寫方向〉與回顧文件第 18 節是 doc-update 例行更新，非 Step 7 提議。

SSGS-14696 日期區間行為統一（2026-11-30）——提議 S-20261130-3（跨專案記憶：Flutter `MenuItemButton` 先關選單觸發 `onClose`、下一幀才呼叫 `onPressed`）——✅ 採用（2026-11-30，`~/.agents/memory/shared/flutter-menuitembutton-onpressed-timing.md`）。`AGENTS.md` 1.12／`list-page-header.md`「日期區間欄位」規則與 `claude-troubleshooting.md` 兩條是使用者在 stack-review 前指示寫入，非 Step 7 提議。

SSGS-14694 日期選擇器月份／年份 13 個月限制（2026-12-01）——本次無需沉澱，無提議（套件掛勾用法與「不可傳 `displayedMonthDate`」等前提已寫在程式註解，月份／年份判斷有 13 個單元測試）。

發票列表 01～07（2026-12-01）——提議 S-20261201-1（flutter-ui-compare KNOWN-CAUSES 補 3 條：block 版面相鄰 margin 合併而 Flutter Column 相加、M3 FilledButton 在桌面 VisualDensity.compact 最小寬 56、18px 標題在 Flutter 是 26 高的行盒）、S-20261201-2（專案記憶：本專案不要開 git worktree／herdr worktree，AI 文件不在版控）——✅ 兩個都採用（2026-12-01；flutter-ui-compare v0.1.9、專案記憶〈不要開 worktree〉）。另：專案記憶〈React 表格不照 Flutter 截字／裁切〉是比對時使用者指示寫入，非 Step 7 提議。

開立發票 01～05（2026-12-03）——提議 S-20261203-1（測試設定在每個測試後重置 `CenterToastHost` 的全域 store：toast 會殘留到下一個測試，造成「Found multiple elements」）；另提 S-20261203-2（專案記憶〈React+Next 改寫方向〉補不可逆寫入頁的做法與下一步）——✅ 兩個都採用（2026-12-03；S-1 commit 26db4835，S-2 已寫記憶）。另一個候選「標題列被 `IconLabel` 行高 27 撐成 43」與 S-20261201-1 已寫入 KNOWN-CAUSES 的「18px 標題在 Flutter 是 26 高」同一原因，不重複提。

SSGS-14696 補：只點 1 個日期的提示（2026-12-03）——本次無需沉澱，無提議（提示寫在程式裡一眼可見，忘了也不會出事）。任務文件、readme、CHANGELOG 同步是使用者指示，非 Step 7 提議。

儀表板卡 1 01～06（2026-12-03）——提議 S-20261203-3（flutter-ui-compare KNOWN-CAUSES：常駐捲軸那條補「垂直置中的內容整組偏移捲軸高的一半」；行高補實測表 15→21、16→23.3、20→29、22→31，`normal` 會多 2～3px）、S-20261203-4（專案記憶〈React+Next 改寫方向〉補儀表板卡 1 完成與下一步卡 2）——✅ 兩個都採用（2026-12-03；flutter-ui-compare v0.1.10、專案記憶已更新）。另：專案記憶〈React 顯示較好就不照 Flutter〉擴大到不限表格，是比對時使用者決定後寫入，非 Step 7 提議。

儀表板卡 2 01～06（2026-12-03～08）——提議 S-20261208-1（flutter-ui-compare KNOWN-CAUSES 補 2 條：fl_chart 圖表的 Y 軸上限＝資料最大值、刻度間距照 `getEfficientInterval`、格線不在柱子上；Flutter `ChoiceChip` 實際寬＝chipWidth＋2）、S-20261208-2（專案記憶〈React+Next 改寫方向〉補儀表板卡 2 完成、下一步司機管理）——✅ 兩個都採用（2026-12-08；flutter-ui-compare v0.1.11、專案記憶已更新）。另：專案記憶〈React 顯示較好就不照 Flutter〉補「假粗體字寬不追平」是使用者 12-03 決定後寫入，非 Step 7 提議。
SSGS-14705 關閉 QR 重複打 API（2026-12-09，Flutter）——提議 S-20261209-1（跨專案記憶〈iOS Simulator UI 自動化〉補「Flutter debug 版用 Dart VM 送 PointerEvent」）、S-20261209-2（專案記憶：模擬器 hot restart 後停在登入頁＝生物辨識登入沒開，不是 bug）——✅ 兩個都採用（2026-12-09；跨專案記憶〈iOS Simulator UI 自動化〉已更新、專案記憶〈模擬器重啟停在登入頁〉已寫入）。

SSGS-14858 QR 計時器停止與重建範圍（2026-12-10，Flutter）——提議 S-20261210-2（專案規則 `riverpod-state-sync.md` 補「`ref.watch(x.notifier).state` 值變了不重建」）、S-20261210-3（跨專案記憶〈iOS Simulator UI 自動化〉補存活實例要看 `getInstances`、快轉 StopWatchTimer、`kill -USR1` hot reload、同名 `_State` 要指定檔案）、S-20261210-4（專案記憶：B2B QR 模擬器測不到＋模擬器沒設位置會卡在 GPS）——✅ 三個都採用（2026-12-10；`.claude/rules/riverpod-state-sync.md` 第 7 點、跨專案記憶〈iOS Simulator UI 自動化〉已更新、專案記憶〈模擬器測快速加油 QR 的限制〉已寫入）。

前端登出 01～05（2026-12-11）——提議 S-20261211-1（shared 記憶「跨分頁登出不可自動導向登入」，React 端已有測試守住，記憶給 Flutter 與其他專案）——✅ 採用（2026-12-11，寫進 `~/.agents/memory/shared/feedback_cross_tab_logout_no_auto_login.md`）

新手引導 01～08（2026-12-11）——本次無需沉澱：學到的三件事已有歸處（條款頁 Big5 只有這一個檔、已轉 UTF-8 並寫在 commit；登入檢查不走 httpClient 寫在 `eip-landing.ts` 註解並有測試；送出鎖寫在註解並有紅燈測試）。專案記憶與回顧文件結案行是例行更新。

### 8.4 常見藉口表（5 張卡；requirements、stack-review、doc-update、doubt-check 四張表）

藉口表的效果沒辦法直接觀察，只能看「表上明列的行為有沒有還是發生」。

條件（5 張卡後判斷，二擇一）：
- 有 2 張以上卡仍做出表上明列的行為 → 表擋不住，**改成強制步驟或檢查清單**，再移除該條（只寫在表裡沒用）
- 5 張卡都沒有任何一條相關（沒碰到、也沒人引用）→ 表只佔篇幅，**移除整張表**，保留有實際事故出處的條目改寫進對應步驟

| # | 卡 | 做出表上明列的行為？（哪個 skill、哪一條） | 備註 |
|---|---|---|---|
| 1 | 操作紀錄 01～03 | ✅ doubt-check「等最後 stack-review 再一起看」：02 實作完才補審 | 當時 doubt-check 由 agent 自行判斷觸發；0.2.0 已改成標記觸發、寫程式之前跑 |
| 2 | 推薦紀錄 01～04 | ❌ 沒有：requirements 標了「未驗證」、stack-review 指定範圍（使用者要求，非偷懶不 fetch）、doc-update 沒驗到的項目保留未勾 | flutter-ui-compare 漏比主框架（標題、標誌）由使用者發現——不在任何藉口表上 |
| 3 | 推薦紀錄明細 01～06 | ❌ 沒有：stack-review 有 fetch（分支落後 origin/main 4 個 commit，屬長期 POC 分支、未合併 main，沒處理）；doc-update 沒驗到的手動項目保留未勾並寫備註 | requirements 的「需求模糊叫 grilling」改用一次問 3 題的 AskUserQuestion，偏離字面但不在藉口表上 |
| 4 | 發票申請 01～07 | ✅ 有 2 條：doubt-check「等最後 stack-review 再一起看」的變形——任務 4 頁面層是寫完才審（任務 1 的 API 層有照規定先審）；requirements「這個框架 API 我很熟」——新用法沒查官方文件、也沒標未驗證 | stack-review 有 fetch；doc-update 沒驗到的手動項目保留未勾並寫備註 |
| 5 | 帳戶異動紀錄 01～07 | ✅ 有 1 條：doubt-check「等最後 stack-review 再一起看」——任務 2（`SLSelect`）程式寫好才審；之後 `ae93784d` 又改共用元件，到 stack-review 才補跑 | stack-review 有 fetch（分支只在本機、沒有上游，照使用者指定範圍）；doc-update 第一次找追蹤表時搜尋深度不夠，誤判檔案不在 |

**判斷（2026-11-24，表滿 5 張）**：doubt-check「等最後 stack-review 再一起看」有 3 張（#1、#4、#5）做出，超過 2 張 → 表擋不住。使用者決定改成強制步驟：flutter-ui-compare v0.1.6 第 8 步「修正動到共用元件／全站樣式時 commit 前先跑 doubt-check」；doubt-check v0.3.3 常見藉口補「改動才幾行，先寫完再審」。沒有在 stack-review 加時機檢查（事後檢查擋不住；spec 審查 (e) 已會抓「複查後程式又改過」）。原條目「等最後 stack-review 再一起看」依條件應移除，**使用者決定保留**（與新增的「改動才幾行，先寫完再審」講的是不同情境）。其他條目 5 張都沒有人做出、也沒被引用。

之後的卡記錄供參考：debounce 清空修正 01～03（2026-11-24）——沒有做出表上明列的行為：doubt-check 在寫程式前用草稿跑；stack-review 有 fetch（落後 origin/main 4 個 Flutter commit，長期 POC 分支不合併，照使用者指定範圍）；doc-update 手動驗證是使用者實測通過後才打勾。幫助中心＋客服 01～05（2026-11-25）——沒有做出表上明列的行為：stack-review 有 fetch（分支沒有上游，照使用者指定範圍 `999bc727..HEAD`）；doc-update 沒在瀏覽器點的外連項目保留未勾並寫原因。 司機列表卡 1 01～07（2026-12-08）——沒有做出表上明列的行為：stack-review 照指定範圍 `4d3b705a^..c0cb5a95`（長期 POC 分支不合 main），reviewer 的發現逐條對照原文分類（匯出失敗提示修、選單方向鍵接受、Drawer 快照交給卡 2）；doc-update 沒在 staging 點過的 4 項手動驗證保留未勾並寫原因。 司機編輯卡 2 01～06（2026-12-08）——沒有做出四張表明列的行為（stack-review 先 fetch 遠端、doubt-check 都在寫程式前跑且跨模型有問、doc-update 驗證清單未做的 5 項保留未勾並寫原因）。表外：並排比對沒有叫 flutter-ui-compare skill、沒先讀 KNOWN-CAUSES。 車輛列表卡 1 01～06（2026-12-08）——沒有做出四張表明列的行為：stack-review 有 fetch（分支沒有上游，照指定範圍 `c53bf9fc..HEAD`），reviewer 發現逐條對照原文（補 2 個測試並以破壞程式確認會紅燈，其餘同司機頁接受）；doc-update 沒在 staging 點過的 5 項手動驗證保留未勾並寫原因。 車輛編輯卡 2 01～07（2026-12-09）——沒有做出四張表明列的行為：stack-review 照指定範圍 `f83a6c0f^..6116baf6`，兩個 reviewer 發現逐條對照原文分類；doubt-check 只給產物＋契約、跨模型有問；doc-update 寫入類 5 項手動驗證沒在 staging 送出，保留未勾並寫原因。表外：比對後改共用元件，照 flutter-ui-compare 規則等全部改完才跑 doubt-check（使用者指定），第 1 輪即找到成立且要修的問題。 車輛刪除卡 3 01～06（2026-12-09）——沒有做出四張表明列的行為（表外：自己補的 Esc 測試拿掉修正仍通過，紅燈檢查才發現是假測試，已刪、改 Chrome 實測）：stack-review 範圍 `79b8c715..HEAD`（分支沒有上游、刻意不合 main），兩個審查分開列、每條核實（例：遮罩擋滑鼠所以只剩 Esc 能關）；doc-update「全部刪除」沒在 staging 送出保留未勾並寫原因，其餘 4 項先補 Chrome 實測才勾；追蹤檔 `find` 第一次就找到。 批量車輛編輯卡 A＋B 01～10（2026-12-10）——做出 doubt-check 表明列的一條：「改動才幾行，先寫完再審」（任務 1 程式寫完才審，紀錄已註明）。其餘沒有：stack-review 照指定範圍 `f89539a8^..2039de5a`（分支沒有上游、刻意不合 main），兩個審查分開列、逐條對照原文；doc-update 驗證清單沒在 Chrome 逐項操作的 10 項保留未勾並寫原因，staging 送出由使用者延後。 報表分析卡 A～C 01～09（2026-12-11）——沒有做出四張表明列的行為：stack-review 範圍 `0a737e50~1..HEAD`（長期 POC 分支不合 main），兩個審查分開列、逐條對照原文（spec 的日期未確認套用經讀 `pickDay`／`update` 原文確認，歸同步卡）；doc-update 匯出實際下載（使用者延後）與窄視窗兩項保留未勾並寫原因；追蹤檔 `find` 第一次就找到。

系統設定通知 01～06（2026-11-26）——交接紀錄只寫「先改共用元件才回報」（`FlutterTooltip` 加 `maxWidth` 是先改、doubt-check 才確認既有呼叫點等價），沒寫對應哪張表的哪一條，不判斷。

額度分配 01～07（2026-11-30）——🟡 有 1 條近似：doubt-check「等最後 stack-review 再一起看」的變形——任務 4 照標記在寫程式前複查，但主張只寫 `dialogs.tsx`，頁面層的送出流程寫完沒有複查，到 stack-review 才核對（同發票申請 #4 的情況）。其餘沒有：stack-review 有 fetch（落後 origin/main 6 個 Flutter commit，與 `next/` 不重疊，照指定範圍）；doc-update 沒驗到的三項（權限擋頁、搜尋、成功流程）保留未勾並寫原因；doc-update 第一次找本追蹤表又沒往子資料夾找（同帳戶異動紀錄 #5），使用者指出位置才找到。

SSGS-14696 日期區間行為統一（2026-11-30）——🟡 有 1 條近似：doubt-check「使用者上次同意用 Codex，這次也直接跑」的反向版——任務 2 的跨模型詢問沒有重新問，而是寫「沿用任務 1 的決定跳過」，使用者事後確認跳過（沒有呼叫外部 CLI）。其餘沒有：doubt-check 兩個任務都在寫程式前用草稿跑；stack-review 有 fetch（沒有落後 origin/main）；doc-update 沒驗到的 3 項（其他篩選保留、報表 tab 共用日期、清空按鈕）保留未勾並寫原因；本追蹤表第一次就用 `find` 往子資料夾找到。

SSGS-14694 日期選擇器月份／年份 13 個月限制（2026-12-01）——沒有做出表上明列的行為：doubt-check 在寫程式前用草稿跑、第 1 輪後有問跨模型；stack-review 有 fetch（沒有落後 origin/main）；doc-update 手動驗證清單全部在 staging 實測過才打勾（箭頭翻到整月反灰的路徑沒測，寫在實際實作備註）；本追蹤表第一次就找到。

發票列表 01～07（2026-12-01）——沒有做出表上明列的行為：stack-review 有 fetch（分支刻意不合 main，照指定範圍 `9fe9f1f7..HEAD`），兩個審查分開列、發現逐項對照程式（公司清單一項自己讀 Flutter 原始碼確認）；doc-update 沒在 staging 實測的驗證項保留未勾並寫原因；追蹤檔用 `find` 找到。

開立發票 01～05（2026-12-03）——🟡 1 條：stack-review「本地 main 應該是新的，不用 fetch」——這次沒有先 `git fetch`，直接用指定範圍 `a9479aa8..HEAD`（分支刻意不合 main，範圍是本卡的 5 個 commit，結論不受影響，但照表應先 fetch）。其餘沒有：doubt-check 兩個任務都在 commit 前跑、跨模型有問；doc-update 沒在 staging 實測的 4 項保留未勾並寫原因；追蹤檔第一次就找到。

SSGS-14696 補：只點 1 個日期的提示（2026-12-03）——沒有做出表上明列的行為：沒跑 stack-review／doubt-check（只加一個 toast）；doc-update 因任務文件已是 ✅ 照 Step 3 停止，後續文件同步與本列都是使用者指示；驗收項是使用者手動測試通過後才打勾；追蹤檔用 `find` 第一次就找到。另外，外部 review 建議的 toast key（`select_date_range_message`）文字是「預設為當月份的資訊」，跟這個情境不符，所以改成新增 key。

儀表板卡 1 01～06（2026-12-03，React）——🟡 1 條近似：doubt-check「等最後 stack-review 再一起看」的變形——任務 1 的 `group-settings.ts` 複查定案後，任務 3（`2a55674f`）又在 `useBillingDate` 加了「目前公司不在清單裡直接查」的分支，沒有回頭複查，到 stack-review 的 spec 審查才指出（照 Flutter fallback，補註不改）。其餘沒有：stack-review 有 fetch（分支沒有上游、刻意不合 main，照範圍 `26db4835..947435df`），兩個審查分開列、每條發現對照程式核實（例：版型翻轉那條查到全站 `refetchOnWindowFocus: false` 而觸發不了）；doc-update 沒在 Chrome 實測的 5 項保留未勾並寫原因；追蹤檔用 `find` 第一次就找到。

儀表板卡 2 01～06（2026-12-03～08，React）——沒有做出表上明列的行為：doubt-check 都在寫程式前用草稿跑，比對後的修正只動這次新增的圖表檔案（沒動共用元件，不用跑）；stack-review 照範圍 `af7d2fae..HEAD`（分支刻意不合 main），兩個審查分開列、每條核實（例：W2 讀 fl_chart 原始碼確認 0.75→0.5，Flutter 也會顯示小數）；doc-update 沒在 Chrome 驗的 2 項（圓餅圖 badge、頁內換公司）保留未勾並寫原因；追蹤檔 `find` 第一次就找到。
SSGS-14705 關閉 QR 重複打 API（2026-12-09，Flutter）——🟡 1 條近似：doubt-check「等最後 stack-review 再一起看」的變形——草稿 3 輪後使用者定案 B'，B' 直接實作並 commit，到 stack-review 的 spec 審查才指出沒被複查，補跑 3 輪又找到 3 個要修的問題。其餘沒有：stack-review 有 fetch（沒有落後 origin/main）、兩個審查分開列、每條對照程式核實；doc-update 沒驗到的 3 項（切換付款方式、訪客、逾時與空頁）保留未勾並寫原因；追蹤檔第一次就找到。

SSGS-14858 QR 計時器停止與重建範圍（2026-12-10，Flutter）——沒有做出四張表明列的行為：doubt-check 兩組都在寫程式前用草稿跑、只給產物＋契約、跨模型有問；stack-review 有 fetch（沒有落後 origin/main），兩個審查分開列、每條對照原始碼核實（例：W1 reviewer 說「舊版靠每 1ms 重建遮住」查證不成立，仍採納修正）；doc-update B2B 兩項保留未勾並寫原因。🟡 VIP「停留 6 分鐘」項以「計時器 null＋可存取實例 0」替代判定後打勾，替代理由寫在實際實作備註。追蹤檔第一次就找到。

前端登出 01～05（2026-12-11）——沒有做出表上明列的行為：doubt-check 在寫程式前用草稿跑、只給產物與契約；stack-review 範圍照使用者指定的 commit（長期 POC 分支不合 main），spec 審查與程式審查分開列；doc-update 手動驗證清單中 dev 環境兩項沒驗、保留未勾

新手引導 01～08（2026-12-11）——做出 stack-review 表明列的一條：「本地 main 應該是新的，不用 fetch」（這次沒 `git fetch`；長期 POC 分支不合 main、照指定範圍 `ddca2ebb^..HEAD`，影響小但仍是沒照做）。其餘沒有：兩個審查分開列、逐條對照原文（「`isLoginPending` 沒測試」查證為誤報）；doc-update 手動驗證 10 項沒在真帳號做，全部保留未勾並寫原因；追蹤檔 `find` 第一次找到的是 `.bak`，改看同名正本。

### 8.5 追蹤結束（2026-12-11）

使用者 2026-12-11（新手引導結案後）決定結束本節的逐卡追蹤。四個機制的結論：

| 機制 | 結論 | 依據 |
|---|---|---|
| doubt-check | ✅ 保留 | 8.1 三張有標記的卡都找到成立且要修的問題；之後的卡（到新手引導）每張也都有 |
| source-driven | ✅ 保留 | 8.2 有找到真問題（`maskClosable` 棄用、`useSearchParams` 要包 Suspense 等）；但「附官方文件出處」多數卡沒做到，真問題多半靠讀套件原始碼＋紅燈測試找到 |
| 沉澱判斷（doc-update Step 7） | ✅ 保留 | 8.3 多數卡有提議被採用 |
| 常見藉口表 | ✅ 保留（有 1 條待決定） | 8.4 表滿時（11-24）doubt-check「等最後 stack-review 再一起看」3 張做出，已改成強制步驟。表滿之後 stack-review「本地 main 應該是新的，不用 fetch」有 2 張做出（開立發票 12-03、新手引導 12-11），**依原條件已達「改成強制步驟或檢查清單」的門檻**；兩次都是長期 POC 分支、照指定範圍審，結論不受影響。要不要改 stack-review（例如指定範圍時也先 fetch，或註明長期不合 main 的分支免 fetch）交給使用者，追蹤結束後不自動改 |

跟著改的 skill：doc-update v1.5.0 移除 Step 8（結案時補本節四張表）；doubt-check v0.4.0「退場條件」一節改成「試用結果」。本體、plugin、Skill存檔、SKILL_INDEX、skills-list 已同步。之後的卡不再在本節記錄。

**後續檢討（2026-12-11，同日）**：遷移成效檢討後列了 8 條流程優化，使用者決定如下（清單與狀態也在 artifact〈本機開發流程〉v6 一節）：
- 上線驗證關卡：不採用（這次是實驗性遷移，暫時不能 push）
- 工時自動記錄（doc-update 結案用 git 首末 commit 時間）、進度只留兩處（回顧文件 8.4＋CURRENT.md）：放 artifact 當參考，待採納。✅ 2026-12-14 使用者採用 → doc-update 1.6.0 Step 6b（工時標「（git）」、不換算人天；進度只寫專案進度總表＋CURRENT.md），全域記憶〈記錄進度要更新交接檔〉與 b2b-manager〈進度總表〉同日改成兩處
- 跨模型審查：保留在流程、先修 agy → doubt-check v0.4.1：唯讀白名單補 `sort`／`wc`／`uniq`／`tail`／`cut`／`tr`／`git diff|show|log`（上次失敗是 `find … | sort` 的 `sort` 被拒），同日用 `gemini-4-hydrogen-low` 實測通過（只測能跑，沒評估複查品質）
- 畫面比對成本：flutter-ui-compare v0.1.17（先讀 KNOWN-CAUSES、只量這頁自己的部分、網頁較完整就接受）
- 不可逆寫入用 mock 驗證：只寫 shared 記憶備忘，不進 requirements 範本
- stack-review 一律先 fetch（即上表待決定那條）：使用者採用 → stack-review v1.10.1（給了範圍或長期不合 main 也先 fetch，摘要加 Base 行）
- source-driven 改「附原始碼出處或紅燈測試」：使用者詢問好處，尚未決定。2026-12-14 使用者決定先不改（沒有實際優化的感覺）
