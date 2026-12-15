# measured-writing：有分寸的寫作 skill

> **English summary.** Three Claude Code skills for Traditional Chinese writing. `measured-prose` is a ready-to-use skill for evidence-driven academic and essay prose. `writing-skill-builder` guides an AI agent to build a personal writing skill from a user's own essays, then keep correcting it from the user's edits. `measured-debate` spins the thinking layer off into a pre-writing thinking partner: it first asks open questions that help you complete the logic of an idea yourself, then debates it from five perspectives, and hands a settled position to the writing skill. The two writing skills share one design: a **thinking** layer (what to argue and how strongly, confirmed with the user through multiple-choice questions and a "thinking map" before drafting), a **taste** layer (sentence rhythm, register, stance), and a **calibration** layer (checking rhythm against real samples), combined into four modes. In a blind comparison of five tasks, ten model judges all preferred drafts written in the thinking mode over direct drafts (mean 7.0 vs 4.1 out of 10), with the caveats listed below.

這個 repo 收錄三份 Claude Code skill。前兩份的目的是讓 AI 寫出有邏輯、有證據意識、不帶 AI 腔的繁體中文；第三份把其中的思考層單獨抽出來，做成寫作之前的辯論。

| | 適合誰 | 位置 |
|---|---|---|
| **路線 A：直接用** | 想要一套現成的、有分寸的論證文筆：報告、書評、討論題、評論、隨筆 | [`skills/measured-prose/`](skills/measured-prose/) |
| **路線 B：自己搭** | 手上有自己的文章，想讓 AI 照**自己的**思考與文筆寫 | [`skills/writing-skill-builder/`](skills/writing-skill-builder/) |
| **辯論** | 寫文章或做決定之前，想先被問、把一個還沒想完的想法理清楚，再讓 agent 從幾個不同的視角和你辯；或讓幾個 agent 互相辯出答案 | [`skills/measured-debate/`](skills/measured-debate/) |

## 安裝

最簡單的方式是把這個 repo 的連結貼給 Claude Code，請它「照 README 幫我安裝」，它會先問你要走哪條路。

自己動手的話，先下載 repo：

```bash
git clone https://github.com/yzs-0830/measured-writing.git
```

```bash
cd measured-writing
```

再把要用的那個資料夾複製到 `~/.claude/skills/` 底下：

```bash
cp -R skills/measured-prose ~/.claude/skills/
```

```bash
cp -R skills/writing-skill-builder ~/.claude/skills/
```

```bash
cp -R skills/measured-debate ~/.claude/skills/
```

裝好之後，在 Claude Code 裡直接說：
- 路線 A：「用有分寸的文筆寫」「先想清楚再寫」「幫我潤一下」。
- 路線 B：「幫我做一份我的寫作 skill」。skill 建好之後，說「把我改的記進去」就能繼續校正。
- 辯論：「跟我辯一下這個想法」「這個計畫撐得住嗎」。想照自己的檢查重點辯，複製 `references/profile.example.md` 為 `profile.md` 並改寫。

不用 Claude Code 的話，把整個 [`skills/writing-skill-builder/`](skills/writing-skill-builder/) 資料夾交給你的 agent，請它從 `SKILL.md` 讀起；指引、範本與測試腳本都在裡面。

**選路線 B 之前請先知道：**
- **時間**：自己建一份通常要三到五天，甚至更久，依你要涵蓋的文體多寡而定，多半會分成好幾次對話。
- **材料**：至少十篇你自己寫的文章，不能是 AI 寫的或 AI 潤過的；每一輪都要看稿、修改或回答選擇題。
- **額度**：驗證時會開多個子代理同時跑測驗，會很快用掉用量額度。builder 每次都會先說明要開幾個，也提供跳過驗證的精簡版。驗證思考生成時要讓寫手與模擬者一問一答，不要叫一個子代理一次交出全部，否則在 Sonnet 上可能被安全機制擋下；處理方式寫在 builder 的指引裡。
- **急著用**：先裝路線 A 過渡，之後再用 builder 的「校正」流程，把它慢慢改成你自己的。

