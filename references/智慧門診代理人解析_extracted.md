# 智慧門診代理人解析.pdf — text extraction

> Text extracted from the supplied PDF/DOCX. This is not a facsimile: images, precise equations, and layout may be lost. See MANIFEST.md for pending original binary files.

<PARSED TEXT FOR PAGE: 1 / 3>
這份 《VGHTC Queue Agent：以公開燈號資料預測門診叫號時間 並主動提醒出門的領域智
慧代理人》 提案，在章節架構、論述邏輯與技術設計上，嚴格且精準地實踐了 《期末專題提案
作業規範》 的核心要求（「AI Agent + Domain Knowledge + Data Analytics + Real-World
Application」）1 以及 《A2Z outline example》 的學術寫作骨幹 2。
以下依據兩份規範的具體標準，逐層解析該提案的內容落實與設計邏輯：


一、 摘要解析（Abstract，符合規範 A–F / A2Z SOP）
提案摘要嚴格對照了 A–F 六段式故事線 2, 3，在單一段落中完整交代：
 1.​ A (Attention Getter - 動機引題)：引用衛福部與內政部 2025 年最新數據（國人年均就
     醫 16.3 次、65 歲以上佔 20.1%）4，並以臺中榮總真實連續觀測數據引出「單一下午
     89 次停滯、診間叫號速率相差近 10 倍」的痛點 4。
 2.​ B (But - 挑戰與限制)：點出核心矛盾——現場已報到人數中位數僅為剩餘號碼的 18%
     （等待時間取決於後面的人何時出現，而非號碼差）4；現有醫院 App 與第三方工具只
     報號碼不換算時間，學術文獻則依賴病人無法取得的院內資料，且未處理「幾點出門」
     的相反風險方向 4。
 3.​ C (Cure - 解方)：提出 VGHTC Queue Agent，從病人端出發，僅使用公開看診進度建
     立領域智慧代理人 4。
 4.​ D (Development - 方法設計)：整合全天候燈號收集器、以醫師為單位的特徵工程、
     LightGBM 分位數回歸（P20/P50/P80）、叫號規則與生命週期領域知識層，以及確定性
     的「監看—推理—決策迴圈」（LLM 僅輔助分類與解釋）4。
 5.​ E (Experiments - 評估設計)：使用真實燈號資料進行時間序列回測，與滾動平均等基
     準線對比 MAE、分位數損失、覆蓋率，並加入過號率、空等分鐘與通知次數等病人端
     決策指標 4。
 6.​ F (Findings - 預期產出)：明確依作業規範標註為「預期產出」（不虛構實驗結果）3, 4，
     預期交付門診燈號資料集、優於固定規則的分位數模型，以及不蒐集個資的實用 LINE
     候診代理人 4。


二、 第一章：緒論（Introduction，符合規範 A–F 與 A2Z G–L）
本章落實「Why is this project worth doing?」的核心問題，所有論點均有客觀文獻與實測數據
支持 5-7：
  ●​ A. Attention Getter：對標 A2Z 的 G (General 現況) 2，以皮膚科單診高達 160 號、兩
     次叫號最長停滯 86 分鐘、最快與最慢診間速率差近 10 倍等實測數據破題 5。
  ●​ B. Background：介紹臺中榮總每 60 秒刷新公開 API 的特性、非先到先服務的叫號規
     則（過號插回、高齡長者自動優先排序）及固定開診生命週期 5。
  ●​ C. Problem：明確定義問題不是靜態的「現在幾號」，而是病人的兩大動態決策——「我
     的號碼幾點被叫到」與「幾點該出門才能不過號也不空等」6。
  ●​ D. Existing Limitations：對照 A2Z 的 H/J (However & Judgement) 2，條列現有工具
     以號碼為單位、學術模型依賴院內敏感資料、不確定性只防低估不防過號、LLM Agent
     在動態持續追蹤情境脆弱等四大缺口 6。
  ●​ E. Innovation & F. Contributions：對照 A2Z 的 K (Keypoint & Novelty) 2，清楚條列
     自建公開資料集、醫師為單位預測、P20/P50/P80 雙向不確定性分離、確定性護欄
     Agent 與病人端指標等創新與技術/應用貢獻 6。
<PARSED TEXT FOR PAGE: 2 / 3>
三、 第二章：相關研究（Related Work，符合 1/2 AI + 1/2 Domain 規範與
A2Z M–O）
本章精準達成規範要求的「1/2 AI Technology + 1/2 Domain Know-how」比例分配 7-9：
  ●​ A. AI Technology（約佔 50%）：探討候診時間預測文獻（Q-Lasso、分位數回歸、即時
     佇列樹模型）、排隊理論與機器學習在多優先權系統的對決（Chocron 等人的發現）、
     Conformal 預測區間校準，以及 LLM Agent 在動態追蹤中的弱點與確定性防護原則
     8。
  ●​ B. Domain Know-how（約佔 50%）：深入分析門診排隊運作本質，包括臺北與臺中榮
     總的長者與過號交錯插隊規則、病人遲到/未到（No-show）心理學研究（Zhang 等人指
     出誤差超過 20 分鐘即無效），以及現有醫院 App 的痛點 9。
  ●​ C. Summary and Research Gap & Table 1：對照 A2Z 的 O (Organize 結構化表格歸
     納) 2，設計了完整的 Article Summary Table（整理 12 篇核心文獻），並歸納出
     「Existing Research → Limitations → Research Gap → Our Project」的完整邏輯鏈
     10-14。