**適用範圍**：以中文寫作為主，各種文體都可以。路線 B 的思考層以論證文為例，寫小說、散文的作者要依指引換成自己的動作；其他語言還沒驗證過。

## 辯論：measured-debate

寫作 skill 的盲評裡，思考生成勝過直接生成的差距幾乎都在思考，所以把思考層裡「檢查」的那一半抽出來，做成一份只辯不寫的 skill。它從五個視角看一個想法：問題與落點、證據與推論、位置（站在誰的位置、漏了誰）、框架與斷裂、範圍（特定立場下的推論有沒有被說成普遍），再整合成一句總評與依影響排序的幾點，每點提出一個修正後的主張。

它像一個辯論的對手，只辯想法、不改文字。你反駁時，它只讓被駁倒的那部分；你只是重申，它就守住，並說出什麼證據會讓它改。辯完交一份很短的辯後定案，寫明定下來的主張、還在分歧的地方與只有你能決定的問題，再交給寫作 skill 排骨架、寫成文章。它的重點不是多挑問題，也不是辯贏。它先聽你說、檢查你的邏輯鏈；還有缺口時不辯，用開放的問題溫和地陪你把邏輯地圖補齊，不給預設答案；邏輯完整了才開始辯，這時換成直接、有壓力的語氣，逼你把理由說到撐得住；只提幫得上你想清楚的意見，一輪只深談一兩點、停在一個問題上，把思考的時間留給你，等你說想清楚了才交定案。每個視角都附「為反對而反對」的反例，檢查過沒問題就寫「不改」與理由，衝突的意見攤開而不平均。預設一對一，不開子代理；想讓幾個 agent 自己辯出答案時，可以開辯論小組：一個守原主張，三個當反方，開之前會先說明開幾個。它不是你的代言人：你沒想到、聽了也未必同意的角度，只要經得起檢驗就會提。視角是通用的，設定檔只寫你每次一定要它看什麼、你自己已經會問什麼，讓它往你不常去的地方推；`profile.example.md` 是一位作者的範例。

## 示範

同一道討論題（評論「公共自行車成功改變市民通勤習慣」），一份不載入任何指引，一份照 `measured-prose` 的思考生成一問一答寫成，收錄它出的選擇題、使用者的回答、思考地圖與成品，並逐項說明差在哪裡：[examples/demo-public-bike.md](examples/demo-public-bike.md)。

兩篇的大方向一致，差別在細處：沒有指引的版本寫出材料撐不住的推論，結尾自己補了建議，段落之間用「換句話說」「整體而言」串接；measured-prose 先問思考上的分岔、交地圖讓你改方向，先承認實在的正面證據再說它撐不起哪裡，材料的限制在用到時就寫明，結尾用題目的原話回答題目。

## 設計

### 三層

| 層 | 回答的問題 |
|---|---|
| **思考** | 這篇要說什麼、說到多滿、站在哪個位置說 |
| **品味** | 怎麼說出口：斷句、詞語、語域、表態、各文體的樣子 |
| **校準** | 寫完之後拿真實的文字對照節奏與關節詞 |

原則是**文章服務思考，而不是把思考塞進文章**。寫新文章時，先用選擇題把思考上的分岔問清楚（問題落在哪裡、證據指向哪裡、立場為何、判斷下到多滿），再交一張「思考地圖」給你確認，確認之後才照著地圖寫。地圖不是章節大綱，而是一條邏輯鏈，每一環都標明它和上一環的關係、靠什麼證據、強度多少。

### 四種模式

|  | 思考 | 不思考 |
|---|---|---|
| **生成** | 思考生成：選擇題 → 思考地圖 → 確認 → 寫 | 直接生成 |
| **修改** | 重整邏輯：畫出原文的地圖 → 指出問題 → 新地圖 → 重寫 | 修飾文字：論證不動，只動斷句、連接、詞語 |

### 演進

這套設計是從一份個人寫作 skill 一路改出來的：

- **第一版**是一份三百多行的條列手冊，模型照著抄，讀起來就像複製貼上。
- **改成兩層**：SKILL.md 只寫品味的「為什麼」，具體的樣子放進 references，並加上成對的「會這樣寫／不會這樣寫」，以作者的語料實測 AI 腔，而非抄錄通用的清單。這一階段最有用的資料是作者親手改的稿子：在一次潤稿中，模型的句子平均 92 字，作者改完是 62 字，斷句的規則因此整個重寫。
- **加上思考層**：品味層解決了「怎麼說」，卻管不到「說什麼」，模型寫出的結論常比作者更有見地、更尖銳，或者乾脆不表態。於是在品味之上加了思考層，並分成四種模式，讓不需要思考的修改不必多繞一圈。
- **反覆測試與修正**：每一輪都由子代理分別扮演寫手、模擬作者與評審，評審依「位置 → 觀察 → 原因 → 建議」寫下評語。過程中最穩定的一個規律是**每一次修正都會過頭**：要求表態，連不該表態的讀物心得也冒出「我認為」；整併時刪掉具體的反例，被刪掉的錯誤便原樣回來。
- **作者親改範文**：驗證時評審最常說「內容是作者的，手還不是作者的」。於是讓模型照公開版寫六段不同文體的中性範文，作者直接動手改，改定的版本收進公開版當校準範文，前後的差距歸納成通則。差距多在品味：評論缺乏力道、像幾段摘要縫在一起，結尾沒有回答題目。補了力道之後，下一輪又把實在的正面證據一起丟了，於是再補一條「力道不等於不讓步」。

逐版的改動見 [CHANGELOG.md](CHANGELOG.md)。

## 驗證

五道題目各以同一份 skill 的兩種模式寫一份，思考生成時，作者的回答由一個依原文代答的子代理提供。兩份成品匿名為甲、乙並隨機排序，每題由兩位評審（Claude Opus）先盲評、存檔，再揭曉並診斷原因。

| | 思考 | 斷句 | 詞語 | 聲音 | 整體（1–10） |
|---|---|---|---|---|---|
| 思考生成 | 4.4 | 3.1 | 3.1 | 3.3 | **7.0** |
| 直接生成 | 2.0 | 2.8 | 3.0 | 2.1 | **4.1** |

- 十位評審在盲評中全部選了思考生成那份更像作者。
- 差距集中在思考與聲音；聲音也跟著提高，是因為表態、立場、收尾都要先想清楚才寫得出來。
- 斷句與詞語兩種模式幾乎一樣，因為品味層是兩者共用的。

**限制**：
- 作者的回答是子代理代答的，它比真人回答得完整，所以結果偏樂觀。
- 只有五題，評審也都是模型。
- 有一題的部分例句曾收進 skill，不過另一題完全沒有這個問題，差距仍然一樣。

這些數字說明的是「思考層有效」，而非「寫得和本人一樣」，評審最常見的評語便是「內容是作者的，手還不是作者的」。

## 關於路線 A 的風格來源

`measured-prose` 的風格取自一位國立臺灣大學資訊管理學系與歷史學系雙主修畢業的作者，語料以大學期間的學術報告、書評與課堂短寫為主，並針對學術論證的文體特化。建置方法結合了兩邊的訓練：寫作的判準來自史學訓練中的證據意識與論證習慣，架構與驗證則採用資訊系統的分層設計與對照測試。

它反映的是一個人的寫作習慣，而非中文寫作的標準答案，也不保證符合你的偏好，使用前請對照自己的習慣調整；想要真正像你自己，請走路線 B。公開版已去個人化，不含作者的原稿與個人資料。

先前只有品味層的舊公開版，已由本版取代。

## 授權

- 文件與 skill（`.md`）：[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.zh-hant)。
- 腳本（`.py`）：[MIT](https://opensource.org/license/mit)。

使用與改作請標注來源，詳見 [LICENSE](LICENSE)。