四、 第三章：深度領域研究（Deep Research，完全對照規範三大核心問
題）
該提案完整回答了規範要求的三大核心子題 14-18：
  ●​ 五個核心思維模式（Q1）：
  ●​ 等待是系統狀態的函數而非號碼的函數（Little's Law、佇列長度特徵）15。
  ●​ 變異比平均更重要（Kingman 近似，停滯作為事件偵測）15。
  ●​ 服務速率跟著人走（醫師個體差異大，鎖定醫師為分析單位）15。
  ●​ 風險不對稱且方向相反（預測等待時間給 P50/P80 上界；出門時間用保守的 P20 防過
     號）15。
  ●​ 系統是開放的，人會對資訊產生反應（求可信區間與及時重新推理，監測資料漂移）
     15。
  ●​ 三個最重要的專業爭論（Q2，採 A ↔ B → Evidence → Consensus → Unresolved
     結構）：
  ●​ 排隊理論 vs. 資料驅動 ML（優先權情境 ML 有優勢，但以排隊公式為保底基準線）15。
  ●​ 保守估計 vs. 準確估計（出門決策採用 P20 規則，驗證過號與空等的取捨）15。
  ●​ 先到先服務 vs. 優先權插隊（cμ 規則支持高齡優先，從外部速率分佈隱性學習插隊影
     響）15, 16。
  ●​ 十個深度理解問題（Q3）：涵蓋 Why (Q1)、What-if (Q2)、Trade-off (Q3)、Failure case
     (Q4)、Evidence (Q5)、Comparison (Q6)、Design decision (Q7)、Real-world (Q8)、
     Ethics (Q9)、Feedback loop (Q10) 等完整推論層次 16-18。


五、 第四章：系統方案與設計（Proposed Scheme，符合八大模組與技術
展示要求）
對標規範第四節與 A2Z 的 PA–PM 2, 18, 19：
  ●​ 八大模組完整架構（System Architecture，對照規範 ①–⑧ 模組）：
  ●​ 包含 ➀ User、➁ Query/Input (LINE)、➂ Planner & Reasoning Agent（確定性監看推
     理迴圈）、➃ Data Acquisition（自建 GCP 收集器與 SQLite）、➄ Analytics Engine
     （LightGBM 分位數與異常偵測）、➅ Domain Knowledge（叫號與停診規則）、➆
     Decision/Recommendation（出門時間計算與推播冷卻）、➇ Output & Interaction 17,
     18, 20, 21。
<PARSED TEXT FOR PAGE: 3 / 3>
    ●​ 繪製了標準的 Figure 1 系統架構圖，清楚標註資料流、控制流與知識注入路徑 19,
       21, 22。
    ●​ 流程圖（Flowchart）：
    ●​ 具備完整的 Figure 2 流程圖，詳細展現 Input → Processing → AI/Analytics →
       Decision → Output，並包含 60 秒監控 Loop、狀態變異事件判定、出門時間計算、人
       機互動按鈕（「我到了」、「已叫到」）及 API 故障的例外處理機制 19, 20, 22, 23。
    ●​ 具行號的演算法虛擬碼（Pseudocode）：
    ●​ 提供兩組結構分明、具行號的演算法：Algorithm 1（Agent 監看與事件決策迴圈）與
       Algorithm 2（結合領域特徵之等待時間分位數預測），清楚劃分 Agent 控制層與模型
       預測層 19, 23-28。
    ●​ 評估方法與預期成果（Evaluation & Expected Outcomes）：
    ●​ 設定時間序列回測真值（每診次首筆 \\(cur\_seq \ge N\\) 時間），建立 B0（固定時間）、
       B1（歷史平均）、B2（滾動平均）三道對照基準線，兼顧統計指標（MAE、Pinball Loss、
       Coverage）與病人實務指標（過號率、空等時間、通知頻率）24。
    ●​ 技術可行性與資料資安倫理（Technical Feasibility & Ethics）：
    ●​ 附有 Table 2 技術可行性檢查表（資料已累積 5.7 萬筆、LINE API 免費額度評估、
       GCP 試用期風險規劃）29。
    ●​ 特別說明資安與個資保護：全案僅查詢無需認證的公開進度 API，不爬取個資，訂閱結
       束即抹除使用者識別碼，證明請求頻率對醫院主機零負擔 23, 30。


總結評析
該提案全面契合規範中 Proposal 評分標準（10% 成績） 的各個維度 31：
  ●​ Introduction (20%)：緊扣超高齡化與真實觀測數據，痛點明確具體 4, 5, 31。
  ●​ Related Work (20%)：精確達成 AI 與醫療排隊領域知識對半比例，文獻摘要表與 Gap
     辨識嚴密 8-10, 31。
  ●​ Deep Research (20%)：5 個核心思維、3 大爭論與 10 個多層次問題完整對應 15-17,
     31。
  ●​ Proposed AI Agent (20%)：不是單純的 Chatbot 或回歸模型，而是以確定性事件迴圈
     為骨幹、結合領域規則的完整 Domain Agent 1, 4, 17, 31。
  ●​ Flowchart / Pseudocode / 可行性 (15%)：圖表、演算法、冷卻機制、降級策略與資安
     倫理完備 21-23, 25, 29-31。
  ●​ 誠信要求：尚未實驗部分誠實標註為預期成果（Expected Outcomes），無捏造數據，完

💡
     全符合學術與課程規範 3, 4, 24。
 如果你想針對提案中的特定區塊進行優化（例如審視演算法的邊界條件、強化 LINE Bot 互
動按鈕的防呆機制，或是擴充文獻對照表的討論維度），我可以隨時協助你展開細節探討！