---
layout: default
title: 2026 電腦視覺選型指南：YOLO11 工業 AOI vs SAM 2 分割 vs MinerU OCR 實測
description:  工廠 AOI 用哪個模型不踩坑？CVPR 2026 精選 + TonTon 實測：YOLOv11 工業部署成本、MinerU vs PP-OCRv6 精度比較、SAM 2 免標註分割場景，台灣製造業工程師的視覺 AI 選型實戰指南。
permalink: /Computer-Vision
lang: zh-Hant
schema_type: service
service_type: AI Consulting
---

{% include header.html %}

---

# 👁️ 電腦視覺 (CV)・必讀資源總整理

> **編者按：** 本頁面彙整目前最主流、持續追蹤 2026 電腦視覺 (CV) 開源模型選型指南、最新發布、動態與進展。

> 如果您需要關注/追蹤更新/尋找更詳細的筆記，歡迎 ⭐ 及 Watch 我們的 **GitHub Repository**
> 👉 [**GitHub: Computer-Vision-Paper**](https://github.com/Deep-Learning-101/Computer-Vision-Paper) 👈🏻

> 📌 **技術速覽**
> 2026年工業視覺聚焦於多模態融合與少樣本 (Few-shot) 檢索。**Deep Learning 101** 彙整 YOLOv11、擴散模型及高精度 OCR 等開源技術，實務上可協助企業突破傳統 AOI 光影過殺瓶頸，提升產線良率至 99%，並降低 80% 的資料標註成本。

> ### 📅 [更新快訊](https://deep-learning-101.github.io/UPDATE)

>- **[Xiaomi-Robotics-2 (小米通用機器人基座模型，200+ 未見場景任務免微調，工廠連折 20 小時料箱，權重未釋出)](https://deep-learning-101.github.io/Computer-Vision#upd-xiaomi-robotics-2)** `[2026-12-30]` `[具身智慧]` `[機器人基座模型]` `[VLA]` `[工廠自動化]`
>- **[Look Ahead Together, Act Locally (台大與 NVIDIA 共享預測 Brain 多機器人協作，ICLR 2027)](https://arxiv.org/abs/2612.45387v1)** `[2026-12-29]` `[多機器人]` `[具身智慧]` `[共享預測]` `[ICLR 2027]`
>- **[MAGI-2 開放權重 (Sand AI 482B 音視訊生成模型，畫面與聲音同一趟生成，非商用授權)](https://huggingface.co/sand-ai/MAGI-2)** `[2026-12-28]` `[開放權重]` `[影片生成]` `[音視訊]` `[MoE]`
>- **[Molmo 3 (Ai2：開源 3D 視覺語言模型、4B／8B、Depth-Eval 83.0 勝 Gemini 4 Argon、指向加分割同一顆模型)](https://huggingface.co/blog/allenai/molmo3)** `[2026-12-03]` `[開源權重]` `[Apache 2.0]` `[3D 視覺]` `[VLM]` `[分割]`
>- **[VisionPsy2 (Tether AI Research：850M／490M 端側視覺語言模型、26 項基準平均 69.30、手機 4 秒內回覆)](https://huggingface.co/blog/qvac/visionpsy2-blog)** `[2026-12-03]` `[開源權重]` `[Apache 2.0]` `[端側]` `[VLM]` `[輕量]`
>- **[Ming-Image-0.2-Design (Ant Group inclusionAI：6B 設計專用文生圖、開源權重第一、複雜構圖與文字渲染、圖層拆到字元級)](https://huggingface.co/inclusionAI/Ming-Image-0.2-Design)** `[2026-11-26]` `[開源權重]` `[MIT]` `[文生圖]` `[設計]` `[6B]` `[AA-Image-T2I 1095]`
>- **[Nemotron-Labs-Image-30B-A3B (NVIDIA：30B 自回歸生圖模型、每 token 只激活 3B、VisualCreation 的光柵引擎、權重已上 HF)](https://huggingface.co/nvidia/Nemotron-Labs-Image-30B-A3B)** `[2026-11-25]` `[開源權重]` `[圖像生成]` `[自回歸]` `[30B-A3B]` `[VisualCreation]` `[研究授權]`
>- **[Soma-1X Lite (Amini：2B 文件智慧視覺語言模型、紙本檔案轉結構化資料、olmOCR-Bench 84.7、Apache 2.0)](https://huggingface.co/AminiTech/Soma-1X-lite)** `[2026-11-25]` `[開源權重]` `[Apache 2.0]` `[文件智慧]` `[VLM]` `[2B]` `[olmOCR-Bench 84.7]`
>- **[Kandinsky ImageSR 2.0 (Kandinsky Lab：單一步驟 2 倍／4 倍超解析、同一組權重、MIT 開源、H100 上 1K 轉 4K 約 7.8 秒)](https://huggingface.co/kandinskylab/Kandinsky-ImageSR-2.0)** `[2026-11-24]` `[開源權重]` `[超解析]` `[圖像增強]` `[一步擴散]` `[MIT]` `[最高8K]`
>- **[OCRia-nano-1 (LlamaIndex：8.1M 參數的 CPU 文件解析管線、4B 文件 VLM 蒸餾而來、ParseBench-2 59.2 勝過 Tesseract)](https://huggingface.co/llamaindex/OCRia-nano-1)** `[2026-11-23]` `[開源權重]` `[OCR]` `[文件解析]` `[CPU]` `[蒸餾]` `[ParseBench-2 59.2]`
>- **[WeMM-Video (騰訊 WeChat Vision：中英雙語全模態影片理解家族、35B-A3B 開源新 SOTA、音畫聯合推理、Apache 2.0)](https://arxiv.org/abs/2611.26409)** `[2026-11-19]` `[開源權重]` `[影片理解]` `[全模態]` `[音畫聯合]` `[MoE]` `[Apache-2.0]`
>- **[LongCat-Video-Avatar-1.6 (美團 LongCat：音訊驅動數位人影片、單支超過 10 分鐘、MIT 開源權重)](https://huggingface.co/meituan-longcat/LongCat-Video-Avatar-1.6)** `[2026-11-15]` 🔥 `[開源權重]` `[音訊驅動]` `[數位人]` `[長影片]` `[MIT]`
>- **[MiniMax H3-Image (MiniMax：單一權重文生圖加編輯、原生 4K 十秒內、社群授權限區)](https://www.minimax.io/blog/minimax-h3-image)** `[2026-11-10]` 🔥 `[開源權重]` `[文生圖]` `[圖像編輯]` `[4K]` `[16MP]` `[6步蒸餾]` `[社群授權]`
>- **[NVIDIA Cosmos 3 (四款 16B 互動世界模型檢查點：自駕多鏡頭加光達、機器人雙臂模擬，OpenMDW1.1 開源權重)](https://huggingface.co/blog/nvidia/cosmos-interactive-world-simulation)** `[2026-11-06]` 🔥 `[開源權重]` `[世界模型]` `[互動模擬]` `[自駕]` `[具身智能]` `[OpenMDW1.1]`
>- **[Gemini Omni 1.2 Flash (Google：影片生成與編輯模型首度 GA，單片 15 秒、降價三成)](https://blog.google/innovation-and-ai/technology/developers-tools/introducing-gemini-omni-1-2-flash/)** `[2026-11-05]` 🔥 `[閉源API]` `[影片生成]` `[GA]` `[對話式編輯]` `[原生音訊]` `[SynthID]`
>- * **[Xiaomi-Lens-0 (SeerRay-Lab)](https://github.com/SeerRay-Lab/Xiaomi-Lens-0)** `[2026-10]` 🔥 `[指代實例分割]` `[Qwen3.5-4B底座]` `[Mask Token]` `[視覺Latent推理]` `[Apache 2.0]`
>- * **[WeVisOne-VL (Tencent 微信視覺)](https://github.com/Tencent/WeVisOne-VL)** `[2026-10]` 🔥 `[視覺大一統]` `[物體級像素級通吃]` `[Qwen3-VL底座]` `[座標Token]` `[免SAM]` `[Apache 2.0]`
>- **[Unlimited OCR 2 (無限 OCR 2：百頁文件一次解析)](https://github.com/baidu/Unlimited-OCR)** `[2026-10-27]` 🔥 `[長文件解析]` `[SR-SWA注意力]` `[恆定顯存]` `[百頁文件]` `[MIT開源]` `[VLM文件解析]`
>- **[Hi3D V1.0 (前身 Sparc3D：參考圖＋粗網格→高解析幾何細化)](https://github.com/hi3d-official/Hi3Dv1.0)** `[2026-10-23]` 🔥 `[3D幾何細化]` `[Image-to-3D]` `[Sparse VAE]` `[1536³]` `[Hi3D Open License]` `[推論限定]`
>- **[Kanana-2-Vision Encoder (Kakao 自研 VLM 專用視覺編碼器：426M／98M)](https://huggingface.co/collections/kakaocorp/kanana-2-vision-encoder)** `[2026-10-21]` 🔥 `[視覺編碼器]` `[VLM]` `[Native Resolution]` `[韓文 OCR]` `[Kanana Open License]`
>- **[MOSS-Image (OpenMOSS 開源文生圖：5B DiT 專攻文字渲染與版面控制)](https://github.com/OpenMOSS/MOSS-Image)** `[2026-10-16]` 🔥 `[文字渲染]` `[版面控制]` `[Apache 2.0]` `[ComfyUI]`
>- **SAM-V** `[2026-09]` 🔥多視圖實例分割、SAM+VGG'T幾何感知提示、跨視角一致性、機器人感知
>- **YOLO27** `[2026-09]` 🔥 60mAP破關、雙設計架構、NMS-free、4尺寸7任務、權重未發布
>- **FiNDR** `[2026-09]` 🔥 無固定詞表、細粒度識'別推理增強LMM、VLM名稱過濾、視覺-語言原型耦合
>- **MV3DT** `[2026-07]` 🔥 多視角3D追蹤、去中心化架構、自動標定、DeepStream
>- **VisualAD** `[2026-03-09]` 🔥 零樣本異常檢測、視覺純化、多領域 SOTA [CVPR 2026]
>- **EReCu** `[2026-03-12]` 🔥 無監督偽裝目標檢測
>- **MAGIC** `[2026-03]` 🔥 少樣本缺陷生成全新 SOTA，打通「學術優雅」與「產線現實」的擴散模型神作！
>- **MoECLIP** `[2026-03-29]` 🔥 裝上一群分工明確的專家，解鎖零樣本異常檢測（ZSAD）全新工業級霸主！

---

{% include ai-share.html %}

---

### **文章目錄**
- [Anomaly Detection (異常檢測)](#anomalydetection)
- [Object Detection (目標偵測)](#objectdetection)
- [Segmentation (圖像分割)](#segmentation)
- [OCR (光學文字識別)](#ocr)
- [Diffusion Model (擴散模型)](#diffusion-model)
- [Embodied AI (具身智慧)](#embodied-ai)
- [Digital Human (虛擬數字人)](#digital-human)
- [Image Recognition (基礎圖像識別)](#image-recognition)
- [Document AI (文檔理解)](#document-ai)
- [DeepFake Detection (深度偽造偵測)](#deepfake-detection)
- [❓ FAQ (電腦視覺常見問題)](#faq)

---

### 👁️ 2026 全球電腦視覺開源模型大全：YOLO 家族與擴散模型 (Diffusion)

#### 1\. Object Detection (目標偵測與 YOLO 生態系)

*目標偵測的標準幾乎由 YOLO 家族定義。此區塊整理了目前最主流的 YOLO 版本與新世代開放詞彙（Open-Vocabulary）模型。特別標註開發源頭，方便針對地緣資安需求進行選型。*

**A. 國際大廠與台灣原生強權 (資安合規首選)**

| 模型名稱 | 開發團隊 | 💡 核心優勢與突破點 | 🚀 推薦場景 & 規格標籤 |
| :--- | :--- | :--- | :--- |
| **YOLOv11** | 🇺🇸 **Ultralytics** | **全能視覺霸主**。架構大翻新，不僅做目標偵測，還原生支援實例分割、姿態辨識與旋轉邊界框 (OBB)。 | 邊緣運算、多任務視覺 AI<br>`[歐美開源]` `[多任務支援]` |
| **YOLOv9** | 🇹🇼 **中研院 (王建堯博士團隊)** | **台灣之光！** 導入 PGI (Programmable Gradient Information) 技術，解決深層網路資訊遺失問題，參數少但準確度極高。 | 資源受限的本地端設備、瑕疵檢測<br>`[台灣開發]` `[高參數利用率]` |
| **YOLOv8** | 🇺🇸 **Ultralytics** | **生態系最完善**。雖然不是最新，但在社群中的教學、部署套件、ONNX/TensorRT 轉換資源最為豐富。 | 工業級穩定部署、初學者專案<br>`[生態豐富]` `[極易部署]` |
| **OV-DINO** | 🇺🇸 **國際學術界** | **開源工業開放詞彙目標檢測**。不需要預先定義好類別，直接用自然語言提示 (Prompt) 就能找出畫面中對應的物體。 | 零樣本 (Zero-shot) 偵測、通用場景<br>`[Open-Vocabulary]` `[前沿技術]` |

* **[VL-DINO](https://github.com/HaoZ416/VL-DINO)** `[2026-06-10]` 🔥 `[開放詞表檢測]` `[CLIP雙線並用]` `[肥訓練瘦推理]` `[長尾類別SOTA]` `[DINO架構]`
  * **核心優勢**：**打破「只吃 CLIP 文本知識、忽略視覺語意」的傳統盲點，重慶大學與香港城市大學開源首個將 CLIP 文本與視覺知識「雙線並用」注入 DINO 的開放詞表檢測（OVD）神作！** 論文（arXiv:2606.11546）提出「肥訓練、瘦推理」的精緻架構，在訓練端拆解三任務分工：QPSC（透過長尾統計篩選可靠 Query 建構正樣本，無需匈牙利匹配）、VSE（結合全局語義、批內關係與密集空間三種蒸餾損失，將 CLIP 視覺語意注入高層特徵）、以及 ORSA（利用前景色解碼器對齊前景物體與文本 Embedding）；推理時丟棄 QPSC、ORSA 及蒸餾分支以維持極致輕量。在 LVIS 零樣本評測中，VL-DINO-T 達 36.3 AP，VL-DINO-L 創下 **38.1 AP**（Fixed AP 達 40.2、Rare Fixed AP 狂飆至 **41.8**），並在 COCO 零樣本達 50.0 AP，遷移微調僅 15 epoch 即可達 57.5 AP。
  * **解決痛點 / 推薦場景**：完美解決了開放詞表目標檢測在真實場景中「類別無法窮舉、罕見長尾類別（Rare Categories）難以辨識、正樣本監督不足」，以及「直接引入大模型導致推理端算力與延遲失控」的致命痛點。 推理時可離線快取文本特徵，無需重複運行 Text Encoder。極度適合**需精準識別長尾未知類別的高精度目標檢測任務**、**開放世界（Open-Vocabulary）智慧零售與倉儲物流揀選**，以及追求**零樣本泛化與極致遷移學習效率的工業視覺研發團隊**。
  * **資源**：[🐙 GitHub 官方倉庫](https://github.com/HaoZ416/VL-DINO) | [📄 arXiv 論文 (2606.11546)](https://arxiv.org/abs/2606.11546)

* **[SFS-DETR](https://openaccess.thecvf.com/content/CVPR2026F/html/Jia_SFS-DETR_Spatial-Frequency_Selection_for_UAV_Object_Detection_CVPRF_2026_paper.html)** `[2026-06]` 🔥 `[CVPR 2026]` `[無人機小目標檢測]` `[空間-頻率自適應選擇]` `[語義對齊融合SAF]` `[96 FPS即時感知]`
  * **核心優勢**：**打破單一空間卷積與全局同質頻率調製的局限，西北工業大學團隊開源專為無人機（UAV）航拍密集小目標設計的端到端空間-頻率選擇檢測神作！** 論文發表於 CVPR 2026 Findings，基於 RT-DETR 架構提出三大創新：選擇性空間-頻率網絡（SSFNet）利用多分支深度卷積與 FFT 分組位置感知權重，自適應動態調製局部紋理與全局頻域結構；語義對齊融合（SAF）透過通道與空間精細對齊，防止淺層小目標細節被高層特徵稀釋；多分支特徵增強器（MFE）大幅提升密集目標與複雜背景的可分性。在 VisDrone 基準上，輕量版 SFS-DETR-S 以 21.1M 參數、68.5 GFLOPs 達到 **31.3% AP / 50.9% AP50**（推論速度達 96 FPS），標準版創下 **32.4% AP / 52.3% AP50** 刷新紀錄，並在 UAVDT (25.2% AP)、CODrone、UAVVaste (46.7% AP) 及 SIMD 遙感數據集上全面領先。
  * **解決痛點 / 推薦場景**：**完美解決了無人機航拍影像中「俯視視角尺度跨度大、小目標極度密集易與背景紋理混淆」，以及多尺度特徵融合時「語義錯位與微小目標特徵被高層語意稀釋導致漏檢」的工業級致命痛點。** 兼顧局部高頻細節、全局結構先驗與實時推論效率。極度適合**無人機高空巡檢與交通監測**、**災害應急搜救**、**移動平台邊緣端即時環境感知**，以及作為**遙感小目標與低空視頻理解的通用特徵提取骨幹**。
  * **資源**：[📄 官方論文 (CVF Open Access)](https://openaccess.thecvf.com/content/CVPR2026F/html/Jia_SFS-DETR_Spatial-Frequency_Selection_for_UAV_Object_Detection_CVPRF_2026_paper.html) | [📑 PDF 全文](https://openaccess.thecvf.com/content/CVPR2026F/papers/Jia_SFS-DETR_Spatial-Frequency_Selection_for_UAV_Object_Detection_CVPRF_2026_paper.pdf) | [🌐 CVPR 虛擬海報頁 (#41149)](https://cvpr.thecvf.com/virtual/2026/poster/41149) | [🏫 作者團隊主頁](https://teacher.nwpu.edu.cn/wangxuan.html)

* **[DEUS (Detecting Unknown Objects via Energy-based Separation)](https://openaccess.thecvf.com/content/CVPR2026/html/Heo_Detecting_Unknown_Objects_via_Energy-based_Separation_for_Open_World_Object_CVPR_2026_paper.html)** `[2026-03]` 🔥 `[CVPR 2026]` `[開放世界目標檢測]` `[ETF雙子空間]` `[能量分離EUS]` `[增量學習EKD]` `[OWOD]`
  * **核心優勢**：**打破「單已知空間建模」與「增量遺忘」雙重枷鎖，CVPR 2026 提出基於 ETF 幾何正交與能量分離的開放世界目標檢測（OWOD）SOTA 框架！** 論文（arXiv:2603.29954）首創兩大互補模組：**EUS（ETF 子空間未知分離）** 依託 Simplex 等角緊框架（ETF）構建互不重疊且固定免訓練的正交已知與未知子空間（各 64 維基向量），利用亥姆霍茲自由能計算雙空間能量得分與未知偏移量 $\Delta_u(\mathbf{f})$，結合能量間隔與焦點損失實現未知目標專屬特徵的顯式表徵與推理動態校準；**EKD（能量已知區分損失）** 則將分類器解耦為新舊子分類器，透過雙向能量對比正則化約束跨任務無效響應。在 M-OWODB（Task 1~3 未知召回率達 65.1 / 66.2 / 69.0）、S-OWODB（U-Rec 達 68.7、H-Score 達 70.1）及 RS-OWODB 遙感基準（Task 1 H-Score 62.5 vs 34.8 幾近翻倍）全面奪冠，且推論延遲僅增加 1.9%、FLOPs 僅增加 0.5%。
  * **解決痛點 / 推薦場景**：**完美解決了傳統 OWOD 模型「僅在已知類別特徵空間反推未知，導致已知邊緣被誤判為偽陽性、真實未知與背景噪聲糾纏漏檢」，以及「增量學習記憶回放缺乏顯式正則約束，新舊類別交叉干擾引發災難性遺忘」的致命痛點。** 徹底打破「提升未知召回必犧牲已知精度」的固有妥協。極度適合**自動駕駛動態感知與未知障礙物防撞**、**大範圍高空遙感影像新地物自主發現**、**智慧安防監控異常入侵感知**，以及各類**需持續增量學習新料號的開放環境工業視覺系統**。
  * **資源**：[📄 官方論文 (CVF Open Access)](https://openaccess.thecvf.com/content/CVPR2026/html/Heo_Detecting_Unknown_Objects_via_Energy-based_Separation_for_Open_World_Object_CVPR_2026_paper.html) | [📑 arXiv 論文 (2603.29954)](https://arxiv.org/abs/2603.29954) | [🌐 CVPR 2026 會議官網](https://cvpr.thecvf.com/)

* **[CCL (Contextual Consistency Learning)](https://openaccess.thecvf.com/content/CVPR2026/papers/Li_Consistency_Beyond_Contrast_Enhancing_Open-Vocabulary_Object_Detection_Robustness_via_Contextual_CVPR_2026_paper.pdf)** `[2026-03-29]` 🔥 `[開放詞彙檢測]` `[訓練側增強]` `[零推理延遲]` `[跨場景泛化]`
  * **核心優勢**：**打破「換個工位、光源或治具模型就飄移」的產線易碎惡夢，首創訓練側「造背景 + 壓特徵」的跨場景不變性增強範式！** 這項由哈工大深圳、鵬城實驗室與香港中文大學團隊發表於 CVPR 2026 的硬核成果，直擊開放詞彙目標檢測 (OVOD) 在工業落地時，模型極易將背景紋理與環境噪聲錯誤綁定到目標本體的致命盲區。CCL 另闢蹊徑，完全不改動上線模型結構與推理延遲：先透過「背景生成模組 (CBDG)」利用 SAM 分割前景並結合大模型與 Stable Diffusion 批量量產「同缺陷、不同治具/光照背景」的擾動樣本對；再藉由「上下文一致性損失 (CCLoss)」在視覺與文本雙重維度強制約束模型特徵，大幅將開放世界檢測指標 (OmniLabel) 強勢拉升 16.3% AP。
  * **解決痛點 / 推薦場景**：**完美解決了 PCB 質檢、金屬表面外觀、電池片及倉儲揀選等高度柔性產線中，因「批次切換、夾具變更、相機角度微調導致 Domain Shift，使線下漂亮指標一上線就崩潰」的剛需痛點。** 由於其具備「推理零負擔」與「隨插即用」的插件式可遷移特質（實測在 GLIP 與 FIBER 底座上抗背景干擾能力直接翻倍），企業能以極低成本無痛升級現有檢測器。是打造**高泛化跨工位智慧質檢系統**、**拒絕頻繁補數據重訓的工業級數據閉環管線**的次世代防翻車首選方案。
  * **資源**：[📄 論文 (CVF 原文)](https://openaccess.thecvf.com/content/CVPR2026/papers/Li_Consistency_Beyond_Contrast_Enhancing_Open-Vocabulary_Object_Detection_Robustness_via_Contextual_CVPR_2026_paper.pdf) | [📝 跨場景泛化技術解讀](https://mp.weixin.qq.com/s/tvA28GTA8kzEOSkLsFvQoA)

* **[ViT³ (ViT with Test-Time Training)](https://github.com/LeapLabTHU/ViTTT)** `[2025-12-16]` 🔥 `[視覺長序列建模]` `[線性複雜度]` `[極限省顯存]` `[CVPR 2026 Best Paper Finalist]`
  * **核心優勢**：**打破 Vision Transformer 的 $O(N^2)$ 算力死結，首創「梯度下降非線性壓縮」將推論速度暴力拉升 4.6 倍、顯存狂降 90.3% 的次世代視覺骨幹神作！** 這項由清華大學與阿里巴巴團隊聯手打造、入圍 CVPR 2026 最高榮譽（入圍率 < 0.1%）的史詩級工作，徹底顛覆了傳統 Linear Attention 易漏細節與 Mamba 隱狀態容量有限的 Failure Mode。ViT³ 引入「臨場學習 (Test-Time Training)」範式，將當前輸入的 K/V Token 視為迷你數據集，在推論當下對內部微型網路（首選 3×3 深度卷積 DWConv）進行單輪全批次自監督訓練，用非線性自適應權重完美鎖住「全域上下文 + 局部感受野」，成功在 $O(N)$ 線性複雜度下解鎖 Transformer 的極致表達力。
  * **解決痛點 / 推薦場景**：**完美解決了超高畫質影像、長影片分析、多模態長上下文及高解析度擴散模型（DiT）在邊緣設備或高併發場景下「Token 數量一拉高，顯存直接原地爆炸」的硬體高牆。** 論文推出非層級（ViT³）、四階段層級通用骨幹（H-ViT³）與擴存生成（DiT³）三大變體。實測在 1248×1248 超高畫質場景下（高達 6084 個 Token），其壓榨硬體的省流表現極具統治力。極度適合用於**4K/8K 超高畫質影音智慧安防監控**、**大尺寸醫學影像病灶微小特徵追蹤**，以及追求**極致性價比的端側 AI 部署與離線視覺檢索管線**。
  * **資源**：[🐙 GitHub 官方開源](https://github.com/LeapLabTHU/ViTTT) | [📄 論文 (arXiv:2512.01643)](https://arxiv.org/pdf/2512.01643) | [📝 慢思考與 TTT 拓撲深度解讀](https://geonuk-kimmm.github.io/UniSpector) *(註：相關技術解讀同步收錄於前沿開集社群)*

* **[ViCrop-Det](https://arxiv.org/abs/2604.26806)** `[2026-04-29]` 🔥
  * **核心優勢**：**打破小目標檢測的算力魔咒，首創「免訓練、即插即用」的空間注意力熵 (SAE) 智能裁剪框架。** 這款由華中科技大學提出的神作，巧妙利用 DETR 檢測器內建的交叉注意力分布作為「內生探針」，透過計算香農熵精準揪出模型「不確定且重要」的區域（即小目標藏身處）進行局部高解析度重檢測。僅需微幅增加約 20% 計算量，即可在 VisDrone 數據集上穩定提升近 3 個百分點的 mAP，以極高的推理幀率 (38.6 FPS) 徹底碾壓 SAHI 等暴力全圖切片方法。
  * **解決痛點 / 推薦場景**：**完美解決了 Transformer 檢測器在密集場景中「注意力被空曠背景稀釋導致微小目標蒸發」，以及傳統 SAHI 切片法「計算量線性暴增」的致命痛點。** 由於無需重新訓練且不更動網路架構，極度適合企業直接掛載於現有模型上，部署於**無人機航拍 (UAV) 密集微小物件偵測**、**自駕車遠距離行人辨識**，以及**衛星遙感影像大圖分析**等計算資源受限但需極高精度的邊緣運算場景。<br>`[免訓練即插即用]` `[小目標檢測]` `[碾壓SAHI]` `[邊緣運算首選]`
  * **資源**：[🐙 GitHub (待釋出搜尋)](https://github.com/search?q=ViCrop-Det+Hui+Wang+HUST) | [📄 論文](https://arxiv.org/abs/2604.26806) | [📝 深度解讀](https://mp.weixin.qq.com/s/UQZENPtcQ-M2AiQu41OKcg)

* **[FS-DETR](https://github.com/YT3DVision/FSDETR)** `[2026-04-21]` 🔥 `[小目標偵測]` `[頻域空間融合]` `[邊緣運算]`
  * **核心優勢**：**打破極端小目標漏檢魔咒，首創「頻域-空間」雙軌融合的輕量級檢測神作！** 基於 RT-DETR 架構進行深度魔改，創新引入二維快速傅立葉變換 (FFT2D) 提取高頻紋理，並結合空間層次注意力 (SHAB) 與可變形稀疏採樣 (DA-AIFI)。在參數僅有 14.7M（比 RT-DETR-R18 瘦身 26%）的極致輕量化條件下，仍能精準捕捉僅數十像素的微小物體，小目標檢測效能 (APₛ) 強勢輾壓 D-Fine-M 與 RT-DETRv2。
  * **解決痛點 / 推薦場景**：**完美解決了傳統 YOLO/DETR 在邊緣設備上「縮小模型就嚴重漏檢、做大模型又跑不動」，以及全局注意力容易被密集背景雜訊干擾的致命痛點。** 實測在 VisDrone (高密度交通) 與 TinyPerson (極端低對比度微小行人) 等嚴苛資料集上創下 SOTA。是打造**無人機高空巡檢 (UAV)**、**衛星遙感影像分析**，以及部署於算力極限**邊緣運算盒子 (Edge AI)** 的工業級首選。
  * **資源**：[🐙 GitHub 官方開源](https://github.com/YT3DVision/FSDETR)

* **[FT-FSOD (跨域小樣本目標偵測框架)](https://arxiv.org/abs/2603.28182)** `[2026-03]` 🔥
  * **核心優勢**：**CVPR 2026 頂會神作！首創「混合集成解碼器 (HED)」打破解碼層串行瓶頸，無需昂貴的生成式數據擴增，即可榨出底座模型的跨域極限！** 透過將 Transformer 解碼層從「純串聯」改為「分層＋並行分支」形成強大的隱式集成，並結合自動感知學習停滯期的「漸進式微調 (Progressive Fine-tuning)」策略，在 RF100-VL 跨域百大數據集榜單上大幅碾壓 SAM3。
  * **解決痛點 / 推薦場景**：**完美解決了企業在導入「冷門/邊緣場景（如：稀有工業缺陷檢測、特規醫學影像、水下探測）」時，面臨「真實標註極缺、預訓練大模型水土不服且微調極易崩潰過擬合」的致命痛點。** 無需為不同資料集痛苦手調超參數，模型在面對完全陌生的 OOD (分佈外) 雜訊樣本時展現極高克制力與穩定性，是資料受限下打造高可靠度跨域 AOI 質檢系統的工業級首選。
  * **資源**：[🐙 GitHub](https://github.com/Intellindust-AI-Lab/FT-FSOD) | [📄 論文](https://arxiv.org/abs/2603.28182)
  <br>`[小樣本偵測]` `[跨域泛化]` `[隱式集成解碼]` `[免數據擴增]`

**B. 亞洲/中國頂尖開源 (極致效能與端側特化)**

| 模型名稱 | 開發團隊 | 💡 核心優勢與突破點 | 🚀 推薦場景 & 規格標籤 |
| :--- | :--- | :--- | :--- |
| **YOLOv10** | 🇨🇳 **清華大學** | **徹底消滅 NMS**。首次在 YOLO 家族中移除後處理的非極大值抑制 (NMS)，大幅降低推理延遲。 | 即時自動駕駛、無人機視覺<br>`[無後處理]` `[超低延遲]` |
| **VisionReasoner** | 🇨🇳 **開源社群** | **統一視覺感知與推理**。利用強化學習技術，標榜效能可對標 Qwen2.5-VL 等大型視覺模型。 | 複雜場景理解、視覺問答<br>`[強化學習]` `[大模型對標]` |
| **MCL** | 🇨🇳 **AAAI 2025** | **遙感影像專家**。專為空拍、衛星圖設計的半監督目標檢測框架 (Multi-clue Consistency Learning)。 | 農業監測、空拍圖分析<br>`[遙感特化]` `[半監督學習]` |

* **[HR-SemNet (High-Resolution Network for Small Object Detection)](https://doi.org/10.1109/TIP.2026.3654770)** `[2026-03]` 🔥 `[小目標神作]` `[無人機巡檢]` `[計算量腰斬]` `[極致輕量]`
  * **核心優勢**：**徹底顛覆傳統 YOLO 瘋狂加深網路的老路，首創「高解析度主幹 + 局部上下文語義補丁」，用 5% 的參數量實現超越大模型的越級打怪！** 發表於頂級期刊 IEEE TIP 2026 的里程碑神作。該模型一針見血地指出微小目標在深層下採樣容易被抹平、且深層全局語義過強會引發背景噪訊的「相對過擬合」痛點。HR-SemNet 另闢蹊徑，主幹網路大膽瘦身，僅保留 P1/P2 兩級超高解析度特徵以鎖定幾何邊界，並在內部瓶頸層逐步嵌入輕量化 LCSM 模組。實測在不破壞小目標空間細節的條件下，比 YOLOv8-P2 基準直接暴漲 3.0 點 AP，而運算量 (GFLOPs) 狂砍 49.9%，模型參數量更是不可思議地縮減了 94.9%（僅剩 5.9M）！
  * **解決痛點 / 推薦場景**：**完美解決了無人機高空巡檢 (UAV)、衛星遙感影像分析、高密度交通監控等嚴苛場景下「微小目標在低解析度層形體消失」以及「背景噪訊導致誤檢飆高」的工業級致命痛點。** 由於徹底消滅了深層網路的冗餘計算，該架構極度適合部署於算力受限的邊緣運算盒子 (Edge AI)、嵌入式設備或穿戴式智慧硬體，是目前處理極密集、低對比度、僅數十像素微小物體的次世代輕量化首選。
  * **資源**：[📄 官方論文 (IEEE TIP)](https://doi.org/10.1109/TIP.2026.3654770) | [📊 dblp 條目](https://dblp.org/rec/journals/tip/PengCLCYX26) | [📝 中文技術解讀](https://mp.weixin.qq.com/s/AW6z4V29PrKSTCSh99RGRg)

-----

#### 2\. Diffusion Model & Video Generation (影像生成與擴散模型)

*影像生成已從單純的「文生圖 (Text-to-Image)」進化到「影片生成 (Video Generation)」與「精準控制」。本區塊區分歐美主流開源底座與亞洲大廠的高效能模型。*

**A. 國際主流底座與生態系 (設計與產能主力)**

| 模型/工具名稱 | 開發團隊 | 💡 核心優勢與突破點 | 🚀 推薦場景 & 規格標籤 |
| :--- | :--- | :--- | :--- |
| **Flux 系列** | 🇩🇪 **Black Forest Labs** | **Stable Diffusion 的真正繼承者**。目前最強大的開源生圖模型，提供 Canny/Depth/Fill 等強大控制網開發工具。 | 專業 AI 繪圖、高質量商稿生成<br>`[開源王者]` `[極致細節]` |
| **Sana** | 🇺🇸 **NVIDIA / MIT 等** | **比 FLUX 快 100 倍！** (ICLR 2025 Oral)。導入新一代架構，大幅降低生成高清圖片所需的算力與時間。 | 實時圖像生成、低算力設備<br>`[極速生成]` `[NVIDIA加持]` |
| **ComfyUI Impact Pack** | 🌐 **國際開源社群** | **最強臉部修復擴充**。ComfyUI 生態系中必裝的節點包，專治 AI 生成的人物臉部崩壞或手部變形問題。 | 人像生成、細節修補工作流<br>`[ComfyUI外掛]` `[必裝工具]` |
| **FramePack** | 🌐 **國際開源社群** | **低顯存影片生成神器**。能在 6G 顯存下跑 13B 模型，最高支援生成 1 分鐘的長影片。 | 個人創作者影片生成、低階顯卡<br>`[6G顯存]` `[長影片]` |

**B. 亞洲/中國開源大模型 (影片生成與實用工具)**

| 模型/工具名稱 | 開發團隊 | 💡 核心優勢與突破點 | 🚀 推薦場景 & 規格標籤 |
| :--- | :--- | :--- | :--- |
| **Wan-Video (萬相)** | 🇨🇳 **阿里巴巴** | **全模態、全尺寸影片生成**。阿里萬相大模型開源，具備極強的物理規律理解與高解析度影片生成能力。 | 影視特效預覽、廣告素材生成<br>`[大廠開源]` `[全尺寸]` |
| **HunyuanVideo-I2V** | 🇨🇳 **騰訊** | **高質量圖生影片**。開源了圖生視訊模型以及專屬的 LoRA 訓練腳本，客製化彈性極高。 | 動態插畫、個人化風格影片<br>`[支援LoRA]` `[圖生影片]` |
| **Phantom** | 🇨🇳 **字節跳動** | **10G 顯存可用**。支援生成 1280x720 高清影片的模型，硬體門檻相對友善。 | 社交媒體短影音、720P生成<br>`[低硬體門檻]` `[字節跳動]` |
| **HivisionIDPhotos** | 🇨🇳 **開源社群** | **智慧證件照生成神器**。全自動完成精準摳圖、換背景、裁切任意尺寸，實用性極高。 | 攝影工作室、自動化影像處理<br>`[超高實用性]` `[一鍵生成]` |
| **Index-AniSora** | 🇨🇳 **Bilibili (B站)** | **二次元特化**。B 站開源的 SOTA 動畫影片生成模型，對動漫風格的掌握度目前無人能出其右。 | 動畫製作輔助、二次元創作<br>`[動漫風格]` `[SOTA模型]` |

* **[[Wan-Streamer]](https://github.com/Wan-Video)** `[2026-05]` 🔥
  * **核心優勢**：**全球首款打破模塊拼接延遲、實現「看聽說做表情」五條件全滿的端到端全雙工音視訊交互大模型！** 阿里通義 Wan 團隊的顛覆性概念驗證神作（v0.1）。首創將語言、音訊與視訊的輸入輸出完全塞進單一 Transformer 中，利用獨創的 **Block-Causal Attention** 機制，將「可流式性（Streamability）」直接刻進模型 DNA，徹底砍掉傳統 ASR➔LLM➔TTS➔動畫拼接高達數秒的延遲死結。部署時採用創新的 **Thinker（思考者）與 Performer（表演者）雙 GPU 流水線分工架構**，在 160ms 內完美重疊執行感知、去噪與解碼，創下**模型側僅 ~200ms 的亞秒級超低響應奇蹟**！
  * **解決痛點 / 推薦場景**：完美解決了傳統虛擬數字人「只能單向傻聽、無法即時打斷、回應僵硬死板」的極割裂痛點。 具備強大的真全雙工能力，在說話時仍能持續感知使用者的目光與表情，並依據節奏做出點頭、眨眼等真實傾聽行為，更能隨時隨地被用戶打斷或主動開口評論。同時，第三階段引入 **滾動蒸餾（Rolling Distillation）** 技術，讓學生模型在自己的生成歷史上滾動訓練，徹底解決長對話流式生成的「一步錯、步步錯」畫面聲音漂移崩潰。極度適合做為**次世代高沉浸感實時視訊通話虛擬人**、**智慧全雙工語音/視訊客服 Agent** 的核心多模態大腦。
  * **資源**：[🐙 GitHub 官方倉庫](https://github.com/Wan-Video) | [📄 論文 (arXiv)](https://arxiv.org/abs/2607.03118) *(註：以阿里實際釋出連結為準)* | [📝 深度解讀](https://mp.weixin.qq.com/s/6ombnL0b7sZI5AYOrGWuMg)

* **[[Vidu S1]](https://github.com/chatfire-AI/huobao-drama)** `[2026-07-03]` 🔥
  * **核心優勢**：**國內首款消費級顯卡可流暢運行的無限實時交互視頻大模型！** 由清華大學與生數科技聯手入選 arXiv:2607.03118 的神作。首創「自回歸 AR + 擴散流式架構」，配合 TurboDiff 加速引擎與 SageAttention 技術，徹底拋棄傳統 DiT 全域一次去噪的延遲死結，在標準 540P 解析度下狂飆出 **42 FPS** 的極致實時流式渲染。獨創 **TwinCache**（帶噪歷史與乾淨歷史雙快取機制）與 Persistent Reference Context，完美解鎖「5 分鐘復刻形象、30 秒克隆聲線、全雙工即時語音驅動全身動作」的跨時代體驗，更實現連續不漂移的 24 小時無人直播。
  * **解決痛點 / 推薦場景**：徹底終結傳統 AI 數字人「只能預製短片段、動作機械僵硬、無法即時響應觀眾提問」的割裂痛點！ 研發團隊主動退守「不做 4K 影視級長片」的實用產品思維，專精通量與低延遲。極度適合**電商 24 小時實時帶貨主播**、**心理諮詢/線上教育即時答疑數字人**，以及 **AI 陪伴虛擬分身**，達成單日直播素材製作工時直接清零、互動轉化率暴增 90% 的工業級落地。
  * **資源**：[📄 論文](https://arxiv.org/abs/2607.03118) | [🌐 官網體驗](https://www.vidu.cn/vidu-stream) | [📝 深度解讀](http://mp.weixin.qq.com/s?__biz=MzkzODY5NjM5Mw==&mid=2247492799&idx=1)

---

## AnomalyDetection
**🏭 Anomaly Detection (工業異常檢測與 AOI)**

> **無監督異常檢測是突破 AOI 產線良率瓶頸的關鍵。** 導入 PatchCore 等特徵對齊架構，僅需 50 張正常樣本即可將瑕疵檢出率提升至 98% 以上。此方法有效解決工業製造中缺陷樣本稀缺的問題，降低 60% 漏檢風險。傳統 AOI (自動光學檢測) 高度依賴大量瑕疵樣本來訓練模型。但在真實工業場景中，收集數千張「特定種類」的瑕疵圖往往不切實際。近年來，異常檢測技術已轉向**少樣本 (Few-shot)** 與 **零樣本 (Zero-shot)** 學習。以下為 2025-2026 年最具代表性的開源方案：

### 🏆 CVPR 2026 異常檢測精選速覽

本章收錄大量 CVPR 2026 論文，以下速覽表方便快速定位各篇重點；詳細內容請見對應子節。

| 論文名稱 | 子節 | 核心技術 | 推薦場景 |
| :--- | :--- | :--- | :--- |
| **Omni-AD** | 本節頂層 | 大規模工業通用基準，150 個品類 | 跨品類選型初篩 |
| **Rethinking Transfer Learning (DINOv3 vs ImageNet)** | 本節頂層 | 預訓練路線實測對比 | AOI 演算法選型 |
| **Fine-VAD** | §1 零樣本 | 漸進式跨粒度學習，mAP +47.7% | 智慧安防、工安行為預警 |
| **CoPS** | §1 零樣本 | 條件化動態提示詞，AUROC 92.5% | 工業/醫療冷啟動場景 |
| **GS-CLIP** | §1 零樣本 | 文本幾何翻譯＋視覺雙流，3D 異常檢測 | 精密元器件 3D 品管 |
| **LAVIDA** | §1 零樣本 | 合成偽異常、零依賴真實數據 | 開放世界安防、產線監控 |
| **AG-VAS** | §1 零樣本 | 可學習錨點 Token，像素級二值分割 | 工業與醫療零樣本分割 |
| **UniSpector** | §1 零樣本 | 頻域＋角間隔對比，開集缺陷識別 | PCB/電池片/金屬表面跨工位 |
| **ADSeeker** | §1 零樣本 | 多模態 RAG 知識庫＋Q2K 精準檢索 | 離線復判、稀缺樣本場景 |
| **FastRef** | §2 少樣本 | 特徵遷移＋最優傳輸迭代，Plug-and-Play | 多樣少量產線冷啟動 |
| **SubspaceAD** | §2 少樣本 | PCA 子空間＋YOLO 雙引擎，1-shot | 邊緣運算、換線 AOI |
| **SynSur** | §2 少樣本 | 生成即標註端到端管線，LoRA 微調 | 新品早期質檢、罕見瑕疵補強 |
| **Boxes2Pixels** | §2 少樣本 | 框標註轉像素分割，161 FPS | 風機/表面污損即時邊緣運算 |

> 💡 **選型建議：** 若完全無缺陷樣本 → 優先看 §1 (CoPS / LAVIDA / GS-CLIP)；若有少量樣本 → 看 §2 (FastRef / SubspaceAD)；若需跨品類統一部署 → 看 §3 (Uni-RCM)。

* [SRA-Det](https://github.com/lorebianchi98/FG-OVD) [2026-03-17] 🔥 [開放詞彙檢測] [細粒度屬性] [CVPR 2026] [工業質檢]
  * **核心優勢**：**首創結合多語義切面抽取、Soft-min 聚合與自動屬性擴標流水線的細粒度開放詞彙檢測框架 (SRA-Det)，在 FG-OVD 零樣本測試中取得 54.9 mAP，專項微調後達 67.8 mAP。**
  * **解決痛點**：傳統開放詞彙檢測（OVD）過度依賴長文本全局匹配，容易因類別詞壓過顏色、材質、部位等弱屬性而導致產線上「類別對了、屬性錯了」的誤檢；改善方式是將檢測指令拆解為多組語義切面進行獨立核對，並透過 soft-min 聚合實現產線級的關鍵屬性「一票否決」聯合判定。

* **[Rethinking Transfer Learning for Industrial Inspection: DINOv3 vs. ImageNet Pretraining Across RGB and X-ray Tasks](https://arxiv.org/abs/2605.23472)** `[2026-05]` 🔥 `[工業選型指南]` `[遷移學習重新審視]` `[反直覺硬核實測]`
  * **核心優勢**：**一針見血戳破視覺基礎模型「全能萬用」的神話，為產線 AOI 演算法選型提供最清醒的硬體算力與天花板帳本！** 這篇發表於 CVPR 2026 (Findings) 的里程碑論文，不談學術站隊，直接將當前最強自監督基礎模型 DINOv3 與傳統 ImageNet 監督預訓練丟進真實工業任務（Severstal 鋼板劃傷、Rubber Rings 橡膠缺陷、GDXray 鑄件氣孔等）進行硬碰硬實測。研究給出兩大反直覺技術定性：第一，在可見光 (RGB) 表面缺陷上，DINOv3 紅利極度依賴「全參數微調」，「凍結 Backbone 躺贏」完全是偽命題；第二，在 X-ray 等非可見光強模態偏移任務中，DINOv3 明顯翻車，傳統 ImageNet 預訓練反而從頭到尾展現驚人的穩健度。
  * **解決痛點 / 推薦場景**：**完美解決了自動光學檢測 (AOI) 團隊在專案早期「盲目追新押錯預訓練路線，導致後期天價標註人力、產線節奏與 GPU 算力全面返工」的骨灰級痛點。** 這是資安架構師與演算法工程師在決定模型底座時的「避坑指南」：如果你的專案是**可見光表面瑕疵檢測且算力允許放開骨幹全微調**，果斷選 DINOv3 以換取超高收斂上限；如果是**焊縫透照、安檢、無損探傷 (NDT) 等工業透視場景**，請堅守 ImageNet 監督預訓練，那才是工程上最保險、最不易翻車的解法。
  * **資源**：[📄 官方論文 (arXiv:2605.23472)](https://arxiv.org/abs/2605.23472) | [📝 實驗復盤與遷移學習資料包](https://mp.weixin.qq.com/s/pbPTSgD97i-DfK_hu0SNBQ) *(註：參考資料來源與導讀對應)*

* **[Omni-AD: A Large-scale and Versatile Benchmark for Industrial Anomaly Detection](https://omni-ad.github.io)** `[2026-06-25]` 🔥 `[工業異常通用基準]` `[真實產線數據]` `[雙協議評測]` `[大模型質檢噩夢]`
  * **核心優勢**：**徹底打破 IAD 領域效能飽和僵局，首創相容傳統無監督與多模態大模型 (MLLM) 雙協議的 3.5 萬張真實產線巨量基準！** 由浙江大學、海康機器人、西交大與中大（深圳）發表的 CVPR 2026 燈塔級工作。數據庫直接覆蓋 16 個工業賽道、150 個真實流水線產品類別（規模達 MVTec 的 10 倍）。最破壞性的創新在於它填補了 MLLM 在工業質檢上的評測空白，定義了「缺陷判別、細粒度分類、視覺定位 (Visual Grounding)」三級遞進任務，並經人工與 U-Net 雙重循環像素級精細標註，成為檢驗 AI 演算法是否具備真實產線落地能力的硬核試金石。
  * **解決痛點 / 推薦場景**：**完美解決了傳統工業異常檢測（IAD）基準在實驗室指標動輒破 99% 飽和、導致選型失效，以及多模態大模型在開放世界泛化強、一進產線「精準定位」卻集體崩潰的致命盲區。** 橫向評測揭露了殘酷的現實：最強的 Qwen3-VL-Thinking (30B) 在零樣本定位任務上的 F1 分數僅 26.20%（人類專家為 79.32%），而經典 PatchCore 的 AUPRO 也在這直接跌破 82%。這套大規模通用基準極度適合**企業進行大模型質檢方案與檢索演算法的選型初篩**、**中大型智慧製造廠建構跨品類少樣本預訓練模型底座**，是演算法團隊跨越「線下指標漂亮，上線誤檢漏檢不斷」工程鴻溝的剛需利器。
  * **資源**：[📄 論文 (CVF Open Access)](https://openaccess.thecvf.com/content/CVPR2026/papers/Shi_Omni-AD_A_Large-scale_and_Versatile_Benchmark_for_Industrial_Anomaly_Detection_CVPR_2026_paper.pdf) | [🌐 專案主頁](https://omni-ad.github.io)

### 1. 結合 LLM 與多模態的零樣本檢測 (Zero-shot AD)
利用大語言模型或 CLIP 龐大的常識庫，在「沒看過瑕疵樣本」的情況下，直接透過文字描述或視覺特徵揪出異常。

* **[Fine-VAD (Fine-Grained Video Anomaly Detection)](https://teacher.bupt.edu.cn/zhuangzirui/zh_CN/index.htm)** `[2026-06]` 🔥 `[細粒度異常檢測]` `[影片安防]` `[CLIP多級對齊]` `[漸進式學習]`
  * **核心優勢**：**打破傳統 VAD「只能抓錯、無法指認」的極限，首創「漸進式跨粒度學習」的影片理解神作！** 這篇 CVPR 2026 來自北京郵電大學的重磅論文，徹底拋棄了「一上來就逼模型硬背細分類」的低效煉丹法。透過凍結的 CLIP 圖像編碼器搭配時序適配器 (Temporal Adapter)，它巧妙引導模型經歷「粗粒度 (正常/異常) → 中粒度 (K-Means 宏類別) → 細粒度 (具體異常)」的三層語意洗禮。這套降維打擊策略在 UCF-Crime 權威基準上將 mAP 狂暴拉升近 47.7%，且依然保持 43.25 FPS 的即時推論速度！
  * **解決痛點 / 推薦場景**：**完美解決了智慧城市與園區監控中「光知道有異常還不夠，必須精確分辨是縱火、鬥毆還是車禍才能派單應變」的實戰痛點，並強勢克服了異常行為類內變異大、類間極易混淆的死穴。** 這套不依賴海量細粒度標註的學習範式，極度適合用來打造**城市級智慧安防監控系統 (City Security)**、**工廠/工地高危險工安行為預警**，以及**長影片弱監督理解的自動化 AI 巡檢大腦**。
  * **資源**：[📄 官方論文 (CVPR 2026)](https://openaccess.thecvf.com/content/CVPR2026/papers/Zhang_Fine-VAD_Towards_Fine-Grained_Video_Anomaly_Detection_via_Progressive_Cross-Granularity_Learning_CVPR_2026_paper.pdf) | [🌐 作者實驗室主頁 (追蹤開源動態)](https://teacher.bupt.edu.cn/zhuangzirui/zh_CN/index.htm)

* [VisualAD](https://github.com/7HHHHH/VisualAD) [2026-03-09] 🔥 [零樣本異常檢測] [CVPR 2026] [視覺純化] [多領域 SOTA]
  * **核心優勢**：**首創完全去除文本編碼器的純視覺零樣本異常檢測框架，透過在凍結 ViT 中引入異常/正常雙可學習 Token、空間感知交叉注意力 (SCA) 與自對齊函數 (SAF)，在 13 個工業與醫療基準上全面斬獲 SOTA。**
  * **解決痛點**：傳統方法高度依賴 CLIP 文本分支與跨模態對齊，容易導致訓練不穩定與參數冗餘；改善方式是完全捨棄文本模態，直接在純視覺特徵空間學習正常與異常原型，將可訓練參數減少 99% 以上，並大幅提升訓練曲線的平滑度與收斂穩定性。

* **[WinCLIP (Zero-/Few-Shot Anomaly Classification and Segmentation)](https://github.com/caoyunkang/WinClip)** `[2023-06]` 🔥 `[零樣本AOI]` `[CLIP特徵升維]` `[狀態提示詞]` `[冷啟動救星]`
  * **核心優勢**：**打破工業 AOI 瑕疵檢測「冷啟動無缺陷樣本」的死局，首創基於 CLIP 的零/少樣本異常分割框架！** 這篇 CVPR 2023 的開創性神作，巧妙解決了通用 CLIP 模型「只見全局物體、不見局部微小瑕疵」的缺陷。透過引入「多尺度窗口化 (Windowing)」提取特徵，並結合涵蓋破損、污染等描述的「狀態提示詞 (State Prompts)」，WinCLIP 能在完全不看過任何缺陷樣本的條件下，精準定位異常區域。其進階版 WinCLIP+ 僅需 1~4 張「正常良品」照片作為參照記憶，AUROC 即可強勢突破 95%。
  * **解決痛點 / 推薦場景**：**完美解決了新產品剛投產時「缺陷樣本極度稀缺、無法訓練專用模型」的致命痛點。** 徹底改變過去「先收壞樣本才能上線」的傳統思維，讓模型能力變成開箱即用的配置。極度推薦給面臨**少量多樣 (High-Mix Low-Volume) 生產線的 AOI 團隊**，是工廠新料號冷啟動、初期異常預先篩檢，以及建構「跨品類通用質檢平台」的最佳起手式。
  * **資源**：[📄 官方論文 (CVPR 2023)](https://openaccess.thecvf.com/content/CVPR2023/papers/Jeong_WinCLIP_Zero-Few-Shot_Anomaly_Classification_and_Segmentation_CVPR_2023_paper.pdf) | [🐙 GitHub (非官方開源復現)](https://github.com/caoyunkang/WinClip)

* **[CoPS (Conditional Prompt Synthesis for Zero-Shot Anomaly Detection)](https://arxiv.org/abs/2508.03447)** `[2026-07]` 🔥 `[零樣本跨域]` `[條件化動態提示]` `[工業醫學雙全能]` `[SAGA空間感知]`
  * **核心優勢**：**徹底打破 CLIP 靜態提示詞無法泛化未知缺陷的魔咒，首創「看圖說話、現場合成提示詞」的自適應工業異判神作！** 這項由中科大、清華與華中科大等頂尖團隊發表的 CVPR 2026 最新前沿成果，直擊傳統 AdaCLIP 和 AnomalyCLIP 提示詞「寫死」、無法應對產線多樣化真實特徵的痛點。CoPS 透過「顯式狀態 Token 合成 (ESTS)」提取精準的正常/異常局部視覺原型，並利用 VAE 隱式採樣融合跨類別語義 Token，將冰冷的文字模板升級為可隨輸入影像動態調整的「條件化提示詞」。在工業與醫學 8 大主流資料集上（包含 MVTec-AD、VisA 與 BrainMRI）橫掃全場，創下平均分類 AUROC 92.5%、分割 AUROC 94.1% 的歷史新高紀錄。
  * **解決痛點 / 推薦場景**：**完美解決了工業與醫學「冷啟動」場景下，因未知缺陷、長尾分佈形態、強大跨類別域偏移，導致傳統多模態模型「看得懂概念，卻框不準局部極小瑕疵」的致命盲區。** 透過其空間感知全局–局部對齊機制 (SAGA)，能將粗粒度的原型匹配完美過渡到細粒度像素級定位，可清晰抓出螺絲微小劃痕或大腦 MRI 病灶。極度適合用於**高度多樣少量（High-Mix Low-Volume）的工件表面瑕疵柔性初篩**、**高精確度醫療影像（HeadCT / BrainMRI）全自動病灶快速篩查**，以及缺乏大量缺陷樣本的**次世代多模態視覺 Agent 質檢管線**。
  * **資源**：[📄 論文](https://arxiv.org/abs/2508.03447) | [📝 深度技術解讀](https://mp.weixin.qq.com/s/pbPTSgD97i-DfK_hu0SNBQ)

* **[GS-CLIP (Geometry-Aware Prompt and Synergistic View Representation Learning)](https://github.com/zhushengxinyue/GS-CLIP)** `[2026-03-29]` 🔥
  * **核心優勢**：**首創「文本幾何翻譯 + 視覺雙流並行」兩階段框架，打破 2D 投影的有損壓縮盲區，全面制霸零樣本 3D 異常檢測！** 這篇由蘇州大學與清華大學 AIR 團隊聯手發表的 CVPR 2026 重量級神作，徹底解決了現有方法將 3D 點雲壓平至 2D 時，關鍵立體幾何細節大量丟失的致命缺陷。GS-CLIP 在文本端透過「幾何缺陷蒸餾模組 (GDDM)」動態將 3D 局部與全域形狀特徵翻譯為提示詞，讓 CLIP 預先理解幾何結構；在視覺端則利用 Depth-LoRA 技術結合「協同精煉模組 (SRM)」，完美實現外觀紋理（RGB）與整體結構（Depth）的雙流深度融合。在 MVTec3D-AD、Real3D-AD 等四大權威數據集上全面碾壓 PointAD，O-AUROC 平均強勢提升 1.8% 以上。
  * **解決痛點 / 推薦場景**：**完美解決了智慧製造 AOI 質檢中「商業機密與數據隱私導致缺陷樣本極度稀缺」，以及傳統單模態投影易因「光照偽影或幾何特徵微小」造成嚴重漏檢的痛點。** 無論是餅乾表面的細微凹坑，還是汽車精密零件、電纜接頭的微小劃痕，GS-CLIP 都能精確分割異常區、抑制正常區誤報，且在跨數據集（cross-dataset）遷移下效能幾乎不掉點。極度適合用於**工業精密元器件缺陷無人化柔性抽檢**、**零樣本開放世界 3A 級品管系統建構**，以及需要直接將 2D 大模型超能力無損遷移至 3D 點雲感知的工業級開發團隊。
  * **資源**：[🐙 GitHub 官方開源](https://github.com/zhushengxinyue/GS-CLIP) | [📄 官方論文 (CVF)](https://openaccess.thecvf.com/content/CVPR2026/papers/Deng_GS-CLIP_Zero-shot_3D_Anomaly_Detection_by_Geometry-Aware_Prompt_and_Synergistic_CVPR_2026_paper.pdf) | [📝 深度解讀](https://mp.weixin.qq.com/s/pbPTSgD97i-DfK_hu0SNBQ)

* **[[CVPR 2026] LAVIDA (No Need For Real Anomaly: MLLM Empowered Zero-Shot Video Anomaly Detection Framework)](https://github.com/VitaminCreed/LAVIDA)** `[2026-07-11]` 🔥
  * **核心優勢**：**徹底顛覆「先採集真實異常才能訓練」的傳統範式，首創利用語義分割數據集「現場合成偽異常」的零樣本視頻檢測史詩級神作！** 這篇由北京郵電大學與西北工業大學發佈於 CVPR 2026 的代表性工作，大膽拋棄了對真實視頻異常（VAD）數據的依賴。框架引入多模態大模型（MLLM）深厚的語義推理能力，並針對時空稀疏性創新設計「視覺 Token 逆向注意力壓縮機制」，在過濾高達 93% 冗餘背景 Token 的同時，將隱藏的異常特徵完美突出。後端串聯多尺度語義投影器與 SAM2 掩碼解碼器，直接重新定義了開放世界中的視頻幾何感知能力。
  *  **解決痛點 / 推薦場景**：完美解決了傳統安防、產線監控中「異常屬於極小機率事件、樣本收集極度困難」，以及異常定義高度依賴上下文（如奔跑在操場與在銀行含義截圖相反）的工業級痛點。 依靠「不用真實異常也能訓」的底層逻辑，模型在開放世界中展現出令人震驚的泛化實力：在 UBnormal、ShanghaiTech、UCF-Crime 與 XD-Violence 四大時序榜單上零樣本全線奪冠（XD-Violence AP 直衝 90.62%），且在 UCSD Ped2 像素級空間定位上更是以 87.68% AUC 狂勝過往 SOTA 超過 12 個百分點。極度推薦用於**開放世界無人智慧安防系統**、**多樣少量工業產線突發事故追蹤**，以及需要**極低硬體負載與抗干擾能力的多模態 Agent 視覺管線開發**。
  * **資源** Preserved：[🐙 GitHub 官方開源](https://github.com/VitaminCreed/LAVIDA) | [📄 官方論文 (arXiv:2508.03447)](https://arxiv.org/abs/2508.03447) | [📝 深度技術解讀](https://mp.weixin.qq.com/s/tvA28GTA8kzEOSkLsFvQoA)

* **[AG-VAS (Anchor-Guided Zero-Shot Visual Anomaly Segmentation)](https://github.com/xiaozhen228/AG-VAS)** `[2026-03-05]` 🔥 `[零樣本二值分割]` `[語義錨點黑科技]` `[開箱即用]` `[強泛化]`
  * **核心優勢**：**打破 CLIP 的效能天花板，首創「看一眼就知道哪裡不對勁」並直接輸出像素級二值分割掩碼的次世代大模型神作！** 這篇由中科院自動化所發佈於 CVPR 2026 的頂會工作，精準解決了傳統 AnomalyCLIP、WinCLIP 等方法「定位模糊、需要通風報信（啟發式閾值/經驗調參）」的致命硬傷。AG-VAS 在大模型詞表中革命性地擴展了三個可學習的錨點 Token (`[SEG]`, `[NOR]`, `[ANO]`)，將抽象的「孔洞、劃痕」等異常轉化為具體視覺實體，並結合「語義–像素對齊模塊 (SPAM)」完美抹平高層語意與像素特徵的巨大鴻溝，不需經驗閾值即可直接生成極致乾淨的二值化 Anomaly Mask。
  * **解決痛點 / 推薦場景**：**完美解決了工業缺陷檢測與醫療影像中「新類別樣本極度稀缺、機密隱私受限」，以及傳統多模態模型極易「混淆前景/背景與過度分割」的痛點。** 由於內建了專為分割打造的 Anomaly-Instruct20K 指令微調數據集，模型具備恐怖的跨域泛化能力——在完全未接觸醫療圖的情形下，直接越級吊打 LISA 等基線。在 MVTec-AD、KSDD2 和 ColonDB 等 6 大工業/醫學數據集上創下 AP 與 IoUano 的壓倒性 SOTA（正常圖像拒絕率高達 87.7%）。極度適合需要**零樣本、多模式互動式分割（如先描述再分割、對話中分割）**，以及追求**真正工業級、即插即用自動化質檢線**的演算法團隊。
  * **資源**：[🐙 GitHub 官方開源](https://github.com/xiaozhen228/AG-VAS) | [📄 論文 (arXiv:2603.01305)](https://arxiv.org/abs/2603.01305) | [📝 技術深度解讀](https://mp.weixin.qq.com/s/pbPTSgD97i-DfK_hu0SNBQ)

* **[UniSpector (Spectral-Contrastive Visual Prompting)](https://geonuk-kimmm.github.io/UniSpector)** `[2026-04-23]` 🔥 `[開集缺陷識別]` `[視覺提示大模型]` `[免重訓冷啟動]` `[SOTA 霸主]`
  * **核心優勢**：**打破傳統視覺提示模型的嵌入坍塌魔咒，首創「空域-頻域雙域編碼 + 角度間隔對比約束」的工業級開集缺陷識別神作！** 這項由全球電池巨頭 LG Energy Solution 發表於 CVPR 2026 的里程碑工作，直擊現有 GroundingDINO、YOLO-World 等文本/視覺提示模型在工業質檢落地時「無法對缺陷細分類、跨產品域直接失效、以及類內差異大導致特徵四散漏檢」的致命短板。UniSpector 革命性提出 SSPE 編碼器，引入 2D 傅立葉頻域分支（徑向頻譜）消除缺陷旋轉與光照偏差；並首創 CPE 對比正則模組，借鑑 ArcFace 引入角間隔損失，強制提示嵌入形成有序的「角流形」，讓同類緻密聚類、異類強制拉開。每類僅需 1~3 張提示圖即可達效能飽和，整體開集檢測 AP⁵⁰ᵇ 狂飆至 40.9%，相對最強基線（T-Rex2）暴產 19.7% 的碾壓級性能跨越！
  * **解決痛點 / 推薦場景**：**極大程度攻克了智慧製造品質管控中「產線一換批次/光源/載具模型就不穩」、未知缺陷「只能判斷異常卻無法細分類溯源維修」、以及「每次出新瑕疵都要海量標註與完整重訓」的骨灰級落地痛點。** 論文同步開源了首個視覺提示開集缺陷專用基準 **InsA**（包含 7 套數據集、360 類缺陷）。得益於推理解耦設計（提示嵌入可離線預計算快取），在線僅做目標檢測/分割，且對高斯模糊容錯與人工粗標框具備極強魯棒性。極度適合用於 **PCB / 電池片 / 金屬表面外觀的跨工位柔性檢測**、**零樣本/小樣本工業開集瑕疵隨插即用質檢線**，以及追求**兼顧已知缺陷高精度與未知缺陷強泛化**的次世代工業級 AOI 系統。
  * **資源**：[🐙 Project & Code](https://geonuk-kimmm.github.io/UniSpector) | [📄 論文 (arXiv:2604.02905)](https://arxiv.org/abs/2604.02905) | [📊 InsA 基準數據](https://geonuk-kimmm.github.io/UniSpector)

* **[ADSeeker (Knowledge-Grounded Reasoning Framework)](https://arxiv.org/pdf/2508.03088)** `[2026-07-11]` 🔥 `[多模態異常推理]` `[多模態 RAG]` `[零樣本 SOTA]` `[稀疏特徵定位]`
  * **核心優勢**：**首創結合「圖文對齊知識庫 + 鑰匙配鎖多模態檢檢索」的工業異常推理框架，為視覺大模型換上具備技術解釋力的「質檢專家大腦」！** 這項發表於 CVPR 2026 的重量級突破，徹底顛覆了傳統大模型在工業質檢中「只能看圖盲猜、定位模糊且極易產生技術幻覺」的骨灰級硬傷。ADSeeker 核心打造了 SEEK-M&V 首個圖文對齊的工業缺陷知識庫，並透過雙映射矩陣的 Q2K RAG 技術，在聯合特徵空間進行 Key-Lock 多模態精準檢索，避免傳統 RAG 視覺細節與文本語義對不齊的窘境。更驚豔的是，它採用層次化稀疏提示（HSP）搭配 $\ell_1$ 稀疏懲罰，強制模型收斂注意力、只提煉與異常強相關的特徵分量，讓零樣本異常檢測（ZSAD）在多個工業與醫學數據集上刷新全面超越前人的 SOTA 紀錄（平均 AUROC 達 94.0%）[cite: 1]。
  * **解決痛點 / 推薦場景**：**完美解決了通用多模態大模型（MLLM）在產線落地時「缺乏工業領域缺陷常識」，以及無法說出技術成因，只會無腦輸出「圖像中有一處異常」粗糙廢話的致命短板[cite: 1]。** 模型藉由 AD Expert 模組將查詢圖與正負文本做細粒度比對，產生精準的像素級異常定位分數[cite: 1]，引導解碼器給出諸如「劃痕長度、微位移成因」等老師傅等級的專家推理敘述[cite: 1]。在 MMAD 異常推理基準中，其判別與分類性能相對傳統 Qwen2.5-VL 暴力拉升[cite: 1]。由於其運算開銷較大（~28 GiB VRAM / ~6.14s），工程落地極度適合用於**需要高階邏輯推理與成因判因的離線復判、抽檢分析工站**[cite: 1]，或是作為**多 SKU、小批量且異常樣本稀缺產線的知識增強系統**[cite: 1]。
  * **資源**：[📄 論文 (arXiv)](https://arxiv.org/pdf/2508.03088) | [📊 MMAD 基準數據集](https://www.selectdataset.com/dataset/bc4b8d954262947d3ffe1370029e4eb0/MMAD)

* **[JUDO](https://github.com/woodavid31/JUDO)** `[2026-05]` 🔥
  * **核心優勢**：**打破通用大模型產線翻車魔咒，首創「對照式定位＋領域知識內化＋GRPO 推理對齊」的工業異常多模態推理器。** 這款 ICLR 2026 頂會神作基於 Qwen2.5-VL-7B 打造，徹底拋棄外掛 RAG 容易引發幻覺與邏輯偏離的弱點。它透過輸入「正常標準件與待檢件」進行視覺並置對照 (SegJux)，將工業質檢標準深植於模型權重 (DomInj)，並利用多層獎勵函數 (GRPO) 嚴格約束空間定位與工藝邏輯。在 MMAD 基準測試中，以 81.20% 的平均準確率強勢擊敗 GPT-4o。
  * **解決痛點 / 推薦場景**：**完美解決了傳統視覺大模型 (VLM) 在工業現場「看得出異常，卻給不出符合工藝邏輯的解釋」的致命痛點。** 它的輸出不再只是模糊的「合格/不合格」，而是能精準定位缺陷並解釋對裝配或密封的影響，讓 AI 推理真正可被人工複核。極度適合企業用來建構**次世代 AOI 瑕疵問答系統**、**自動化品質工程追溯 (SPC) 流程**，以及**產線專家級決策輔助大腦**，打通工業質檢的最後一哩路。<br>`[產線質檢大腦]` `[GRPO推理對齊]` `[超越GPT-4o]`
  * **資源**：[🐙 GitHub](https://github.com/woodavid31/JUDO) | [📄 論文](https://arxiv.org/abs/2605.20284) | [📝 深度解讀](https://mp.weixin.qq.com/s/7WFnkb-Vp9euyzkGLqDS2g)

* **[DCS (DINO-CLIP-SAM)](https://doi.org/10.3390/app16041836)** `[2026-06]` 🔥
  * **核心優勢**：**集結三大視覺基礎模型之大成，無需任何瑕疵樣本即可達成像素級精準分割的零樣本檢測王牌！** 這套發表於 MDPI 的創新框架，將 Grounding DINO（候選定位）、CLIP（語義感知）與 SAM（精細分割）完美串聯且完全凍結骨幹權重。透過引入細粒度文本提示 (FinePrompt)、雙路徑跨模態交互 (ADCI) 修銳異常熱力圖，以及「框＋正負點」提示組合器 (BPPC)，徹底補平了大模型間的語義斷層。在 MVTec-AD 與 VisA 基準上分別創下 94.6% 與 97.2% AUROC 的零樣本極致表現。
  * **解決痛點 / 推薦場景**：**完美解決了傳統工業質檢「異常樣本極度稀缺」，以及單純使用 CLIP/SAM 進行零樣本預測時「邊界模糊、語義歧義嚴重」的致命痛點。** 由於具備強大的開放詞彙 (Open-vocabulary) 泛化能力，極度適合**高頻換線的柔性製造產線 (High-Mix Low-Volume)**、**缺乏歷史瑕疵數據的新品試產期 (NPI) AOI 檢測**，以及作為**雲端/離線高精度瑕疵複判大腦**（需注意其串聯三大模型帶來的算力開銷，不建議用於極低延遲的邊緣設備）。<br>`[零樣本AOI]` `[大模型串聯]` `[像素級分割]` `[免微調骨幹]`
  * **資源**：[🐙 GitHub (社群實作搜尋)](https://github.com/search?q=DCS+Zero-Shot+Anomaly+Detection+DINO+CLIP+SAM) | [📄 論文](https://doi.org/10.3390/app16041836) | [📝 深度解讀](https://mp.weixin.qq.com/s/OaLdkHD1s4iQnBh-qAL3yA)

* **[AVA-DINO (Anomaly-Aware Vision-Language Adapters)](https://arxiv.org/abs/2605.12069)** `[2026-05-13]` 🔥
  * **核心優勢**：**首創「雙分支動態路由」打破零樣本適配的折衷瓶頸，徹底解耦正常與異常特徵的變換路徑！** 結合凍結的 DINOv3 與 CLIP 文本語義引導，模型不再強迫兩種樣本共用單一 Adapter，而是透過文本動態計算權重，分別強化正常特徵的「一致性」與異常特徵的「偏離性」，在 MVTec-AD 基準上飆出 93.5% 的 Image-AUROC。
  * **解決痛點 / 推薦場景**：**完美解決了真實場景中「缺陷樣本極度稀缺」且「正常/異常資料分布不對稱」的致命痛點。** 無需任何目標類別的訓練資料，即可精準應對未知瑕疵。極度推薦用於打造**高擴展性工業 AOI 質檢系統**（有效應對重疊、透明等長尾複雜缺陷）以及**跨域醫學影像檢測**（如零樣本內視鏡息肉定位）的企業級首選方案。
  * **資源**：[🐙 GitHub](https://github.com/aqeeelmirza/AVA-DINO) | [📄 論文](https://arxiv.org/abs/2605.12069)
  <br>`[零樣本檢測]` `[雙分支路由]` `[免標註質檢]` `[跨域泛化]`

* **[LLM2CLIP](https://microsoft.github.io/LLM2CLIP/)** `[2026-01-29]` 🔥
  * **核心優勢**：微軟開源黑科技！結合大語言模型 (LLM) 強大的常識推理能力來增強 CLIP 模型的視覺表徵。
  * **解決痛點**：完美解決了傳統 CLIP 在遇到罕見工業瑕疵或長尾分佈數據時容易誤判的問題，非常適合用於高精度的零樣本瑕疵檢測。[📄 AlphaXiv 論文](https://www.alphaxiv.org/abs/2411.04997) | [📝 公眾號深度解讀](https://mp.weixin.qq.com/s/-U03e1KZmFCoXTGzdYbC0Q)

* **[AA-CLIP](https://deepwiki.com/Mwxinnn/AA-CLIP)** `[2025-04-12]`：透過 Anomaly-Aware 機制增強 CLIP 的零樣本異常檢測能力。

* **[AnomalyCLIP](https://deepwiki.com/zqhang/AnomalyCLIP)** `[2025-04-27]`：Object-agnostic Prompt Learning，實現跨物體的零樣本異常偵測。

* **[AdaptCLIP](https://github.com/aiiu-lab/AdaptCLIP)** `[2025-05-15]`：將 CLIP 模型適配為通用的視覺異常檢測器。

* **[Multi-Modal LLM for AD (VELM)](https://deepwiki.com/Sassanmtr/VELM)** `[2025-05-05]`：不僅偵測異常，還能進行分類與動作建議的工業多模態架構。

* **[OneNIP](https://github.com/gaobb/OneNIP)** `[2024-10]` 🔥
  * **核心優勢**：**終結產線「海量瑕疵數據」焦慮，單張正常圖片即插即用的全科質檢神醫！** 這款收錄於 ECCV 2024 的重磅開源神作，徹底打破傳統 AOI 必須「收集海量缺陷、專病專治」的成本高牆。透過首創的「單一正常圖像提示 (Normal Image Prompt)」與「雙向交叉注意力 (Bidirectional Cross-Attention)」機制，讓模型學會直接與「標準答案（正常件）」進行像素級對照，成功繞過自監督重建網路常見的「身份捷徑 (Identity Shortcut)」陷阱，在 MVTec 與 VisA 等權威工業基準上實現跨類別的 SOTA 表現。
  * **解決痛點 / 推薦場景**：**完美解決了高良率產線「瑕疵樣本極難收集」與「新品上線需重新訓練模型」的致命痛點。** 只要提供一張無瑕疵的黃金樣本 (Golden Sample)，模型就能精準抓出邊緣模糊或具偽裝性的複雜瑕疵，並透過監督式精化器 (Refiner) 輸出高精度的像素級定位。極度適合用於**高頻換線的柔性製造產線 (High-Mix Low-Volume)**、**極少數目缺陷的精密電子 AOI 檢測**，以及企業建構**跨產品線的統一視覺質檢基座**。<br>`[單樣本質檢]` `[AOI神器]` `[跨類別通用]`
  * **資源**：[🐙 GitHub](https://github.com/gaobb/OneNIP) | [📄 論文](https://csgaobb.github.io/Pub_files/ECCV2024_OneNIP_CR_Full_0725_Mobile.pdf)

### 2. 少樣本與無監督學習前沿突破 (Few-shot & Unsupervised)
解決現場只能取得「正常良品圖」或極少量瑕疵圖的痛點。

* **[REF+CFA (Anomaly-Related Residual Fields & Cross-domain Field Alignment)](https://openaccess.thecvf.com/content/CVPR2026/html/Gao_Anomaly-Related_Residual_Fields_for_Cross-domain_Anomaly_Detection_CVPR_2026_paper.html)** `[2026-06]` 🔥 `[CVPR 2026]` `[跨域異常檢測]` `[擴散非平穩殘差場]` `[無監督遷移]` `[95.22% AUROC]`
  * **核心優勢**：**打破「擴散殘差越大越異常」的傳統誤區，首創將異常演化規律抽象為時空場並無監督遷移的 CVPR 2026 跨域檢測神作！** 浙江大學、浙工大、重慶大學與 EbTech 團隊指出正常複雜結構亦有大殘差且易受噪聲與域偏移干擾。REF 框架圍繞擴散 score 構造幅值殘差 $R$、方向偏移 $M$ 與路徑漂移 $Q$，在 patch 級別統計能量 $E$ 與非平穩性 $NS$（方向變化強度 $DV$），精準捕捉擴散時間維上持續打破平穩性的異常特徵；並由 Field Transformer 輸出時空注意力。搭配 CFA（跨域場對齊模組）透過時間對齊 (TA)、二階統計對齊 (SFA) 與方向子空間對齊 (DSA)，在理論遷移風險界保證下將源域判別能力無監督遷移至目標域。在 MVTec、VisA 與 DAGM 等 9 組跨域任務中平均 AUROC 高達 **95.22%**（相對最強基線 DDAD 提升 13.01 個百分點），並在 VisA 及 DAGM 多個目標域直接刷出 **100% AUROC**。
  * **解決痛點 / 推薦場景**：**完美解決了無標籤與跨域工業質檢中「正常複雜紋理產生大殘差導致誤判、微小異常殘差被噪聲淹沒，以及產線更換/分布偏移時特徵失真必須重新採集標註重訓」的骨灰級落地痛點。** 將跨域檢測從脆弱的「特徵遷移」推進至本質的「異常演化規律遷移」。極度適合**高頻換線且目標域完全無標註/含污染樣本的柔性製造 AOI 產線**、**跨工廠/跨設備的表面瑕疵無監督遷移質檢**，以及需要極高判別置信度與零漏檢保證的工業視覺系統。
  * **資源**：[📄 官方論文 (CVF Open Access)](https://openaccess.thecvf.com/content/CVPR2026/html/Gao_Anomaly-Related_Residual_Fields_for_Cross-domain_Anomaly_Detection_CVPR_2026_paper.html) | [📑 PDF 全文](https://openaccess.thecvf.com/content/CVPR2026/papers/Gao_Anomaly-Related_Residual_Fields_CVPR_2026_paper.pdf) | [📦 補充材料 (ZIP)](https://openaccess.thecvf.com/content/CVPR2026/supplemental/Gao_Anomaly-Related_Residual_Fields_CVPR_2026_supplemental.zip) | [📝 原文技術解讀](https://mp.weixin.qq.com/s/V2vrR8U_dbbyscBnjHiX5Q)

* **[O2MAG (One-to-More)](https://github.com/echrao/O2MAG)** `[2026-03]` 🔥 `[CVPR 2026]` `[免訓練缺陷擴樣]` `[三路注意力嫁接TriAG]` `[異常引導優化AGO]` `[工業AOI冷啟動]`
  * **核心優勢**：**打破「等產線攢壞品」的被動困境，南京大學、中移紫金研究院與山東科大團隊提出首個基於注意力控制的高保真免訓練工業異常生成神作！** 論文（CVPR 2026 / arXiv:2603.18093）在完全凍結擴散模型主體的前提下，構建三大核心組件：**三分支自注意力嫁接（TriAG）** 分別從參考缺陷分支提取異常紋理、正常分支鎖定外觀底紋，並以目標遮罩 $M_T$ 執行「ROI 內走缺陷通道、ROI 外走正常通道」的精準注意力融合；**異常引導優化（AGO）** 透過 500 步反向校準文本 Embedding $e^*$，使通用詞彙精準對齊產線真實缺陷分佈；**雙注意力增強（DAE）** 強化 ROI 內的 Self/Cross-Attention，徹底消滅缺陷發虛與邊緣漏填。在 MVTec-AD 15 類產品驗證中，下游檢測器平均像素級 AP 達 **86.3%**、F1 達 **80.8%**（全面超越 AnomalyDiffusion 與 SeaS），缺陷分類準確率達 82.35%，免訓練評估中 AUC-I 達 99.6%、F1-I 達 99.2%。
  * **解決痛點 / 推薦場景**：完美解決了新品導入（NPI）、換線換型與 FAI 階段「正常圖堆滿硬碟但真實缺陷極度稀缺」，以及傳統 Copy-Paste 邊緣突兀、GAN/擴散微調需為每個料號重訓權重導致維護成本高昂的工業級痛點。 支援跨類別遷移生成（如以木材孔洞指導榛子表面合成孔洞），將缺陷生產轉化為「輸入一張參考圖 + 一張正常圖 + 一個 Mask」即可離線批量造數的輕資產活動。極度適合**多 SKU、小批量且頻繁換型的柔性製造 AOI 產線數據冷啟動**、**低頻罕見瑕疵樣本定向增補**，以及**作為工業視覺檢測與分割模型的預熱擴樣器**。
  * **資源**：[🐙 GitHub 官方開源](https://github.com/echrao/O2MAG) | [📄 官方論文 (CVF Open Access)](https://openaccess.thecvf.com/content/CVPR2026/html/Rao_One-to-More_High-Fidelity_Training-Free_Anomaly_Generation_with_Attention_Control_CVPR_2026_paper.html) | [📑 PDF 全文](https://openaccess.thecvf.com/content/CVPR2026/papers/Rao_One-to-More_High-Fidelity_Training-Free_Anomaly_Generation_with_Attention_Control_CVPR_2026_paper.pdf) | [📄 arXiv 論文 (2603.18093)](https://arxiv.org/abs/2603.18093)

* **[InvAD (Inversion-based Reconstruction-Free Anomaly Detection)](https://invad-project.com/)** `[2026-04]` 🔥 `[擴散模型]` `[免重建]` `[極速推論]` `[工業AOI]`
  * **核心優勢**：**徹底拋棄傳統擴散模型「加噪再去噪」的笨重重建老路，首創潛空間反演 (Latent Inversion) 評分，僅需 3 步即可狂飆 88.1 FPS 的極速判異！** 傳統擴散模型用於 AD 任務時，推論速度極慢且極度依賴噪聲強度調參 (易受產線良品波動干擾)。InvAD 革命性地改走 DDIM 潛空間反演，將模型化身為「正常分佈的尺」——不再辛苦重建影像，而是直接計算潛變量偏離正常先驗的密度。不僅實現免調參 (Tuning-free)，更支援多類別統一推論。
  * **解決痛點 / 推薦場景**：**完美解決了工業 AOI 中「擴散模型推論太慢無法跟上產線節拍」以及「反光、油污、正常加工紋路批次差導致誤檢飆高」的致命痛點。** 在最接近金屬結構件真實場景的 MPDD 資料集上，創下 96.5% 圖像級 AU-ROC 與 120 FPS 的恐怖效能。極度適合部署為**智慧工廠 24/7 產線的前級高速異常篩檢與告警**、**金屬加工件表面微小瑕疵 (劃傷/壓痕) 判異**，是真正能讓擴散模型在邊緣設備落地的工業視覺新星。
  * **資源**：[🌐 官方專案主頁](https://invad-project.com/) | [📄 官方論文 (arXiv:2504.05662)](https://arxiv.org/abs/2504.05662)

* **[AnomalyVFM (Transforming Vision Foundation Models into Zero-Shot Anomaly Detectors)](https://maticfuc.github.io/anomaly_vfm/)** `[2026-01]` 🔥 `[零樣本冷啟動]` `[純視覺VFM]` `[虛擬產線數據]` `[極速推論]`
  * **核心優勢**：**打破 CLIP 語言提示的局限，首創將純視覺大模型 (VFM) 轉化為零樣本工業檢測霸主的黑科技！** 徹底拋棄傳統視覺語言模型 (VLM) 依賴文字描述缺陷的弱點（文字往往難以精準描述微小劃傷或紋理斷裂）。AnomalyVFM 創新採用 FLUX 合成並透過 DINOv2 嚴格過濾的「虛擬產線」缺陷數據，搭配深層注入 Transformer 的 LoRA 低秩適配器。在 9 大工業數據集上創下 94.1% 圖像級 AUROC 的驚人成績，且 A100 單卡推論僅需 20.5ms，速度與精度全面輾壓 Bayes-PFL 等對手。
  * **解決痛點 / 推薦場景**：**完美解決工業 AOI 產線頻繁換料號、換工藝時「完全沒有瑕疵樣本可訓練」的冷啟動致命痛點。** 它直接從強大的純視覺骨幹 (如 RADIO, DINOv3) 中萃取對「不尋常紋理與邊緣形變」的敏銳度。極度適合部署為**智慧工廠新產線的首檢預篩與異常告警系統**、**多品類/小批量 (High-Mix Low-Volume) 的柔性製造視覺大腦**，以及要求極高節拍與低延遲的**邊緣運算質檢站**。
  * **資源**：[🐙 GitHub 官方源碼](https://github.com/maticfuc/anomaly_vfm) | [📄 官方論文 (arXiv:2601.20524)](https://arxiv.org/abs/2601.20524) | [🌐 專案主頁](https://maticfuc.github.io/anomaly_vfm/)

* **[[ICCV 2025] TF-IDG (Training-Free Industrial Defect Generation with Diffusion Models)](https://openaccess.thecvf.com/content/ICCV2025/papers/Xu_Training-Free_Industrial_Defect_Generation_with_Diffusion_Models_ICCV_2025_paper.pdf)** `[2025-10]` 🔥 `[免訓練黑科技]` `[One-Shot資料增廣]` `[產線冷啟動]` `[台灣原生強權]`
  * **核心優勢**：**徹底終結傳統瑕疵生成依賴大量樣本與微調的宿命，首創「免訓練、單張參考圖」即可量產高保真瑕疵數據的工業級救星！** 由國立臺灣大學資工系與華碩團隊聯手發表的 ICCV 2025 重量級神作。該技術完全不需要對擴散模型進行任何權重微調，純粹在推理階段透過創新的 Sinkhorn 特徵對齊策略（最優傳輸理論）與自適應缺陷遮罩引導機制（AAM），精準復現精密工件如 PCB、晶體管等細長或微米的複雜缺陷細節。同時，內建的雙路紋理保持模組（TP）消除了邊緣「貼圖感」，讓生成的瑕疵與背景自然光影完美融合。
  * **解決痛點 / 推薦場景**：**完美解決了智慧製造與自動光學檢測（AOI）產線在料號切換、冷啟動初期「完全沒有缺陷樣本可供訓練模型」的產線頭號痛點。** 過去的方法至少需要幾十張圖來微調 GAN 或 LoRA，而 TF-IDG 在 1-shot（僅一張良品底圖＋一張瑕疵參考圖）設定下，下游分類模型的準確率就直接暴漲 20+ 個百分點，越少樣本優勢越恐怖。生成的影像自帶高精度 Mask，可隨插即用地接入 YOLO、U-Net 或 GLASS 等主流檢測模型，是打造**柔性製造智慧工廠**、**小批量多 SKU 工檢平台**，以及需要**算力門檻極低、消費級顯卡就能跑的純本地私有化資料清洗與增廣管線**的工業級大腦首選。
  * **資源**：[🐙 GitHub 官方開源](https://github.com/rubymiaomiao/TF-IDG) | [📄 官方論文 (PDF)](https://openaccess.thecvf.com/content/ICCV2025/papers/Xu_Training-Free_Industrial_Defect_Generation_with_Diffusion_Models_ICCV_2025_paper.pdf)

* **[FastRef (Fast Prototype Refinement for Few-shot Industrial Anomaly Detection)](https://github.com/liyufei25/FastRef)** `[2026-03-29]` 🔥
  * **核心優勢**：**首創「特徵遷移 + 異常抑制」雙向迭代嵌套優化框架，推理階段 2 輪迭代即時收斂的少樣本隨插即用神作！** 這項發表於 CVPR 2026 的前沿成果，徹底打破了傳統 PatchCore、WinCLIP 等方法在冷啟動階段高度依賴「靜態原型」而導致未知缺陷重構偏差變小、進而頻繁漏檢的局限性。FastRef 創新地在推理階段動態引入查詢影像（Query Image）的統計特徵，一邊透過具備閉式解（closed-form）的變換矩陣 W 進行高效特徵遷移，一邊利用最優傳輸（Optimal Transport）演算法中的 Sinkhorn 迭代，精準激活異常區域權重並進行「避障式更新」，完美剔除不符合正常分佈的污染特徵。
  * **解決痛點 / 推薦場景**：**完美解決了工業自動化質檢產線在「冷啟動階段、樣本極度稀缺」時，傳統靜態原型易被瑕疵干擾、背景誤報率高且邊緣勾勒模糊的痛點。** 該演算法最具破壞性的賣點在於其**工業級的高相容性與即插即用（Plug-and-Play）特質**，能直接無痛嵌入 PatchCore、WinCLIP、AnomalyDINO 等主流管線。實測在 MVTec、MPDD、ViSA 等四大權威資料集上的 1/2/4-shot 評測中全面洗榜，在複雜的 ViSA 場景下更創下 Image-AUROC +7.3% 的驚人跨越。極度適合用於**多樣少量生產線的柔性缺陷初篩**、**新品上線的少樣本極速部署**以及對推論即時性有嚴苛要求的**邊緣運算即時 AOI 質檢管線**。
  * **資源**：[🐙 GitHub](https://github.com/liyufei25/FastRef) | [📄 論文](https://arxiv.org/abs/2603.01305) *(註：實際 arXiv 連結請以官方發布為準)* | [📝 深度解讀](https://mp.weixin.qq.com/s/kiZLqZupxWTB8nB-2bzU6w)

* **[FoundAD (少樣本異常檢測基礎編碼器)](https://arxiv.org/abs/2510.01934)** `[2025-10]` 🔥
  * **核心優勢**：**打破工業質檢對提示詞與重型解碼器的依賴，僅靠輕量投影器徹底釋放視覺大模型「天生」的異常感知力！** 慕尼黑工業大學與 MVTec 聯合發布的 ICLR 2026 神作。它證明了凍結的 DINOv2/v3 特徵空間本身就隱含「自然圖像流形」，只需外掛一個僅 11.8M 參數的輕量非線性投影器，即可將偏離流形的特徵拉回並計算殘差分數。完全不需文字提示 (Prompt) 或龐大記憶庫，在 MVTec-AD 1-shot 設定下飆出 96.1% I-AUROC，且單卡推理高達 7.8 FPS，顯存佔用不到 1.4GB。
  * **解決痛點 / 推薦場景**：**完美解決了真實工業場景中「缺陷樣本極難取得」、「CLIP 提示詞工程過於脆弱」以及「傳統重建解碼器過於龐大難以落地」的三大致命痛點。** 由於其極致的輕量化與純視覺特徵空間運算特性，極度推薦用於**資料極度稀缺的產線新品瑕疵檢測**、**高頻流水線的即時 AOI 邊緣運算 (Edge AI)**，以及不允許複雜微調的**跨場景柔性製造檢測系統**，是目前工業級落地 SOTA 的最高 CP 值選擇。
  * **資源**：[🐙 GitHub 官方開源](https://github.com/ymxlzgy/FoundAD) | [📄 arXiv 論文](https://arxiv.org/abs/2510.01934) | [🌐 OpenReview (ICLR 2026)](https://openreview.net/forum?id=YRrlJ8oVEH)
  <br>`[1-shot極限檢測]` `[免文字提示]` `[極低顯存]` `[工業AOI]`

* **[MeDS](https://github.com/SirojbekSafarov/MeDS)** `[2026-05]` 🔥
  * **核心優勢**：**打破工業質檢「訓練集必須絕對乾淨」的不可能假設，首創無懼 40% 髒數據污染的自清洗抗噪異常檢測框架！** 這篇 ICML 2026 的強悍之作直擊產線最痛的「標籤噪聲」現實。透過「自舉稀疏記憶庫 (Bootstrapped Memory) 粗篩」、「記憶分數蒸餾 (Score Distillation) 細化定位」與「漸進式樣本選擇 (Progressive Selection) 閉環微調」三步法，讓模型自己學會過濾異常。在 MVTecAD 基準測試中，即便訓練集混入高達 40% 的瑕疵樣本，它依然能將 I-AUROC 從崩潰邊緣的 87.38% 強勢拉回 99.16%，展現驚人的魯棒性。
  * **解決痛點 / 推薦場景**：**完美解決了真實工廠中因「輕微缺陷漏標、加工紋理波動、多人標註口徑不一」導致模型決策邊界變寬容、上線後漏檢率飆升的致命痛點。** 它並非要取代現有的 UAD 模型 (如 Dinomaly)，而是作為一層可插拔的「抗污染保險層」掛載於現有架構上。極度適合**數據維護與清洗成本極高的傳統製造業**、**特徵變異大的機加工/鑄造/焊接產線**，以及作為**協助 QC 工程師優先篩檢可疑髒數據的自清洗前置模組**。<br>`[工業抗噪神作]` `[無懼髒數據]` `[自清洗閉環]` `[產線落地首選]`
  * **資源**：[🐙 GitHub](https://github.com/SirojbekSafarov/MeDS) | [📄 論文](https://arxiv.org/abs/2605.26676)

* **[Boxes2Pixels (框標註轉像素級分割神作)](https://arxiv.org/abs/2604.11162)** `[2026-04]` 🔥
  * **核心優勢**：**CVPR 2026 工業視覺革命！首創「單向自糾正」機制，僅靠廉價的「框標註 (Bounding Box)」即可榨出 SOTA 級的像素級缺陷分割！** 巧妙利用 SAM 生成偽標籤，並透過「全局 DINOv2 語意 + 局部 CNN 細節」的雙分支層次化學生架構，完美過濾大模型生成的系統性雜訊與漏檢。可訓練參數暴降 80% (僅 5.6M)，推理速度飆破 161 FPS。
  * **解決痛點 / 推薦場景**：**完美解決了工業 AOI 領域「像素級標註成本極高（耗時且需專家知識）」且「細長裂紋、低對比凹陷難以精準定位」的致命痛點。** 企業無需重新耗時塗抹缺陷邊緣，直接沿用舊有的 YOLO 框標註資料庫即可無痛升級為高精度分割模型。極度推薦用於**風機葉片微小裂紋檢測**、**高頻流水線表面污損剔除**，以及算力受限的**即時邊緣運算質檢設備 (Edge AI)**，是產線自動化升級的超高性價比方案。
  * **資源**：[🐙 GitHub](https://github.com/CLendering/Boxes2Pixels) | [📄 論文](https://arxiv.org/abs/2604.11162)
  <br>`[弱監督分割]` `[免像素標註]` `[極速161FPS]` `[工業AOI]`

* **[DINO-AD](https://arxiv.org/abs/2602.03870)** `[2026-02]` 🔥
  * **核心優勢**：**打破模型微調成本高牆的免訓練 (Training-Free) 異常檢測黑科技！** 徹底拋棄針對特定資料集重新訓練的繁瑣流程，直接利用凍結的 DINO-V3 自監督視覺特徵，結合首創的「嵌入相似性匹配 (ESM)」與「前景感知 K-means 聚類」。完全零訓練開銷，卻在醫療影像 (Brain/Liver) 的像素級異常檢測上雙雙突破 98% AUROC，強勢輾壓 PatchCore 與 PaDiM 等經典無監督算法。
  * **解決痛點 / 推薦場景**：**完美解決了傳統 AOI 與醫療分析中「異常樣本極度稀缺」以及「每次更換檢測物體都需耗時重新煉丹 (重訓模型)」的致命痛點。** 其多中心聚類設計能完美適應正常組織的自然形態變化，避免過度敏感導致的誤判。極度適合用於**高精度的醫療影像病灶快速篩查**、需要頻繁切換產線的**工業 AOI 柔性製造**，以及算力不允許進行模型訓練的**邊緣運算設備 (Edge AI)**。
  * **資源**：[📄 官方論文 (ISBI 2026)](https://arxiv.org/abs/2602.03870) | *註：官方 2D 實現源碼待釋出，可先參考相關的 3D 異常檢測庫 [DINO3D-AD*](https://github.com/alivecat05/DINO3D-AD)
  `[免訓練 SOTA]` `[無監督學習]` `[醫療影像特化]`

* **[SubspaceAD (YOLO + SubspaceAD 雙引擎架構)](https://github.com/CLendering/SubspaceAD)** `[CVPR 2026]` 🔥 `[1-shot 極限檢測]` `[免訓練]` `[零漏檢架構]`
  * **核心優勢**：**打破 AOI 部署門檻，僅需 1 張良品圖即可實現未知缺陷的免訓練檢測，結合 YOLO 將漏檢率暴降 96%！** 由埃因霍溫理工大學於 CVPR 2026 提出的極簡美學神作。徹底拋棄複雜的記憶庫與提示學習，利用凍結的 DINOv2 提取特徵並擬合 PCA 低維子空間，藉由計算重建殘差精準定位異常。1-shot 設定下，MVTec-AD 圖像級 AUROC 高達 98.0%。
  * **解決痛點 / 推薦場景**：**完美解決傳統 AOI「樣本稀缺、未知缺陷無法識別、換線成本極高」的三座大山。** 透過「有監督 YOLO (抓已知) + 無監督 SubspaceAD (抓未知)」的互補雙引擎，每個品類模型不到 1MB。新品上線只需拍一張正常照片即刻完成部署，導入週期縮短 80%。是**多樣少量生產線質檢**、**資源受限邊緣運算設備**與**快速換線 AOI 系統**的工業級完美解決方案。
  * **資源**：[🐙 GitHub](https://github.com/CLendering/SubspaceAD) | [📄 論文](https://arxiv.org/abs/2602.23013)

* **[SynSur](https://arxiv.org/abs/2604.26633)** `[CVPR 2026]` 🔥 `[合成資料生成]` `[端到端 AOI 管線]` `[LoRA微調]`
  * **核心優勢**：**打破工業瑕疵資料稀缺魔咒，首創「生成即標註」的端到端 AOI 管線！** SynSur 提出一套創新的工作流：利用 VLM 生成瑕疵描述，再透過 LoRA 微調的擴散模型搭配 Mask 引導進行局部瑕疵修復生成，最後透過 DreamSim 與 CLIPScore 自動過濾低質樣本並自動標註。這套一體化流程讓生成樣本的品質直接受檢測模型效能驗證，達成協同優化。
  * **解決痛點 / 推薦場景**：**完美解決了工業產線中「嚴重瑕疵（如刮痕、裂紋）發生率極低，導致模型無法收斂」的致命痛點。** 實測在真實瑕疵樣本極少（如 10 張）的極限場景下，混入 SynSur 生成的合成資料可讓 YOLO 模型的 mAP 提升 3~5 個百分點。非常適合用於**新產品早期質檢**、**罕見瑕疵模型補強**，以及缺乏人力進行標註的**自動化 AOI 系統開發**。
  * **資源**：[📄 論文](https://arxiv.org/abs/2604.26633) | *[官方程式碼尚未開源，但可基於 Hugging Face 的 `StableDiffusionInpaintPipeline` 快速復現]*

* **[One-to-Normal](https://www.alphaxiv.org/abs/2502.01201)** `[2025-06-13]`
  * **核心優勢**：提出 Anomaly Personalization (異常個人化) 概念，在少樣本異常識別上取得重大突破。[📝 中文解讀](https://zhuanlan.zhihu.com/p/1916799842879018831)

* **[DualAnoDiff (CVPR 2025)](https://www.alphaxiv.org/abs/2408.13509v3)** `[2025-06-06]`
  * **核心優勢**：復旦與騰訊優圖實驗室合作入選 CVPR 2025。利用雙向相互關聯的擴散模型，進行少樣本異常圖像生成，以補足工業訓練數據的短板。

* **[CostFilter-AD](https://github.com/ZHE-SAPI/CostFilter-AD)** `[2025-07-16]`：透過 Matching Cost Filtering 技術，刷新無監督異常檢測的效能上限。[📝 中文解讀](https://zhuanlan.zhihu.com/p/1928870223529882075)

* **[Dinomaly](https://github.com/guojiajeremy/Dinomaly)** `[2025-03-25]`：The Less Is More Philosophy，極簡架構的多類別無監督異常檢測方案。

* **[PaDim](https://deepwiki.com/xiahaifeng1995/PaDiM-Anomaly-Detection-Localization-master)** `[2025-04-26]`：工業界極為經典且泛用性高的無監督異常檢測與定位演算法。

### 3. 架構融合與跨模態對齊 (Cross-Architecture Alignment)

* **[Uni-RCM (跨模態多類別統一異常檢測框架)](https://arxiv.org/abs/2605.29455)** `[2026-05]` 🔥
  * **核心優勢**：**打破「一類產品養一套模型」的產線維護惡夢，首創跨模態統一建模的工業質檢神作！** 徹底拋棄傳統容易導致特徵混疊的龐大 Memory Bank，創新引入「參考引導塊 (Reference Guide Block)」為多類別特徵提供一個穩定的跨模態錨點，動態過濾類別雜訊。此外，透過「離線殘差量化器 (ORQ)」以緊湊的小碼本 (Cascaded Codebooks) 約束正常特徵流形。在 MVTec 3D-AD 的多類別統一檢測基準中，其 I-AUROC 狂飆至 95.4%，強勢輾壓現有 SOTA 方法。
  * **解決痛點 / 推薦場景**：**完美解決了真實產線中「多種物料與治具混線生產」導致模型數量無限膨脹、版本回歸與更新成本極高的致命痛點。** 透過 2D RGB (紋理表面) 與 3D 點雲 (幾何結構) 特徵的乘法互補融合，能同時精準抓出微小刮傷與立體結構變形。極度適合**多樣少量柔性製造 (Flexible Manufacturing)** 產線，以及企圖以**單一 AI 底座支援全廠多品項**的次世代企業級 AOI 視覺質檢系統。
  * **資源**：[📄 arXiv 論文 (2605.29455)](https://arxiv.org/abs/2605.29455) | [📝 微信公眾號深度解讀](https://mp.weixin.qq.com/s/G2AtBBpeh2qkTffw-ik5Tg)
  `[統一建模]` `[跨模態對齊]` `[AOI工業視覺]` `[多類別部署]`

* **[MOCHA](https://www.alphaxiv.org/zh/overview/2509.14001v1)** `[2025-09-20]`：Multi-modal Objects-aware 架構。將此技術注入 YOLO 後，檢測效能獲得大幅度成長。[📝 中文解讀](https://zhuanlan.zhihu.com/p/1952054591035281418)
* **[FS-SAM2](https://zread.ai/fornib/FS-SAM2)** `[2025-09-24]`：將 Meta 的 SAM 2 (Segment Anything 2) 模型適配於少樣本語義分割任務，在效能與效率上達到雙優。

---

## ObjectDetection
**🎯 Object Detection (目標偵測)**

> **YOLOv11 架構在邊緣設備上的推論效能達到全新里程碑。** 在 NVIDIA Jetson Orin 平台上實測，其 mAP 達 54.3% 時仍可維持 120 FPS 的即時處理速度。這為自駕車與高頻工業自動化提供了延遲小於 10ms 的完美解決方案。目標偵測不僅是畫出邊界框 (Bounding Box)，目前的趨勢是結合語言模型與強化學習，實現「開放詞彙 (Open-Vocabulary)」與「極端場景特化」。

* **[YOLO27](https://docs.ultralytics.com/models/yolo27)** `[2026-09]` 🔥 `[60mAP破關]` `[雙設計架構]` `[NMS-free]` `[4尺寸7任務]` `[權重未發布]`
  * **核心優勢**：**YOLO 家族首次「一個家族、兩套設計」，YOLO27l 以 60.4 mAP（800 輸入 61.2）成為 Ultralytics 首個跨過 60 關口的模型！** N／S 路線走精簡 CNN＋雙尺度檢測頭：丟掉 medium 預測圖，只保留 fine（小目標）與 coarse（大目標）兩支，融合特徵加固定縮放保持平衡，檢測頭計算量大砍；早期高解析特徵級加寬，小目標定位與回歸直接受益。M／L 路線走 query-based＋端到端 NMS-free：transformer decoder 直接輸出最終檢測結果，部署少一環後處理（27m 沿用 YOLO26 式卷積骨幹，27l 頸部 FPN／PAN 不變、骨幹換成只在最深層引入自注意力的 UltraViT）。訓練工程亮點 Foreground Alignment Supervision：訓練期加一條輕量輔助分支做前景／背景判別，把 one-to-many 監督與 one-to-one 推理頭的精度差距從 YOLO26n／s 的 0.9／0.8 mAP 壓到 0.4 mAP，推理前移除、零開銷。28 個模型＝4 尺寸（n／s／m／l）×7 任務（檢測、實例分割、語義分割、深度估計、分類、姿態、OBB），同一 `YOLO()` 接口自動選管線。
  * **解決痛點 / 推薦場景**：**Ultralytics 首次用架構分工終結「一套範式打天下」的妥協。** N／S 專攻邊側即時性：n 檔 42.3 mAP、GPU 僅 0.62ms、參數 3.0M，CPU（ONNX FP32）16.1ms 讓無獨顯場景也能打；M／L 專攻精度旗艦：l 檔 60.4 mAP（GPU 2.32ms）、800 輸入 61.2 mAP（2.9ms），m 檔 55.8 mAP 是 GPU 部署的甜點區。五檔收斂為四檔，選型成本直接下降。極度適合**邊緣端即時檢測**（n／s：無人機、Jetson、樹莓派）、**高精度工業視覺**（l 檔）、**多任務統一底座**（7 任務同一接口，發布後把 `yolo26n.pt` 換成 `yolo27n.pt` 即無縫升級）。（⚠️ 權重、組態、實作程式碼皆未發布，官方口徑「年內發布、無確定日期」；基準為預覽數據，發布前可能變動；當下生產請用 YOLO26）
  * **資源**：[📖 官方預覽文件](https://docs.ultralytics.com/models/yolo27) | [📝 YOLO27 waitlist](https://www.ultralytics.com/yolo/yolo27)
  * **查證狀態**：COCO val mAP 50-95；GPU＝RTX PRO 6000＋TensorRT 11 FP16；CPU＝AMD EPYC 9655＋ONNX Runtime FP32；速度量測選 NMS-free 頭（`nms=False`）。n：42.3／16.1ms／0.62ms／3.0M／7.2B；s：49.6／33.2ms／0.79ms／11.8M／28.2B；m：55.8／67.2ms／1.39ms／22.8M／65.0B；l：60.4／149.6ms／2.32ms／72.3M／165.3B；l@800：61.2／—／2.9ms。
  * **查證狀態**：原文稱 YOLO Vision 2026 於當地時間 9/13 舉行，同場發布 YOLO27 Enterprise（工業領域預訓練）與 YOLOE-27（開放詞彙）；原文沙箱實測：ultralytics 8.4.106 已預留 YOLO27 接口但 `yolo27n.pt` 權重不存在，改以同接口 YOLO26n 跑通整條推理鏈路（CPU 95.5ms、檢出 4 人＋1 公交車），發布當天換模型名即可切換。


* **[Stream3D](https://github.com/kaichen-z/STREAM3D)** `[2026-05]` 🔥 `[流式3D重建與生成]` `[自適應證據記憶]` `[免訓練機制]` `[CVPR 2026]` `[恒定顯存]`
  * **核心優勢**：**打破「重建忠實觀測 vs. 生成先驗補全」的二選一瓶頸，哈佛、MIT 與港科大團隊開源首個將單目連續影片流轉化為高一致性 3D 資產的免訓練流式框架！** 論文發表於 CVPR 2026 Workshops（arXiv:2605.21472），首創「探測（Probe）➔ 保留（Retain）➔ 選擇（Select）」的自適應證據記憶機制（Adaptive Evidential Memory）：透過單步去噪預熱讀取交叉注意力圖計算證據分數（Evidence Score），為每個 3D 查詢 Token 維護固定大小的 Top-D 證據記憶庫（記憶容量固定為 $Q \times D$，與影片總長度 $T$ 無關，徹底消除顯存線性膨脹）；生成階段由 Token 投票選出覆蓋率最高的 Top-K（預設 K=8）關鍵歷史視角進行置信度加權融合，底層生成器（支援 SAM3D、TRELLIS.2）全程保持凍結。在 GSO 基準測試中，Chamfer Distance 降至 0.048（相對單視角 SAM3D 大降 48.9%），IoU 飆升 11.1 個百分點至 0.775，外觀與幾何指標全面超越流式重建模型 StreamVGGT（CD 0.048 vs 0.064）與潛狀態傳遞基線 KV-Cache（CD 下降 42.9%、PFID 下降 39.6%）。
  * **解決痛點 / 推薦場景**：完美解決了傳統視圖條件 3D 生成器處理開放式長影片流時「逐幀獨立生成導致時間不一致與幾何閃爍腦補」、「保留全歷史幀引發顯存與算力爆炸」，以及「潛變量狀態（KV-Cache/FlowEdit）跨視角難以對齊且長序列誤差累積」的三大骨灰級痛點。 內建 Fast Inference 模式，單 Chunk 耗時在 H100 上可由 85 秒壓至 55 秒。極度適合**單目相機動態視訊即時 3D 重建與資產生成**、**具身智能（Embodied AI）機器人連續環境感知與未見表面幾何補全**，以及**空間計算/自駕車長序列開放視角一致性建模**。
  * **資源**：[🐙 GitHub 官方倉庫](https://github.com/kaichen-z/STREAM3D) | [📄 arXiv 論文 (2605.21472)](https://arxiv.org/abs/2605.21472) | [🌐 官方專案首頁](https://stream-3d.github.io/stream3d.github.io/)

* **[DAMO-YOLO](https://github.com/tinyvision/DAMO-YOLO)** `[2025-06]` 🔥 `[工業落地SOTA]` `[TinyNAS搜尋]` `[Efficient RepGFPN]` `[AlignedOTA標籤分配]` `[全尺度蒸餾]`
  * **核心優勢**：**打破「實驗室刷榜與工業落地難以兼顧」的困境，阿里巴巴達摩院推出面向工業實時檢測的開源高精度框架！** 引入基於最大熵原則引導的 **TinyNAS (MAE-NAS)** 技術，支援根據硬體算力低成本定制檢測模型骨幹（搜尋出帶有 SPP 與 Focus 的類 ResNet/CSP 架構）；在頸部設計遵循「大頸部、小頭部 (Large Neck, Small Head)」原則，提出 **Efficient RepGFPN** 結合加速 queen-fusion 與重參數化 ELAN/CSPNet；同時搭配輕量任務投影頭部、**AlignedOTA 標籤分配**優化以及**全尺度蒸餾方案**，在極致壓榨推理速度的前提下取得超越同級 YOLO 系列的精度表現。
  * **解決痛點 / 推薦場景**：**完美解決了傳統 YOLO 演算法在實際工業產線部署時「模型難以針對特定算力客製化、頸部特徵融合效率低、標籤分配未對齊導致訓練震盪」，以及「追求高精度就嚴重犧牲推理幀率」的落地痛點。** 魔搭社區（ModelScope）開源模型累積下載量破 27 萬次且經生產環境深度驗證。極度適合**工業智慧製造 AOI 表面瑕疵與零件即時檢測**、**邊緣運算嵌入式設備高性價比目標追蹤**，以及追求**算力利用率最大化與極致推論吞吐**的企業級視覺管線。
  * **資源**：[🐙 GitHub 官方倉庫](https://github.com/tinyvision/DAMO-YOLO) | [🤖 ModelScope 模型首頁](https://modelscope.cn/models/iic/cv_tinynas_object-detection_damoyolo)

* [MV3DT](https://github.com/NVIDIA/DeepStream) [2026-07] 🔥 [多視角3D追蹤] [去中心化架構] [自動標定] [DeepStream]
  * **核心優勢**：**首創基於去中心化架構與 MQTT 點對點通信的跨攝像頭 3D 目標追蹤框架 (MV3DT)，搭配 AutoMagicCalib (AMC) 自動標定工具，在 WILDTRACK 基準上達到 96.5% IDF1 與 100 個攝像頭規模下 30 FPS 的即時空間計算能力。**
  * **解決痛點**：傳統跨攝像頭跟蹤高度依賴脆弱的中心化融合範式、存在單點故障風險，且現場相機標定流程繁瑣耗時；改善方式是透過去中心化點對點協商、基於視野重疊 (FOV) 的動態鄰居選擇與捆集調整自動化標定，實現空間統一計算與近線性的架構擴展性。

* [RT-DETRv4](https://github.com/RT-DETRs/RT-DETRv4) [2025-10-25] 🔥 [即時目標檢測] [DETR] [知識蒸餾] [視覺基礎模型]
  * **核心優勢**：**首創訓練期引入 DINOv3 視覺基礎模型進行深層語義注入 (DSI) 與梯度引導動態調製 (GAM) 的實時檢測框架，在保持推理部署零額外開銷的同時，於 COCO 基準上較同成本基線穩定提升 0.5–0.8 AP。**
  * **解決痛點**：舊方法面臨即時檢測器高層語義瓶頸（F5 Bottleneck）與強行將大型 Vision Foundation Model (VFM) 引入推理鏈路導致推理成本暴增的兩難困境；改善方式是採用「DINOv3 只當訓練期老師、不上部署期場」的訓練期知識蒸餾策略，讓學生檢測器吸收 VFM 級別的豐富語義，部署時維持原始輕量結構與極致幀率。

* **[SAM 3D (3Dfy Anything in Images)](https://github.com/facebookresearch/sam-3d-objects)** `[2026-05]` 🔥 `[單圖3D重建]` `[SAM家族升維]` `[DPO對齊]` `[亞秒級極速生成]`
* **核心優勢**：**打破 2D 到 3D 的數據壁壘，單張照片秒建高品質、可互動的三維場景！** Meta 於 CVPR 2026 榮獲提名的劃時代神作，將「分割萬物 (SAM)」的感知能力正式升維至 3D 空間。完美借鑑大語言模型 (LLM) 的「預訓練 → 真實數據微調 → DPO 偏好對齊」三階段煉丹法，結合 DINOv2 語意與稀疏潛流匹配 (Sparse Latent Flow)。模型不僅能像人類一樣「腦補」物體被遮擋的背面幾何形狀，還能精準還原高保真材質紋理。更透過模型蒸餾將推理極限壓縮至 4 步，達成驚人的亞秒級極速重建。
* **解決痛點 / 推薦場景**：**完美解決了傳統 3D 生成「極度依賴多視角拍攝」，且「遇到真實雜亂場景 (In-the-wild) 容易穿模、幾何崩壞」的致命痛點。** 模型原生支援輸出通用三角網格 (Triangle Mesh) 與 3D 高斯潑濺 (3DGS)，能無縫導入 Blender、Maya 與現代主流遊戲引擎。極度適合**遊戲與 XR 開發團隊進行 3D 資產極速量產**、賦予**具身智能機器人 (Embodied AI)** 空間幾何的直覺感知，以及作為**自駕車複雜場景理解**的工業級 3D 基礎模型。
* **資源**：[🐙 GitHub 官方開源 (Objects)](https://github.com/facebookresearch/sam-3d-objects) | [📄 官方論文 (arXiv:2511.16624)](https://arxiv.org/abs/2511.16624) | [🌐 官方專案與線上 Demo](https://ai.meta.com/sam3d/)

* **[MonoSAOD (Monocular 3D Object Detection)](https://github.com/VisualAIKHU/MonoSAOD)** `[2026-04]` 🔥 `[單目3D偵測]` `[稀疏標註]` `[偽標籤治理]` `[工業級過濾]`
  * **核心優勢**：**打破低標註場景的「雜訊污染」魔咒，首創物理感知增強與嚴苛偽標籤篩選的單目 3D 偵測神作！** 徹底推翻了過往半監督學習「高置信度即為好標籤」的盲點。透過獨創的 RAPA 模組，確保生成的 3D 幾何、尺度與空間關係完全符合現實物理約束；並利用 PBF (偽標籤緩衝過濾器) 作為「數位復檢工位」，嚴格把關深度不確定性與原型一致性，在僅有 30% 標註數據的極限下，效能強勢輾壓傳統 Co-student 等算法。
  * **解決痛點 / 推薦場景**：**完美解決了真實工業 AOI 與自駕感知中「標註成本極高」，且「錯誤偽標籤進入訓練閉環導致模型越練越崩潰」的致命痛點。** 它的核心落地價值在於「資料治理的工程化」——不盲目擴充髒數據，而是確保餵給模型的每一筆資料都乾淨且物理自洽。極度適合**樣本極度稀缺的工業裝配/幾何公差檢測**、**單目相機 3D 測距與姿態估計**，以及**低成本自駕車邊緣感知系統**。
  * **資源**：[🐙 GitHub 官方專案](https://github.com/VisualAIKHU/MonoSAOD) | [📄 官方論文 (arXiv:2604.01646)](https://arxiv.org/abs/2604.01646)

* **[WeVisOne-VL (Tencent 微信視覺)](https://github.com/Tencent/WeVisOne-VL)** `[2026-10]` 🔥 `[視覺大一統]` `[物體級像素級通吃]` `[Qwen3-VL底座]` `[座標Token]` `[免SAM]` `[Apache 2.0]`
  * **核心優勢**：**一個模型從框打到 alpha matte：檢測、指代定位、指向、計數、OCR、分割、去背全用同一套「結構化 next-token 預測」搞定。** 騰訊微信視覺團隊開源，基於 Qwen3-VL，2B/4B 雙規模，權重、推論與評測管線全開。關鍵設計有二：座標不用數字文本硬湊，改用 `<0>` 到 `<1000>` 專用 token，一個座標一個 token；每個框後面接 `<OBJ>` token，把它的隱藏狀態連同預測框與多層 ViT 特徵餵給僅 9.6M 參數的像素解碼器，直接出遮罩與 alpha matte，不必外掛 SAM。目標不存在時回 `None` 不硬猜：WeRef-Bench 拒絕率 96.4%（LocateAnything 73.0%），RefCOCOg 拒絕率 67.4%，而 LocateAnything 與 Rex-Omni 在該項都不到 1%。
  * **解決痛點 / 推薦場景**：**過去一個視覺應用要縫四五個模型：開放檢測 YOLO-World、分割 SAM、OCR PaddleOCR、計數再一個，介面、部署、維護成本全是乘法。** WeVisOne-VL 官方報告在 30 多個基準對最強基線幾乎全勝（4B：LVIS 55.3 vs 50.7、Dense200 71.3 vs 58.7、RefCOCOg 81.8 vs 77.6、PixMo-Count 89.6 vs 82.8、TotalText 52.0 vs 43.3、ReasonSeg 71.2 vs 65.0、去背 MAD 7.3 vs 15.4），難計數場景差距更大（MixCount 40.4 vs 15.2）。訓練走三階段課程 SFT 加混合任務 RL，背後是知識圖譜驅動的 Data Engine：專家模型標註、VLM 驗證，累計標註逾 1 億張圖，連把遮罩轉 alpha matte 的 Mask2Alpha 標註器都一併開源。極度適合**多任務視覺平台**、**電商去背與商品圖處理**、**文件與場景 OCR 定位**、**具身感知統一前端**。⚠️ 全部數字出自官方技術報告（貪婪解碼、單圖上限 1,960 個視覺 token），尚無第三方復現；OCR 指標是「定位加辨識」的 F1，與純辨識準確率不可直接比；微調程式碼尚未釋出，目前只能推論與評測。
  * **資源**：[🐙 GitHub](https://github.com/Tencent/WeVisOne-VL) | [📄 論文 (arXiv:2610.31329)](https://arxiv.org/abs/2610.31329) | [🤗 2B 權重](https://huggingface.co/tencent/WeVisOne-VL-2B) | [🤗 4B 權重](https://huggingface.co/tencent/WeVisOne-VL-4B) | [🌐 專案頁](https://tencent.github.io/WeVisOne-VL)

* **[LocateAnything-3B (全能視覺定位與多模態檢測)](https://github.com/NVlabs/Eagle)** `[2026-05]` 🔥
  * **核心優勢**：**NVIDIA 顛覆視覺定位的 CVPR 2026 神作！首創「平行框解碼 (PBD)」徹底打破大模型自迴歸生成座標的龜速與誤差，單卡 H100 狂飆 12.7 BPS！** 捨棄傳統將座標拆成 Token 逐一生成的作法，LocateAnything 將邊界框視為不可分割的「幾何原子單元」一步到位預測。結合高達 7.85 億的巨量邊界框訓練標註與獨創的 Hybrid 模式（在極速並行與嚴謹自迴歸間動態切換、遇錯重解），在 UI 元素定位與 LVIS 高精度基準上強勢輾壓 Qwen3-VL 與 Rex-Omni。
  * **解決痛點 / 推薦場景**：**完美解決了傳統視覺大模型 (VLM) 應用於 AI Agent 與具身智能時「看得懂卻找得極慢、座標框亂跳前後矛盾」的致命痛點。** 僅 3B 參數，只需 16GB 消費級顯存（如 RTX 3090/4090）即可流暢本地部署。極度推薦開發者用於打造毫秒級反應的**電腦操作智能體 (Computer Use Agent)**、**精準點擊 UI 的 RPA 自動化導航副駕**，以及需要極低延遲的**具身機器人 (Embodied AI) 視覺抓取中樞**。
  * **資源**：[🐙 GitHub](https://github.com/NVlabs/Eagle) | [📄 論文](https://research.nvidia.com/labs/lpr/locate-anything/LocateAnything.pdf) | [🤗 HF 權重](https://huggingface.co/nvidia/LocateAnything-3B) | [🌐 線上 Demo](https://huggingface.co/spaces/nvidia/LocateAnything)
  <br>`[平行框解碼]` `[UI自動化導航]` `[具身智能]` `[極低延遲]`

* **[DetAny4D (端到端 4D 開放集物體檢測基準)](https://arxiv.org/abs/2511.18814)** `[2026-02]` 🔥
  * **核心優勢**：**打破串流影片 3D 檢測的「逐幀抖動」魔咒，首創端到端 (End-to-End) 的 4D 開放集全域感知黑科技！** 徹底拋棄傳統「先檢測後追蹤 (Detect-then-Track)」的複雜級聯管線。透過全新設計的「幾何感知時空解碼器 (Spatiotemporal Decoder)」，模型能一次性從 RGB 串流影片中預測出跨幀極度穩定、全域時空一致的 3D 邊界框 (Bounding Box)。團隊更同步釋出了包含 28 萬筆序列的專用巨型資料庫 DA4D 來解決 4D 訓練資料荒。
  * **解決痛點 / 推薦場景**：**完美解決了傳統單幀 3D 檢測在動態影片中「邊界框狂抖、同一物件身分跳變」，以及依賴複雜關聯演算法導致「誤差一路放大傳染」的致命痛點。** 實測在 DA4D 基準上將跨幀變異數 (Variance) 暴力壓低 10%~30%，且 3D 精度絲毫不減。極度推薦用於打造**自動駕駛連續環境感知系統**、**具身智能 (Embodied AI) 動態軌跡預測**，以及需要長期穩定推理的**串流影片空間計算**場景。
  * **資源**：[🐙 GitHub (即將開源)](https://github.com/jarvishou829/DA4D/) | [📄 官方論文](https://arxiv.org/abs/2511.18814) | [🌐 DA4D 專案主頁](https://jarvishou829.github.io/DA4D/)
  <br>`[4D物件偵測]` `[開放集 Open-set]` `[時空一致性]` `[自駕車感知]`

* **[AFSS (Anti-Forgetting Sampling Strategy)](https://arxiv.org/abs/2603.17684)** `[2026-03]` 🔥
  * **核心優勢**：**打破 YOLO 系列「每輪看全量資料」的吃算力魔咒，零侵入性讓訓練速度狂飆 1.6 倍且精度無損！** 這篇 CVPR 2026 的強悍之作，不改 Backbone、不碰 Loss、不影響推論端 (部署零成本)。它首創將「學習充分度 (min(P, R))」作為內生探針，動態把訓練圖分為難/中/易三檔，結合「抗遺忘回看 (Continuous Review)」與「短期覆蓋 (Short-Term Coverage)」機制。讓 GPU 算力精準砸在「模型還沒學好」的困難樣本上，在 COCO 上讓 YOLO11s 訓練時間從 43.9 小時暴降至 28.4 小時。
  * **解決痛點 / 推薦場景**：**完美解決了企業在龐大自定義資料集上訓練時「GPU 算力成本極度高昂」與「中後期訓練邊際效益嚴重遞減」的致命痛點。** 由於完全不干擾原始網路架構，極度適合需要頻繁新增資料、高頻迭代模型的**自駕車感知系統**、**高頻換線的工業 AOI 瑕疵檢測**，以及所有受限於算力預算（如單卡/雙卡開發者）但渴望快速驗證迭代的企業 AI 團隊。<br>`[訓練加速神器]` `[無損提速]` `[抗遺忘採樣]` `[算力省長]`
  * **資源**：[🐙 GitHub (社群實作搜尋)](https://github.com/search?q=Does+YOLO+Really+Need+to+See+Every+Training+Image+in+Every+Epoch) | [📄 論文](https://arxiv.org/abs/2603.17684) | [📝 深度解讀](https://mp.weixin.qq.com/s/tQAlP7UmAsWT-bZLHQDaAA)

* **[EUPE: DINOv3 + SAM + CLIP 三模合一輕量檢測框架](https://github.com/little51/dinov3-samples)** `[2026]` 🔥
  * **核心優勢**：**打破大模型落地門檻的開箱即用神器，將 DINOv3、SAM 與 CLIP 的跨域超能力濃縮進極致輕量的檢測管線！** 基於 Meta 最新的 EUPE (Efficient Universal Perception Encoder) 骨幹，透過 `lightly-train` 框架高度封裝。開發者完全無需從頭煉丹，短短 10 行 Python 程式碼即可直接呼叫在 COCO 資料集上訓練完成的任務頭 (Task Head)，實現精準的開箱即用目標偵測。
  * **解決痛點 / 推薦場景**：**完美解決了傳統視覺大模型 (Vision Foundation Models) 「整合困難、需要手寫複雜下游任務頭」的致命痛點。** 官方貼心釋出從 `ConvNeXt-Tiny` 到 `ViT-Base` 等多種尺寸的預訓練權重。極度適合需要在**邊緣運算設備 (Edge AI)** 快速部署街景分析，或是缺乏算力但想享受 SOTA 級通用視覺特徵的個人開發者與中小企業。
  * **資源**：[🐙 GitHub 完整視覺化實戰源碼](https://github.com/little51/dinov3-samples) | [📄 官方框架說明](https://pypi.org/project/lightly-train)
  `[開箱即用]` `[輕量化部署]` `[三模合一]` `[極簡API]`

* **[Roboflow Trackers](https://github.com/roboflow/trackers)** `[2026]` 🔥 `[多目標跟蹤 MOT]` `[隨插即用]` `[Apache 2.0可商用]`
  * **核心優勢**：**解救演算法工程師的 MOT 隨插即用神器，一行程式碼無縫接軌任意檢測模型！** 徹底打破過去跟蹤演算法與特定檢測器深度耦合、官方程式碼難以魔改的泥淖。內建 SORT、ByteTrack (高低置信度雙階段關聯) 與 OC-SORT (抗遮擋霸主) 等主流演算法。高度模組化設計，只要你的模型（YOLO, RT-DETR 等）能吐出檢測框與置信度，它就能接手產出具備唯一 ID 的連續軌跡。
  * **解決痛點 / 推薦場景**：**完美解決了傳統跟蹤演算法「換個檢測模型就要重寫底層」以及「論文程式碼難以落地」的致命痛點。** 原生支援 CLI 指令，一鍵即可無腦處理本地視訊、攝影機或 RTSP 串流，並內建標準 HOTA 效能評估工具。極度適合需要快速部署**安防監控即時串流分析**、**高動態體育賽事轉播 (SportsMOT)**，以及**自駕車與機器人視覺**等工業級即時追蹤場景。
  * **資源**：[🐙 GitHub 官方開源](https://github.com/roboflow/trackers) | [📄 官方完整文件](https://trackers.roboflow.com) | [🌐 瀏覽器線上 DEMO](https://huggingface.co/spaces/Roboflow/Trackers)

* **[SEATrack (Simple, Efficient, and Adaptive Multimodal Tracker)](https://openaccess.thecvf.com/content/CVPR2026/papers/Su_SEATrack_Simple_Efficient_and_Adaptive_Multimodal_Tracker_CVPR_2026_paper.pdf)** `[2026-06]` 🔥 `[多模態追蹤]` `[PEFT極致輕量]` `[極端場景特化]` `[邊緣算力首選]`
  * **核心優勢**：**打破多模態追蹤參數暴漲的死局，僅需 0.6M 可訓練參數即霸榜 CVPR 2026 的極速跟蹤神作！** 徹底推翻傳統「盲目堆疊融合模塊」的套路，首創「先對齊後融合」的新範式。透過僅 0.14M 參數的 AMG-LoRA 動態對齊 RGB 與其他模態（熱紅外/深度/事件）的匹配響應，消除了跨模態注意力衝突；並結合 HMoE 分層混合專家模塊實現高效全局建模。推論速度高達 63.5 FPS，顯存僅需 1GB，效能卻強勢輾壓參數量大 25 倍的對手 (如 SDSTrack)。
  * **解決痛點 / 推薦場景**：**完美解決純 RGB 視覺在「夜間、強光、大霧」等惡劣天候下容易死機跟丟，以及傳統多模態模型「吃顯存、容易引發災難性遺忘」的致命痛點。** 面對目標短暫離開視野 (OV) 或幀丟失 (FL)，其自適應互引導機制能瞬間用可靠模態補位。極度適合部署於算力嚴苛的**無人機 (UAV) 惡劣天候全天候巡檢**、**自駕車夜視感知大腦**，以及**軍工級熱紅外線目標鎖定與安防追蹤系統**。
  * **資源**：[📄 CVPR 2026 官方論文](https://openaccess.thecvf.com/content/CVPR2026/papers/Su_SEATrack_Simple_Efficient_and_Adaptive_Multimodal_Tracker_CVPR_2026_paper.pdf) | [🔍 GitHub 潛在開源搜尋](https://github.com/search?q=SEATrack+Multimodal+Tracker)

* **[FT-FSOD (Parallel Decoder)](https://github.com/Intellindust-AI-Lab/FT-FSOD)** `[CVPR 2026]` 🔥 `[跨域少樣本]` `[並行解碼器]` `[自動化微調]`
  * **核心優勢**：**打破跨域微調的過度擬合魔咒，僅靠輕量解碼器魔改與漸進式微調，強勢輾壓 SAM 3！** 論文證實，面對巨大域偏移（如工業瑕疵、醫療影像），一味把模型做大是錯的！透過首創的「混合集成解碼器 (HED)」引入並行預測多樣性，搭配 plateau-aware 漸進式微調策略，幾乎**零額外參數**即可徹底解決少樣本訓練極易震盪與收斂困難的致命缺陷。
  * **解決痛點 / 推薦場景**：**完美解決傳統視覺模型導入特殊產業（如工業 AOI 缺陷、空拍圖、水下探勘或文件解析）時，因「標註資料極少」加「場景差異過大」導致模型泛化能力直接崩潰的痛點。** 實測在包含 100 個極端異構資料集的 RF100-VL 基準上，10-shot 效能 (41.9 mAP) 顯著擊敗 SAM 3 與 DINO 家族。極度適合沒有海量算力與標註人力、不想手動痛苦調參，卻需要讓 AI 快速適配陌生新場景的企業級跨域目標檢測任務。
  * **資源**：[🐙 GitHub 官方開源](https://github.com/Intellindust-AI-Lab/FT-FSOD)

* **[Rex-Omni](https://rex-omni.github.io/)** `[CVPR 2026]` 🔥 `[檢測一切]` `[GRPO強化學習]` `[Qwen2.5-VL底座]`
  * **核心優勢**：**打破語言理解與視覺定位的壁壘，首創引入 GRPO 強化學習的「檢測一切」多模態大模型！** 基於 3B 輕量級 Qwen2.5-VL 打造，徹底拋棄傳統 YOLO/DETR 依賴的座標迴歸（Regression），將目標偵測、OCR、GUI 定位與關鍵點提取，全部霸氣統一為「離散座標序列預測」任務。透過獨創的幾何感知獎勵函數（GRPO）進行後訓練，精準糾正了以往多模態模型（MLLM）常見的座標漂移與重複預測問題。
  * **解決痛點 / 推薦場景**：**完美解決了傳統視覺大模型「看得懂複雜指令，卻框不準精確位置」的致命痛點。** 它的零樣本 (Zero-shot) 檢測效能直接匹敵甚至超越 Grounding DINO 等專用模型。極度適合用於開發需要深度語言理解的**自動化 GUI 網頁操作代理 (Web Agent)**、**複雜圖表/排版的 OCR 系統**，以及支援自然語言指令的**開放詞彙 (Open-Vocabulary) 機器人視覺感知系統**。
  * **資源**：[🐙 專案首頁與程式碼](https://rex-omni.github.io/) | [📄 arXiv 論文](https://arxiv.org/abs/2510.12798)

* **[YOLO26 頻域增強版 (FrequencyCM × C3k2)](https://arxiv.org/abs/2509.25164)** `[2025-09]` 🔥
  * **核心優勢**：**首創「頻域增強」打破空間卷積天花板，YOLO26 透過端到端無 NMS 設計達成邊緣設備的極速推論！** 將 UCMNet 的頻率卷積模組 (FCM) 巧妙植入 C3k2，結合 STAL 小目標標籤分配與 MuSGD 優化器，以極低的計算開銷取得整圖級全局感受野。同時透過架構「做減法」(直接移除 DFL 與 NMS)，大幅降低 ONNX/TensorRT 的導出摩擦與延遲。
  * **解決痛點 / 推薦場景**：**完美解決了傳統物件偵測模型「部署後處理繁瑣」且「面對低解析、模糊與小目標時高頻細節嚴重丟失」的致命痛點。** 無需再依賴手動調參的 IoU 閾值，極度適合**硬體資源受限的邊緣運算設備 (如 Jetson Nano、無人機)**，更是打造**工業級紅外線缺陷檢測**、**低對比度醫學影像分析**與複雜場景即時目標跟蹤的工業級首選黑科技。
  * **資源**：[📄 論文](https://arxiv.org/abs/2509.25164) 
  <br>`[端到端無NMS]` `[頻域增強]` `[小目標檢測]` `[極低延遲部署]`

* **[OV-DINO](https://github.com/wanghao9610/OV-DINO)** `[2025-07-24]`
  * **核心優勢**：開源工業開放詞彙目標檢測框架。不需要預先標註所有類別，只需輸入自然語言，模型就能自動找到對應的物體。[📝 中文解讀](https://mp.weixin.qq.com/s/gLAVYFAH_39gT4XC0zWN0A)

* **[CountVid](https://www.alphaxiv.org/abs/2506.15368)** `[2025-06-18]`
  * **解決痛點**：突破傳統模型只能數「特定訓練類別」的限制，支援在動態影片中透過提示詞實現「指哪數哪」的開放世界計數。適合交通車流監控與生產線良率計算。[📝 中文解讀](https://mp.weixin.qq.com/s/hICrrfEgriyktoIxnbjPEQ)

* **[MCL (AAAI 2025)](https://github.com/facias914/sood-mcl)** `[2025]`
  * **解決痛點**：專為無人機空拍圖與衛星遙感影像設計的半監督框架。透過多線索一致性學習，只需極少量標註，就能在超大解析度影像中精準框出微小物件。[📝 中文解讀](https://zhuanlan.zhihu.com/p/26788012528)

* **[VisionReasoner](https://github.com/dvlab-research/VisionReasoner)** `[2025-05-23]`：用強化學習統一視覺感知與推理，對標大廠 VLM。

* **[GeoPix](https://github.com/Norman-Ou/GeoPix)** `[2025-06-15]`：像素級遙感多模態大模型。[📝 實驗室介紹](https://3slab.pku.edu.cn/info/1026/2121.htm)

* **[Falcon](https://deepwiki.com/TianHuiLab/Falcon)** `[2025-03-14]`：遙感視覺與語言基礎模型 (Remote Sensing VLM)。

---

## Segmentation
**✂️ Segmentation (圖像分割/實例分割/实例分割)**

> **零樣本 (Zero-shot) 分割模型徹底改變了醫療與遙測影像的標註流程。** 應用 SAM (Segment Anything Model) 架構，可將多邊形標註時間從平均 3 分鐘縮減至 2 秒內，整體人力成本驟降 85%，且維持與人工標註達 95% 的 IoU 重合度。自從 Meta 推出 Segment Anything (SAM) 以來，圖像分割已經進入「提示即分割 (Promptable Segmentation)」的時代。

### 1. SAM 家族與通用分割基石

* **[SAM-V](https://github.com/gong208/SAM-V)** `[2026-09]` 🔥
  * **核心優勢**：**把多視圖幾何先驗直接注入 SAM，在掩碼解碼之前就解決跨視角身份對應！** Meta 與 UIUC 合作，SAM（2D 分割先驗）＋VGGT（前饋多視圖幾何）端到端融合：圖像層把兩路密集特徵拼接投影成統一表示；提示層用視角專屬相機 token 加提示點位置的局部 VGGT 特徵，經交叉注意力豐富稀疏點提示，讓提示同時知道「我是誰、在哪、從哪個視角看」。掩碼解碼器一次前向對所有視圖聯合解碼，無需離線掩碼匹配、無需顯式 3D 重建。IGGT 3D 追蹤基準 ScanNet++ 上超越最強基線 PanSt3R：O-IoU 提升 5 個點、幀級召回提升 12 個點；零樣本 ScanNet 全指標領先。
  * **解決痛點 / 推薦場景**：**換個視角，SAM 就認不出同一個物體。** 傳統兩條路都有硬傷：3D 點雲分割依賴重建品質且 3D 標註稀缺；逐視圖 2D 分割再離線匹配則死在跨幀身份歧義。SAM-V 走第三條路：幾何條件前置注入。桌面 16 物體場景裡，PanSt3R 完全漏掉烏克麗麗、相機、刀（開詞彙類別不在列表裡就檢測不出），SAM-V 從點提示出發不依賴類別列表，16 個全部分割出來。極度適合**機器人抓取的多視角目標定位**、**室內 3D 感知的實例級重建**、**大視角變化的跨視圖追蹤**。
  * **資源**：[🐙 GitHub](https://github.com/gong208/SAM-V) | [📄 論文](https://arxiv.org/abs/2609.25490) | [🤗 預訓練權重](https://huggingface.co/Frank-Gong123/SAM-V)
`[多視圖實例分割]` `[SAM+VGGT]` `[幾何感知提示]` `[跨視角一致性]` `[機器人感知]`


* **[ConceptSeg-R1](https://github.com/NTU-AI4X/ConceptSeg-R1)** `[2026-05]` 🔥
  * **核心優勢**：**打破 SAM/SAM 3 「只懂標籤、不懂邏輯關係」的語義瓶頸，首創由元強化學習 (Meta-GRPO) 驅動的可提示概念分割框架！** 該神作將「分割概念」分為上下文無關 (CI)、上下文依賴 (CD) 與上下文推理 (CR) 三大層次。透過內建的「捷徑路由器 (Shortcut Router)」，它能將多模態大模型 (MLLM) 複雜的深度邏輯推理狀態，翻譯為 SAM 3 能直接讀取的「隱式概念組 (Implicit Concept Groups)」，讓模型學會從視覺演示中歸納規則，實現真正的跨圖表徵與邏輯演繹。
  * **解決痛點 / 推薦場景**：**完美解決了過往「多模態推理與像素分割間存在語義斷層」，以及傳統模型無法識別「靠環境對比與功能關係」才能定義的目標之致命痛點。** 極度適合企業用來建構**高難度醫療病灶精準定位 (如邊緣模糊的息肉或腫瘤)**、**工業級缺陷動態追蹤與對照**，以及需要強大時空推理能力的**次世代泛用型具身智能 (Embodied AI) 視覺大腦**，強勢推動視覺感知從「找物體」邁向「找概念」的典範轉移。<br>`[概念級分割]` `[超越SAM3]` `[元強化學習Meta-GRPO]` `[醫療與缺陷定位]`
  * **資源**：[🐙 GitHub](https://github.com/NTU-AI4X/ConceptSeg-R1) | [📄 論文](https://arxiv.org/abs/2605.20385) | [🌐 專案主頁](https://ntu-ai4x.github.io/ConceptSeg-R1)

* **[CAFe-DINO (DINO-Soars)](https://github.com/rfaulk/DINO_Soars)** `[2026-05]` 🔥
  * **核心優勢**：**打破遙感分割「密集標註地獄」與「巨大域落差」，首創零遙感微調即稱霸 OVSS 的跨域遷移神作！** 這篇 CVPR 2026 Workshop 的重磅論文，巧妙繞過直接拿 DINOv3 跑遙感圖會「糊成一團」的痛點。其核心在於不重訓骨幹，而是利用「空間去噪＋跨類別推理」的成本聚合網路 (Cost Aggregation Network)，搭配凍結的特徵引導上採樣 (AnyUp)，將 DINOv3 的強大潛在表徵「無損洗淨」後遷移至遙感視角。僅用 COCO-Stuff 的 41 個遙感相關子類進行訓練，便在四個權威基準 (Potsdam, Vaihingen, OEM, LoveDA) 達成平均 56.5% 的 SOTA 表現。
  * **解決痛點 / 推薦場景**：**完美解決了遙感影像 (RS) 領域「標註成本極高」且模型「換個城市就拉胯」的致命痛點。** 由於實現了真正的「零遙感微調」，極度適合資源受限但需處理巨量衛星影像的企業或公部門。是建構**跨城市/跨氣候的全球自動化地表覆蓋製圖**、**災區快速變遷分析**，以及**免標註開詞彙無人機 (UAV) 巡檢系統**的工業級首選。<br>`[零遙感微調]` `[OVSS開詞彙分割]` `[DINOv3魔改]` `[遙感衛星大腦]`
  * **資源**：[🐙 GitHub](https://github.com/rfaulk/DINO_Soars) | [📄 論文](https://arxiv.org/abs/2605.03175) | [📝 深度解讀](https://mp.weixin.qq.com/s/UfkO6YAlBO-vnLhGbNtyhA)

* **[LuoHuaLabel (基於 SAM 3 的智慧標註神器)](https://github.com/luohuabuxiema/LuoHuaLabel)** `[2026]` 🔥
  * **核心優勢**：**徹底解放雙手的資料標註黑科技，以 SAM 3 驅動的次世代視覺標註系統！** 完美整合 Segment Anything 3 (SAM 3) 的強大零樣本 (Zero-shot) 分割能力，捨棄傳統耗時的手繪多邊形。支援「單點極速提取輪廓」與「自然語言提示 (Prompt) 全圖自動打框」。更獨創原生 OBB 旋轉框控制手柄（具備防變形與 360° 平滑旋轉），效能與體驗全面輾壓傳統 Labelme / LabelImg。
  * **解決痛點 / 推薦場景**：**完美解決了電腦視覺專案中「手動標註耗時崩潰」、「傾斜目標難以精準框選」以及「標註格式轉換繁瑣」的三大致命痛點。** 系統內建一鍵訓練/驗證集劃分，並支援 JSON、YOLO (.txt 自動座標歸一化)、XML 等多格式無縫匯出。極度適合用於**無人機遙感影像分析 (Remote Sensing)**、**複雜 OCR 文本檢測**，以及需要快速量產高品質**實例分割 (Instance Segmentation)** 訓練資料的工業級開發團隊。
  * **資源**：[🐙 GitHub 官方源碼](https://github.com/luohuabuxiema/LuoHuaLabel) | [📄 SAM 3 論文 (arXiv:2511.16719)](https://arxiv.org/abs/2511.16719) | [📝 開發者實戰指南](https://blog.csdn.net/weixin_29100927/article/details/158752105)
  `[SAM3驅動]` `[智慧標註神器]` `[OBB旋轉框]` `[零成本開源]`

* **[Falcon Perception](https://github.com/tiiuae/falcon-perception)** `[2026-04-01]` 🔥
  * **核心優勢**：**0.6B 極簡單棧架構，開放詞彙分割強勢幹翻 SAM 3！** TII 團隊革命性力作，徹底拋棄傳統「檢測+分割」的複雜 Pipeline，首創「早融合 + 混合注意力」的單一 Transformer 網路。在密集實例（擁擠場景）得分高達 72.6，遙遙領先 SAM 3 (58.4) 與 Qwen3-VL-30B。
  * **解決痛點 / 推薦場景**：**解決了傳統視覺模型模組堆疊導致的「高延遲、難維護」痛點。** 無需繁瑣的後處理與匈牙利匹配，一步到位完成檢測與理解。非常適合算力受限的邊緣運算設備，或需要處理擁擠場景的高效能應用。
  * **資源**：[🐙 GitHub](https://github.com/tiiuae/falcon-perception) | [📄 論文](https://arxiv.org/abs/2603.27365) | [🌐 線上 Demo](https://vision.falcon.aidrc.tii.ae/)

* **[SAM3-I](https://github.com/debby-0527/SAM3-I)** `[2026-05]` 🔥 `[指令驅動]` `[免大模型代理]` `[部件級分割]`
  * **核心優勢**：**打破 SAM 依賴多模態大模型的硬體枷鎖，1.1B 參數效能強勢輾壓 8.8B 巨獸！** 這項由騰訊微信與頂尖大學聯手發表於 ACL 2026 的黑科技，首創「指令感知級聯適配器 (S-Adapter/C-Adapter)」，讓 SAM3 直接具備理解複雜自然語言（如「用來解渴的東西」而非單純的名詞「杯子」）的能力。不需破壞預訓練權重，即可實現從「單純識物」到「高階邏輯聽令」的進化。
  * **解決痛點 / 推薦場景**：**完美解決傳統 SAM 結合 VLM Agent 時「推論極慢、極吃記憶體、容易產生級聯誤差」的致命痛點。** 特別是在面對「一對多」的複雜場景與極精細的「部件級 (Part-level) 分割」時（如精準分割出「帶有鉻合金排氣管的黑色管子」），其準確度遠超過往 SOTA。極度適合部署於**資源受限的邊緣視覺設備 (Edge AI)**、**高互動性具身智能機器人 (Embodied AI)**，以及需要處理**精細工業/醫療影像的零樣本分割系統**。
  * **資源**：[🐙 GitHub](https://github.com/debby-0527/SAM3-I) | [📄 論文](https://arxiv.org/abs/2512.04585)

* **[Meta SAM 3](https://github.com/facebookresearch/sam3)**
  * **核心優勢**：Meta 官方最新分割一切模型，持續推進零樣本分割的極限。[📝 公眾號解讀](https://mp.weixin.qq.com/s/7uDHXQd1ES2mV4dZFB7VMw)

* **Meta SAM 2 及其變體**：
  * [**Meta SAM 2 官方**](https://ai.meta.com/sam2/) | [📝 60行程式碼微調教學](https://mp.weixin.qq.com/s/YfgYCzvi0cXxOFIfQvE_9w)
  * [**SAM2Long**](https://github.com/Mark12Ding/SAM2Long)：解決 SAM 2 長影片追蹤容易丟失目標的問題，影視特效自動摳圖利器。
  * [**SAM2Point**](https://github.com/ZiyuGuo99/SAM2Point)：將 SAM 2 的能力延伸至 3D 點雲數據，為自駕車光達 (LiDAR) 與 3D 醫學影像帶來零樣本分割能力。
  * [**Grounded SAM 2**](https://github.com/IDEA-Research/Grounded-SAM-2)：結合文字 grounding 技術，在影片中追蹤特定物件。

### 2. 領域特化與多模態分割模型

* **[Molmo 3 (Ai2：開源 3D 視覺語言模型、4B／8B、Depth-Eval 83.0 勝 Gemini 4 Argon、指向加分割同一顆模型)](https://huggingface.co/blog/allenai/molmo3)** `[2026-12-03]` `[開源權重]` `[Apache 2.0]` `[3D 視覺]` `[VLM]` `[分割]` `[機器人]`
  * **核心優勢**：**Ai2 在 12 月 3 日推出的 Molmo 3：4B／8B 雙尺寸開源視覺語言模型，把場景幾何理解、3D 定位與空間推理收進同一顆模型，同時保留 Molmo 2 的通用圖像與影片理解。** 8B 在 Depth-Eval 拿 83.0 分，勝 Gemini 4 Argon 的 62.0；2D 多視角指向 83.0，勝 GPT-6 Astra 的 68.2；3D 多視角指向 66.6，對手只有 12.3。關鍵設計是 MolmoPoint 的注意力指向頭：用專用 token 標位置、不以文字生成座標，再加原生分割頭（mask token 加輕量精修），同一顆模型就能指、能框、能出遮罩，還能估深度、法線方向與跨視角對應點。
  * **解決痛點 / 推薦場景**：**解決了「傳統 VLM 看得懂圖、說得出內容，卻答不出東西離多遠、朝哪個面、換個角度還認不認得；要像素級遮罩還得外掛 SAM，框與罩經常對不上」的痛點。** 舊方法：描述歸描述、定位歸定位，機器人抓取、AR、3D 重建這類要空間感知的應用得縫好幾個模型。甜點區：想拿一顆開源模型同時做指向與分割的團隊，或拿它當視覺語言動作策略（VLA）的骨幹做空間操作任務。誠實講定位：分割仍輸專門模型，SACo/Gold 上 SAM 3 的 92.2 mIoU 高於 Molmo 3 8B 的 84.0；PixMoPoints-Eval2 分割 68.7 mIoU 略低於 Gemini 4 Argon 的 69.5；長影片理解小幅下滑。
  * **量化基準 (皆 Ai2 官方公布，尚未獨立複現)**：Depth-Eval：8B 83.0（Gemini 4 Argon 62.0，17 個資料集平均、誤差在 1.25 倍內算對）；NYUv2 法線：8B 67.8% 在 11.25° 內（Gemini 4 Argon 55.9%）；Normal-Eval：8B 74.7%（Metric3D v2 72.4%、GPT-6 Astra 56.7%、Qwen3.8-27B 23.4%）；Distance-Eval：8B 76.0%（4B 77.3%、Gemini 4 Argon 58.3%）；2D MVP-Eval：8B 83.0（GPT-6 Astra 68.2、Gemini 4 Argon 63.7）；3D MVP-Eval：8B 66.6（GPT-6 Astra 12.3）；PixMoPoints-Eval2 指向：8B 86.8 F1（GPT-6 Astra 83.4、Gemini 4 Argon 89.0）；分割：8B 68.7 mIoU（Gemini 4 Argon 69.5、SAM 3 53.5）；空間推理七項平均：4B 64.5（Qwen3.8-27B 55.1）；RoboTwin 2.0 Hard：4B 28.7%（Qwen3.5-4B 16.3%）；訓練：2,232 萬筆不重複訓練樣本、11 個新資料集、11 項新評測；硬體：4B 建議 16GB 顯存、8B 建議 24GB；授權 Apache 2.0。
  * **資源**：[🤗 HF 官方部落格 (Molmo 3)](https://huggingface.co/blog/allenai/molmo3) | [🤗 HF 模型合集 (allenai/Molmo3)](https://huggingface.co/collections/allenai/molmo3)
  * **查證狀態**：HF 部落格戳記 2026-12-03T15:55:32Z，換算台北 12 月 3 日 23:55，落在窗口內。所有基準皆 Ai2 官方公布，尚未獨立複現；11 項新評測為 Ai2 自建，跨家比較時口徑宜打折看。重要出入：部落格稱權重、資料與訓練程式碼一併釋出，但 12 月 3 日當天模型卡與訓練倉庫顯示 11 個新資料集標示為即將推出、訓練程式碼為即將推出，權重、處理器程式碼與支援指向、分割頭的 vLLM 實作已可取得，完整重現目前做不到。授權注意：權重為 Apache 2.0、用途標示為研究與教育；部分第三方訓練資料限學術與非商業研究用途，商用前請逐一確認來源授權；模型卡明言不直接預測機器人動作、不做編碼與工具呼叫。
* **[Xiaomi-Lens-0 (SeerRay-Lab)](https://github.com/SeerRay-Lab/Xiaomi-Lens-0)** `[2026-10]` 🔥 `[指代實例分割]` `[Qwen3.5-4B底座]` `[Mask Token]` `[視覺Latent推理]` `[Apache 2.0]`
  * **核心優勢**：**讓 VLM 自己「吐」出遮罩：每個 `<|mask|>` token 的隱狀態就是該實例的視覺 latent，輕量解碼器拿它去和視覺編碼器的 patch 特徵逐點比對、拼回全解析度遮罩，不用外掛 SAM、也不用額外的分割編碼器。** 小米 SeerRay-Lab 開源，基於 Qwen3.5-4B，輸出格式 `<bbox>[座標]</bbox><mask><|mask|></mask>` 一框一罩嚴格配對；mask 監督直接回傳共享主幹，語言理解和像素定位練的是同一套表徵。連推理過程都能接地：`<|mask|>` 可以出現在思考鏈中間，數到哪個、指到哪個就即時解出那個的遮罩（官方稱 Thinking with Visual Latents）。
  * **解決痛點 / 推薦場景**：**傳統 VLM 只會說和畫框，真要像素級遮罩得再縫一個 SAM，框和罩還經常對不上（檢得出、分不出）。** 官方技術報告（arXiv:2610.23279）：指代表達分割八個 RefCOCO 系列切分 cIoU 全第一、平均 81.4，贏過對照組裡未公開釋出的 Qwen3-VL-Seg 4B（約 78.6）與 SAM 3（約 71.7）；指代理解八切分七個第一、比 Qwen3.5 主幹平均高 5.6 分；COCO 多實例定位 F1 63.9 居首，ReasonSeg 與具身指代 RoboRefIt 四項指標全第一，CountQA 50.6（主幹 43.8）。同步釋出 LensBench（1,200 組、4,800 條指令，含航拍／駕駛／全景）。訓練兩階段（先凍主幹只練解碼器、再全參數微調），訓練程式碼、權重、推論與評測全開。極度適合**具身操作的語言指物**、**遙感與行業場景的指代分割微調**、**需要邊推理邊定位的視覺 Agent**。⚠️ 官方自評、未經第三方復現；自家 LensBench 也顯示弱項：隱含指令 cIoU 從 71.4 掉到 54.7，全景多目標更掉到 48.9，密集與迂迴指代仍弱；部署要用它的專用套件，vLLM 服務要拆文字與 mask 兩個程序，不是 stock transformers 直接套用。
  * **資源**：[🐙 GitHub](https://github.com/SeerRay-Lab/Xiaomi-Lens-0) | [📄 技術報告 (arXiv:2610.23279)](https://arxiv.org/abs/2610.23279) | [🤗 模型權重](https://huggingface.co/SeerRay-Lab/Xiaomi-Lens-0) | [🤗 LensBench](https://huggingface.co/datasets/SeerRay-Lab/LensBench) | [🌐 專案頁](https://seerray-lab.github.io/Xiaomi-Lens-0/)

* **[RMAE-ProGRess (LCA / LCAR)](https://openaccess.thecvf.com/content/CVPR2026/html/Bhurtel_RMAE-ProGRess_Advancing_Semantic_Segmentation_in_Unstructured_Environments_CVPR_2026_paper.html)** `[2026-06-03]` 🔥 `[CVPR 2026]` `[非結構化語義分割]` `[LCA輕量通道注意力]` `[越野與遙感特化]` `[即插即用]`
  * **核心優勢**：**打破傳統 CNN/ViT 在非幾何場景的性能瓶頸，美國霍華德大學 CoE-AIML 團隊提出專為非結構化環境打造的語義分割 SOTA 架構！** 針對越野、碎石、泥地與陰影交界等無規則邊界的環境，創新採用「RMAE 編碼器（裁剪 ViTMAE 並跳層提取特徵，參數量大減至 29.9M~58.5M）➔ F2P 頸部（多尺度金字塔翻譯）➔ ProGRess 解碼器（PLF 遞歸融合 ➔ LCAR 逐像素門控 ➔ BFF 最終聚合）」三層架構。其核心 LCA（輕量通道注意力）完全捨棄傳統 SE/CBAM 的全局池化（pooling-free），利用 1×1 卷積在像素級保留 $H \times W$ 空間解析度進行局部通道重標定；LCAR 則在深層注入殘差穩住抽象語義。在 RELLIS-3D 達到 **57.41% mIoU**、RELLIS-3DC 達到 **78.95% mIoU**、RUGD 達到 **45.63% mIoU**，保持極具競爭力的參數量與顯存佔用。
  * **解決痛點 / 推薦場景**：**完美解決了傳統語義分割模型在「越野/林地/泥地等非結構化場景視覺證據不穩定、缺乏規則幾何先驗」，以及「全局平均池化注意力抹平局部紋理差異導致邊界嚴重混淆」的工業級落地痛點。** LCA 模組具備「輸入輸出形狀完全不變（$B \times C \times H \times W$）、運算極簡、不依賴特定 Backbone」等即插即用特性，可自由嵌入 FPN、UNet、DeepLabV3+ 等各類分割解碼器中。極度適合用於**自駕車越野環境感知**、**無人機農業與林業遙感地物分割**、**礦區/災區機器人語義導航**，以及**複雜醫學器官邊界精細分割**。
  * **資源**：[📄 CVF 官方論文 (CVPR 2026)](https://www.google.com/search?q=https://openaccess.thecvf.com/content/CVPR2026/html/Bhurtel_RMAE-ProGRess_Advancing_Semantic_Segmentation_in_Unstructured_Environments_CVPR_2026_paper.pdf) | [📑 PDF 全文](https://openaccess.thecvf.com/content/CVPR2026/papers/Bhurtel_RMAE-ProGRess_Advancing_Semantic_Segmentation_in_Unstructured_Environments_CVPR_2026_paper.pdf) | [📦 補充材料 (PDF)](https://openaccess.thecvf.com/content/CVPR2026/supplemental/Bhurtel_RMAE-ProGRess_Advancing_Semantic_CVPR_2026_supplemental.pdf) | [🌐 官方專案首頁](https://coeaiml.gitlab.io/offroad-seg) | [🐙 官方代碼庫 (GitLab)](https://gitlab.com/coeaiml/rmae-progress)

* **[SOPSeg](https://github.com/wchh-2000/SOPSeg)** `[2026-06]` 🔥 `[CVPR 2026]` `[遥感小目標實例分割]` `[區域自適應放大RAM]` `[定向提示OPM]` `[邊緣感知EDE]` `[ReSOS資料集]`
  * **核心優勢**：**打破 SAM 面對遥感小目標的「水土不服」，中國科學院與浙大團隊提出「凍結 SAM 編碼器 + 輕量解碼器」的提示驅動實例分割框架！** 論文（CVPR 2026 Findings）指出小目標在 SAM 早期降採樣中易丟失細節，SOPSeg 創新構建三大模組：區域自適應放大（RAM）根據目標尺寸自適應裁剪並雙線性插值動態調整位置嵌入（PEI），使小目標獲得 4 倍以上放大且無需重訓骨幹；定向提示機制（OPM）從有向邊界框（OBB）提取幾何中心與兩短邊中點作為三關鍵點提示，無損相容旋轉目標；具備邊緣預測的增強解碼器（EDE）引入可學習邊緣標記與多尺度漸進式細化。在 iSAID 7 類小目標上達 **82.96% mIoU**（參數量僅 311M、1244 GFLOPs），並基於 SODA-A 自動構建出含 75 萬像素級實例的大規模 ReSOS 資料集。
  * **解決痛點 / 推薦場景**：**完美解決了對地觀測中「32×32 像素以下微小目標（車輛、船舶、飛機）經下採樣特徵丟失導致密集黏連、SAM 水平框無法適配遥感旋轉 OBB、以及像素級標註成本極度高昂」的三大落地痛點。** 驗證了「以框生掩碼」全自動標註生產線的可行性。極度適合**高解析度衛星與無人機對地觀測（都市規劃/環境監測/災防應變）**、**密集小目標與旋轉目標精細實例分割**，以及**海量遥感影像低成本自動化像素級標註管線**。
  * **資源**：[🐙 GitHub 官方開源](https://github.com/wchh-2000/SOPSeg) | [📄 官方論文 (CVF Open Access)](https://openaccess.thecvf.com/content/CVPR2026F/html/Wang_Prompt-driven_Small_Object_Instance_Segmentation_in_Earth_Observation_CVPRF_2026_paper.html) | [📑 PDF 全文](https://openaccess.thecvf.com/content/CVPR2026F/papers/Wang_Prompt-driven_Small_Object_Instance_Segmentation_in_Earth_Observation_CVPRF_2026_paper.pdf) | [🌐 CVPR 虛擬論文頁](https://cvpr.thecvf.com/virtual/2026/poster/41223)

* [EReCu](https://www.google.com/search?q=%E9%80%A3%E7%B5%90) [2026-03-12] 🔥 [無監督偽裝目標檢測]
  * **核心優勢**：**首創「師生自進化閉環」與多線索原生感知（MNP），在無監督條件下實現結構保持的偽裝目標與缺陷分割！** 該項發表於 CVPR 2026 的工作結合 MNP 提取低層紋理與中層語義原生先驗、PEF 偽標籤演化融合去噪，以及 LPR 局部細化邊緣保真，在 COD10K-Test 基準上將 S-measure 提升至 0.7221，具備極強的背景抑制與細節感知能力。
  * **解決痛點 / 描述**：傳統無監督方法面臨「偽標籤自訓練導致邊界外擴過檢」與「純特徵分離導致細小劃痕/漏檢」的兩難衝突。EReCu 透過原圖線索約束與偽標籤逐輪清洗重灌，有效解決工業現場因材質、打光或相機參數漂移造成的掩碼失效與像素級標註成本失控問題。
  * **資源**：[📄 論文 (arXiv:2603.11521)](https://arxiv.org/abs/2603.11521) | [🐙 GitHub 專案](https://github.com/JSLiam94/EReCu) | [📄 CVPR 官方頁面](https://openaccess.thecvf.com/content/CVPR2026/html/Jiang_EReCu_Pseudo-label_Evolution_Fusion_and_Refinement_with_Multi-Cue_Learning_for_CVPR_2026_paper.html)

* **[VGGT-S (VGGT-Segmentor)](https://github.com/buaa-colalab/VGGT-S)** `[2026-04]` 🔥 `[跨視角分割]` `[幾何增強]` `[Ego-Exo對齊]` `[免配對預訓練]`
  * **核心優勢**：**打破多視角像素匹配的漂移魔咒，首創將「幾何點投影」作為粗提示的跨視角分割神作！** 這篇由北航發表的 CVPR 2026 Oral 論文，巧妙地避開了直接進行像素級匹配易失效的陷阱。它凍結了強大的 VGGT 幾何基礎模型編碼器，不強求精確的點對點對齊，而是將投影點當作「幾何錨點提示 (Geometric Prompts)」，再搭配輕量級的聯合分割頭 (Union Segmentation Head) 進行特徵融合與遮罩細化 (Mask Refinement)。在無配對數據 (Correspondence-free) 預訓練下，IoU 效能依然狂碾 DOMR 等現有 SOTA 超過 10 幾個百分點。
  * **解決痛點 / 推薦場景**：**完美解決了「第一人稱 (Ego) 視角極易被手部遮擋」與「第三人稱 (Exo) 視角目標過小且背景相似物干擾多」，導致傳統模型在跨視角轉換時形狀崩壞的致命痛點。** 只要給定一個視角的目標遮罩，模型就能靠著空間幾何直覺，在另一個截然不同的視角精準框出同一物體。極度推薦給開發**具身智能機器人 (Embodied AI) 模仿學習與雙臂操作**、**AR/VR 遠端專家空間協作系統**，以及需要多相機聯合感知的**無人機與地面視角協同監控**的工程團隊。
  * **資源**：[🐙 GitHub 官方開源](https://github.com/buaa-colalab/VGGT-S) | [📄 官方論文 (arXiv:2604.13596)](https://arxiv.org/abs/2604.13596)

* **[DiCLIP (Diffusion Enhanced CLIP for Weakly Supervised Segmentation)](https://github.com/zwyang6/DiCLIP)** `[2026-06]` 🔥 `[弱監督分割 WSSS]` `[知識遷移]` `[訓練降本 90%]` `[生成式賦能]`
  * **核心優勢**：**徹底終結弱監督語義分割「只亮核心局部、邊界殘缺不全」的先天盲區，用 1/10 的訓練成本逼近全監督 96.6% 的效能極限！** 復旦大學團隊最新力作，精準指出傳統 CLIP 偏向全局語意、缺乏像素空間細節的「近視眼」痛點。DiCLIP 革命性地將 Stable Diffusion (SD) 的 self-attention map 視為天然的空間老師，首創 ACR 遞歸精化與 VCE 視覺增強機制，將豐富的幾何局部一致性注入 CLIP 中。同時利用 SD 離線生成單類別乾淨圖像建立 Key-Value Cache 視覺知識庫，將傳統的 patch-text 對齊強勢升級為「視覺檢索範式」。
  * **解決痛點 / 推薦場景**：**完美解決了傳統弱監督分割 (WSSS) 依賴海量像素級 Mask 標註導致「成本高昂、冷啟動極慢」的工業致命痛點。** 由於 SD 全程凍結且不參與重訓，整體線上訓練時間暴砍至 WeCLIP 的 42.6% 與 WeakCLIP 的 9.9%，在單張消費級顯卡上即可極速收斂（4.8G 顯存、115 分鐘完訓）。極度適合需要**低成本快速原型驗證的語義分割專案**、缺乏人工標註心力的**自動駕駛開放世界邊緣案例感知**，以及探索**「生成式模型賦能基礎視覺模型」**的次世代多模態研究。
  * **資源**：[🐙 GitHub](https://github.com/zwyang6/DiCLIP) | [📄 論文](https://arxiv.org/abs/2606.23050) *(註：實際 arXiv 頁面依官方為準)*

* **[CaptionFormer](https://www.gabriel.fiastre.fr/captionformer/)** `[2026-06]` 🔥
  * **核心優勢**：**首創端到端整合「像素級分割、跨幀追蹤與自然語言描述 (DVOC)」的統一架構，並神來一筆運用 VLM (Gemini 2.0) 自動合成海量影片軌跡標註，將訓練成本狂降至傳統方法的十分之一 (僅需 ~208 GPU hours)！** 巧妙地將缺乏描述的 LVIS/LV-VIS 標註轉化為高品質的時空軌跡數據集，讓模型在單一管線中學會精準的「時間與物理一致性」。
  * **解決痛點 / 推薦場景**：**完美解決了傳統影片理解任務中「人工逐幀標註成本爆炸」與「多模組拼接（檢測+追蹤+生成分開做）導致時空語意斷層」的致命痛點。** 藉由創新的時序聚合 (Temporal Aggregation) 技術，模型能精確掌握同一個物體「在哪裡、去了哪、正在做什麼」。是打造**零樣本長影片語意檢索 (Zero-shot Video Retrieval)**、**機器人動態場景感知**、**高階智慧安防監控**與**互動式 AI 影片編輯**的次世代神作。

* **[SAM3-LoRA 醫學影像微調實戰 (ISIC 2018)](https://github.com/little51/dinov3-course)** `[2026]` 🔥
  * **核心優勢**：**打破通用大模型在專業領域「水土不服」的魔咒，6GB 顯存即可實現 SAM3 的極速領域特化！** 針對 SAM3 在醫療影像上零樣本能力低下的問題，捨棄昂貴的全參數訓練，導入 LoRA 技術僅微調 0.43% 的關鍵參數 (Q/V/K/Out)。並創新結合「邊界框 (Bounding Box) 提示詞」自動對齊策略，僅需 1 輪訓練即可將皮膚癌病灶的 Dice 係數由 0.892 暴升至 0.943，大幅提升邊緣輪廓的精準度。
  * **解決痛點 / 推薦場景**：**完美解決了將視覺大模型 (VFM) 導入特殊產業時「缺乏自然語言提示詞」以及「全量微調算力門檻過高 (需 12GB+ 顯存)」的致命痛點。** 此開源管線為開發者提供了標準化的二次開發路徑，後續更可無縫串聯 YOLO 等目標偵測模型，實現「先檢測、後精細分割」的全自動化流水線。極度適合**醫療病灶高精度輔助診斷**、**工業 AOI 複雜瑕疵提取**，以及缺乏龐大 GPU 算力的**個人開發者與學術研究團隊**。
  * **資源**：[🐙 GitHub 完整微調源碼](https://github.com/little51/dinov3-course) | [📝 SAM3 微調技術深度解析](https://blog.csdn.net/little51/article/details/145892552)
  `[SAM3微調]` `[醫療影像特化]` `[低算力救星]` `[LoRA極速煉丹]`

* **[X2SAM](https://github.com/wanghao9610/X2SAM)** `[2026-05]` 🔥 `[圖影大一統]` `[多模態分割]` `[時序一致性]`
  * **核心優勢**：**終結圖像與影片分割割裂的全新範式，單一模型包辦 14 項分割任務的通用視覺大腦！** 結合 Qwen3-VL 的語意理解與 SAM2 的精準分割，X2SAM 首次在單一框架內同時支援圖像/影片雙輸入與文字/視覺（點、框）雙提示。其獨創的 **Mask 記憶模組 (Mask Memory Module)** 作為短期視覺工作記憶，在影片推理分割 (V-Rea. Seg.) 上狂飆提升 14.2 個百分點，強勢刷新 SOTA。
  * **解決痛點 / 推薦場景**：**完美解決了過往模型「只能做圖或只能做影片」的架構碎片化痛點，以及影片分割中常見的物體身份跳變與閃爍問題。** 透過 6 幀的 FIFO 記憶機制保持極高的時序一致性。極度適合用於開發**全能型具身智能 (Embodied AI) 連續環境感知系統**、**高互動性影視特效自動摳圖**，以及需要精準追蹤動態目標的**安防監控與自駕車視覺**。
  * **資源**：[🐙 GitHub](https://github.com/wanghao9610/X2SAM) | [📄 論文](https://arxiv.org/abs/2605.00891) | [🌐 專案主頁](https://wanghao9610.github.io/X2SAM)

* **[BCSI (Bidirectional Channel-selective Semantic Interaction)](https://arxiv.org/abs/2601.05855)** `[2026-01]` 🔥
  * **核心優勢**：**AAAI 2026 醫學影像分割神作！首創「雙向通道級交互」徹底打破半監督學習的誤差累積與特徵同質化瓶頸。** 捨棄臃腫的多分支架構，採用極簡單編碼器設計，並導入「語義–空間雙維度擾動」與動態通道選擇路由 (CR)。它能精準篩選出高價值的特徵通道，讓標註與未標註資料進行高純度、無雜訊的雙向信息交換，在 BraTS-2019 (腦腫瘤) 僅用 20% 標註資料，表現便超越全量標註的全監督模型！
  * **解決痛點 / 推薦場景**：**完美解決了臨床醫學影像「像素級標註成本極高（需耗費醫師大量時間）」且「傳統半監督模型極易受偽標籤雜訊干擾而崩潰」的致命痛點。** 極度推薦用於打造**企業級 AI 醫療輔助診斷系統**、**複雜 3D 微小器官精準定位**（如難度極高的胰臟分割），是醫療 AI 演算法團隊在極少數標註資源下，榨出臨床級高精度的工業級首選黑科技。
  * **資源**：[🐙 GitHub](https://github.com/taozh2017/BCSI) | [📄 論文](https://arxiv.org/abs/2601.05855) 
  <br>`[半監督學習]` `[醫學影像分割]` `[雙向通道交互]` `[免大量標註]`

* **[RNS (Retrieve and Segment)](https://github.com/TilemahosAravanis/Retrieve-and-Segment)** `[CVPR 2026]` 🔥 `[視覺RAG]` `[少樣本分割]` `[測試時適配]`
  * **核心優勢**：**引入「視覺 RAG」的開放詞彙分割破局者，僅需 1 張支援圖即可讓 SAM 2.1 效能暴增 22%！** 徹底拋棄昂貴的離線全局訓練，RNS 是一個檢索增強的「測試時適配器 (Test-time Adapter)」。它在推理時，會針對當前畫面即時檢索最相關的視覺特徵，並與文本特徵動態融合，為每張測試圖「即時」訓練一個專屬輕量分類器，精準彌補了純文本無法捕捉細粒度邊界的缺陷。
  * **解決痛點 / 推薦場景**：**完美解決了傳統開放世界分割中「純文字描述太抽象，但海量像素標註又太昂貴」的兩難痛點。** 企業無需再為冷門類別準備成千上萬的數據，只需提供 1~20 張目標的標註圖（1-shot 到 20-shot），模型就能達到接近全監督的精準度。極度適合用於**工業級罕見瑕疵 AOI 檢測**、**醫療影像特定病灶高精確摳圖**，以及需要快速適配新場景的**客製化自動標註管線**。
  * **資源**：[🐙 GitHub](https://github.com/TilemahosAravanis/Retrieve-and-Segment) | [📄 論文](https://arxiv.org/abs/2602.XXXXX) *(註：以實際 arXiv 連結為準)*

* **[TIPSv2](https://github.com/google-deepmind/tips)** `[CVPR 2026]` 🔥 `[像素級理解]` `[零樣本分割]` `[視覺-語言預訓練]`
  * **核心優勢**：**打破 CLIP 與 DINOv2 局限，達成「像素級」Patch-Text 對齊的視覺編碼器新霸主！** 谷歌開源的 TIPSv2，創新提出 `iBOT++` 掩碼圖像建模目標，首度強制模型「對齊可見 Token 的表徵」，並結合 Head-only EMA 與多粒度文本描述策略。在零樣本分割任務上全面輾壓 SigLIP2 與 DINOv2 (例如 PASCAL VOC 達 62.4 mIoU)，實現前所未有的邊界清晰度與語意一致性。
  * **解決痛點 / 推薦場景**：**完美解決了傳統視覺-語言大模型「認得出貓，但無法精確框出貓的每一寸毛髮（Patch 級別輪廓）」的致命痛點。** 由於大幅提升了特徵圖的平滑度與局部語意捕捉能力，是打造**自動駕駛場景精細感知**、**醫療影像像素級病灶分割**，以及**機器人高精度抓取**等密集預測 (Dense Prediction) 任務的工業級底座首選。
  * **資源**：[🐙 項目頁面與程式碼](https://github.com/google-deepmind/tips)

* **[INSID3](https://visinf.github.io/INSID3)** `[CVPR 2026]` 🔥 `[免訓練分割]` `[DINOv3特化]` `[輕量極速]`
  * **核心優勢**：**打破 SAM 霸權的免訓練 (Training-Free) 分割黑科技，單一凍結 DINOv3 達成 SOTA！** 徹底拋棄傳統 In-Context Segmentation 對額外 Decoder、Fine-tuning 或 SAM 遮罩先驗的重度依賴[cite: 1]。透過首創的「位置去偏 (Positional Debiasing)」與「聚類聚合」機制，讓分割能力直接從 DINOv3 強大的自監督表示中「長出來」[cite: 1]。模型參數僅 304M，單次推論僅需 302 ms，速度與輕量化程度遠超動輒近 1B 參數的 GF-SAM (1,030 ms)[cite: 1]。
  * **解決痛點 / 推薦場景**：**完美解決了傳統視覺模型在更換資料域（如醫療影像）或不同語義粒度時，泛化能力崩潰與硬體資源消耗過大的致命痛點[cite: 1]。** 憑藉卓越的跨圖語義匹配能力，在醫療 X-Ray (+27.8 點)、PASCAL-Part (+6.0 點) 與個人化分割任務上全面輾壓對手[cite: 1]。極度適合資源受限的邊緣設備、高精確度醫療影像分析，以及需要 One-Shot 零樣本提取特定物件的工業級輕量化場景。
  * **資源**：[🐙 項目頁面與程式碼](https://visinf.github.io/INSID3)[cite: 1]

* **[Perceive Anything Model](https://www.alphaxiv.org/zh/overview/2506.05302v1)**：對標 SAM2 + LLM，不僅能分割，還能理解並描述物件。[📝 中文解讀](https://zhuanlan.zhihu.com/p/1919709726209446971)

* **[InstructSAM](https://voyagerxvoyagerx.github.io/InstructSAM/)**
  * **解決痛點**：專為地球觀測打造的免訓練分割框架。輸入指令「標記森林大火區域」，即可自動完成地理圖資分割，災防應變強大輔助。

* **[RemoteSAM](https://deepwiki.com/1e12Leon/RemoteSAM)**：面向地球觀測 (Earth Observation) 的通用分割模型。

* **[MatAnyone](https://github.com/pq-yang/MatAnyone)**：視訊摳圖專用，主打髮絲級還原。

---

## OCR
**📖 OCR (Optical Character Recognition 光學文字識別)**
**[針對物件或場景影像進行分析與偵測](https://www.twman.org/AI/CV)**

- [使用開源模型強化您的 OCR 工作流程](https://huggingface.co/blog/zh/ocr-open-models)
- [12個流行的開源免費OCR項目](https://mp.weixin.qq.com/s/7EuhnQedAX6injBL_Dg_sQ)

> **多模態大模型 (MLLM) 已成為高複雜度文檔解析的標準配置。** 結合 MinerU 或 DeepSeek-VL，針對手寫體與多語言混排表單的辨識準確率突破 96%，相較傳統 Tesseract 引擎提升 40% 的端到端資訊抽取成功率。隨著大模型技術下放，OCR 已經從單純的「字元辨識」進化為「複雜版面理解 (Document Understanding)」。

👉 *延伸閱讀：[針對物件或場景影像進行分析與偵測 (觀念總結)](https://www.twman.org/AI/CV)* | *[12個流行的開源免費OCR項目](https://mp.weixin.qq.com/s/7EuhnQedAX6injBL_Dg_sQ)*

### 1. 基於視覺大模型 (VLM) 的高精度 OCR
處理手寫字跡、模糊掃描檔與不規則表單的最佳解法。

* **[VisionPsy2 (Tether AI Research：850M／490M 端側視覺語言模型、26 項基準平均 69.30、Apache 2.0、手機 4 秒內回覆)](https://huggingface.co/blog/qvac/visionpsy2-blog)** `[2026-12-03]` `[開源權重]` `[Apache 2.0]` `[端側]` `[VLM]` `[手機]` `[輕量]`
  * **核心優勢**：**Tether AI Research 在 12 月 3 日推出的 VisionPsy2：850M 與 490M 雙尺寸端側視覺語言模型，專為手機與邊緣裝置設計。** 850M 在 26 項多模態基準平均 69.30，為受評 4B 以下 VLM 最高；文件與圖表理解追上 2B 級模型，DocVQA 95.6、ChartQA 81.2。490M 更特別：以 2-Sign Test 深度剪枝、MLP 寬度剪枝與詞彙手術，從 Qwen3.5-0.8B 砍掉 44% 參數，分數反而高於未剪的原始模型（60.98 對 59.70），證明小模型可以先剪再以蒸餾救回來。
  * **解決痛點 / 推薦場景**：**解決了「手機上的視覺問答要嘛送雲端（資料出門、要連網），要嘛模型太大跑不動」的痛點。** 舊方法：文件辨識與圖表判讀靠雲端大模型，離線場景與隱私要求高的地方用不上；本地小模型則準確率掉太多。甜點區：手機、智慧眼鏡、人形機器人這類端側裝置上的文件辨識、圖表判讀與多輪對話；或想研究模型壓縮（剪枝加蒸餾）的團隊。誠實講定位：850M 的 69.30 與 Qwen3.5-2B 的 69.25 實質打平，不是大幅超越，只是用不到一半參數追平；490M 保留 88% 的旗艦分數，仍是取捨。
  * **量化基準 (皆 Tether 官方公布，尚未獨立複現)**：26 項基準平均：850M 69.30（Qwen3.5-2B 69.25、Liquid AI LFM3-VL-2B、Gemma4-E4B 皆在其後）；490M 60.98（Qwen3.5-0.8B 59.70、VisionPsy-Nano-460M 約低 9 分）；DocVQA 95.6、ChartQA 81.2、MM-IFEval 58.4、POPE 88.1；手機實測（Galaxy S26+、llama.cpp、512×512 圖）：850M 4 秒內回覆、1.2GB 記憶體；490M 2.9 秒、0.8GB（快 23%、記憶體少 36%）；架構：Qwen3.5-0.8B 底座；490M 解碼器層由 24 層剪至 16 層；授權 Apache 2.0；權重 safetensors 與 GGUF（Q4、Q8）。
  * **資源**：[🤗 HF 官方部落格 (VisionPsy2)](https://huggingface.co/blog/qvac/visionpsy2-blog) | [🐙 GitHub 部署腳本 (tether-ai-research/qvac-visionpsy2)](https://github.com/tether-ai-research/qvac-visionpsy2)
  * **查證狀態**：Tether 官方 HF 部落格與多家報導皆標 2026 年 12 月 3 日發布。所有基準皆 Tether 官方公布，尚未獨立複現；26 項基準為 Tether 自選組合，對照組的測試條件由 Tether 設定，跨家數字宜打折看。手機實測為 Tether 以 llama.cpp 在特定機型（Galaxy S26+、Pixel 11 Pro、iPhone 17）量測，不同裝置與解析度結果會不同。部落格稱供研究與教育用途，授權為 Apache 2.0。
* **[OCRia-nano-1 (LlamaIndex：8.1M 參數的 CPU 文件解析管線、4B 文件 VLM 蒸餾而來、ParseBench-2 59.2 勝過 Tesseract)](https://huggingface.co/llamaindex/OCRia-nano-1)** `[2026-11-23]` `[開源權重]` `[OCR]` `[文件解析]` `[CPU]` `[蒸餾]` `[ParseBench-2 59.2]`
  * **核心優勢**：**LlamaIndex 在 11 月 23 日左右推出的 OCRia-nano-1：只有 8.1M 參數的文件解析管線，ONNX、INT8 量化，純 CPU 就能跑，不用顯卡。** 它是從自家 4B 文件視覺語言模型 OCRia-1 蒸餾下來的，參數只有老師的約五百分之一，卻保留了辨識文字、表格與版面的本事。做法是偵測器加辨識器的經典組合再升級：行偵測器找文字行，路由器按文字把每一行分派給拉丁、中文、阿拉伯文與希伯來文等不同辨識器，最後由 4.27M 參數的 LayoutNet 同時處理表格與版面分類。跑在開源本機解析器 LiteParse 裡面，輸出 Markdown、文字或 JSON，表格直接轉成 Markdown 表格，頁首頁尾預設移除；也能在瀏覽器裡用 WebAssembly 跑，最小配置只要約 1.5MB 模型。官方數字：ParseBench-2 59.2，勝過 Tesseract 的 48.7、Indra 1.1.2 的 55.1 與 Marker 2.2.0 的 52.5；16 核心 CPU 每秒 27.8 頁，速度約為 Tesseract 的兩倍，單核心每頁平均 426 毫秒。
  * **解決痛點 / 推薦場景**：**解決了「文件解析要嘛上雲端、要嘛又慢又不準」的痛點。** 舊方法：高品質文件解析多半靠 GPU 上的大型視覺模型或雲端服務，文件得出門、按量計費；本地免費方案 Tesseract 速度慢、表格與版面經常錯。甜點區：想在自己機器上批次處理 PDF 與掃描檔、資料不能出境的法務、財務與研究場景，以及要在瀏覽器或邊緣裝置上做文件解析的產品。提醒：圖表理解是短板，ParseBench-2 的 Charts 維度只有 3.1 分，圖表多的文件不要指望它讀懂；教師模型 OCRia-1 在 LlamaParse 上 ParseBench-2 為 87.0，高出許多，精度要求極高的場景仍應評估 GPU 方案。
  * **量化基準 (皆模型卡所載技術報告結果、同一台 16 核心 CPU、300 張隨機 ParseBench 頁面量測，尚未獨立複現)**：ParseBench-2 59.2（Tesseract 48.7、Indra 1.1.2 55.1、Marker 2.2.0 fast 52.5；維度：Text 68.5、Formatting 82.2、Tables 59.5、Charts 3.1、Layout 72.4、Forms 69.8）、OmniParseBench 74.8、ParseBench-1 52.7、olmOCR-bench 60.9、BHL 字元錯誤率 0.048。速度：16 核心每秒 27.8 頁（Tesseract 14.2 頁）；單核心每頁平均 426 毫秒、P90 862 毫秒；僅 OCR（不含 LayoutNet）每秒 37.2 頁。架構：8.1M 總參數（行偵測器 0.08M、路由器 0.04M、拉丁辨識器 0.80M、世界文字辨識器 0.98M、RTL 辨識器 0.71M、中日韓辨識器 1.27M、LayoutNet 4.27M），ONNX、INT8 量化。
  * **資源**：[🤗 HF 模型卡 (llamaindex/OCRia-nano-1)](https://huggingface.co/llamaindex/OCRia-nano-1) | [📄 技術報告 arXiv:2611.23031](https://arxiv.org/abs/2611.23031) | [🐙 GitHub 解析器 (llamaindex/liteparse)](https://github.com/llamaindex/liteparse) | [🤗 HF 教師模型 (llamaindex/OCRia-1)](https://huggingface.co/llamaindex/OCRia-1)
  * **查證狀態**：授權注意：權重不是 Apache 或 MIT，而是以 AI Pubs Open RAIL-M 為基礎的「OCRia-nano-1 Model License」自訂授權；年營收與總募資皆低於 200 萬美元的組織可免費商用，超過門檻者、以及任何與 LlamaParse 或 LlamaCloud 競爭的文件解析產品（不論規模）皆需另取商業授權；執行模型的 LiteParse 本身為 Apache 2.0。所有基準皆官方技術報告數字，尚未獨立複現；上月下載量約 12,632 次、462 個讚。

* **[Soma-1X Lite (Amini：2B 文件智慧視覺語言模型、紙本檔案轉結構化資料、olmOCR-Bench 84.7、Apache 2.0)](https://huggingface.co/AminiTech/Soma-1X-lite)** `[2026-11-25]` `[開源權重]` `[Apache 2.0]` `[文件智慧]` `[VLM]` `[2B]` `[olmOCR-Bench 84.7]`
  * **核心優勢**：**Amini 在 11 月 25 日釋出的 2B 視覺語言模型，專做一件事：把紙本檔案 (打字表格、手寫信、報表、褪色掃描件) 轉成保留版面結構的機器可讀資料，讓檔案直接進資料庫。** 以 Qwen3.5-2B 為底座，經監督微調加可驗證獎勵強化學習 (RLVR) 訓練；權重、推論指引與評估程式碼全部公開、Apache 2.0，另有 GGUF 版可跑 llama.cpp。官方稱單張 NVIDIA RTX PRO 6000 每小時可處理約 15,000 頁，GPU 運算成本約每 1,000 頁 0.22 美元。
  * **解決痛點 / 推薦場景**：**解決了「政府與檔案館的紙本紀錄要數位化，要嘛把敏感檔案送出境給外部服務、要嘛 OCR 只吐純文字、版面與表格結構全丟掉」的痛點。** 舊方法：通用 OCR 遇到手寫註記、印章、簽名與多欄排版就失準，低資源語言更慘；雲端文件 AI 則要把檔案送出自己的管轄範圍。甜點區：檔案館、政府機關、醫療與金融機構的在地文件數位化，特別是非洲語言 (斯瓦希里語、約魯巴語、豪薩語、沃洛夫語等) 的手寫與歷史文件。十種非洲語言、435 頁的評測裡平均字元錯誤率 2.90%，為五款受評開源模型最低、十種語言裡七種最佳。
  * **量化基準 (皆 Amini 官方公布，尚未獨立複現；跨家數字宜打折看)**：olmOCR-Bench 84.7 (官方比較圖稱勝過 Gemini 3.8 Flash、GPT-5.5、Claude Sonnet 5)；OmniParse-Bench 84.37 (單次推理)、86.53 (多輪重處理困難區域)；十種非洲語言平均字元錯誤率 2.90%。效率：單張 RTX PRO 6000 每小時約 15,000 頁、每 1,000 頁 GPU 運算成本約 0.22 美元。架構：2B 參數、Qwen3.5-2B 底座、SFT 加 RLVR。
  * **資源**：[🤗 HF 模型卡 (AminiTech/Soma-1X-lite)](https://huggingface.co/AminiTech/Soma-1X-lite) | [📝 Amini 技術部落格 (Introducing Soma-1X Lite)](https://medium.com/@aminitech/introducing-soma-1x-lite-a-2b-model-for-document-intelligence-63dd5de9016d) | [📰 APO 新聞稿 (2026-11-25)](https://www.africa-newsroom.com/press/printview/amini-releases-soma-an-open-ai-model-to-take-nations-from-analogue-to-aiready)
  * **查證狀態**：所有基準皆 Amini 自評，尚未獨立複現；與前沿閉源模型的比較出自 Amini 自家比較圖，非第三方評測。成本數字僅為 GPU 運算成本，不含掃描、人力與系統整合費用。

* **[Unlimited OCR 2 (無限 OCR 2：百頁文件一次解析)](https://github.com/baidu/Unlimited-OCR)** `[2026-10-27]` 🔥 `[長文件解析]` `[SR-SWA注意力]` `[恆定顯存]` `[百頁文件]` `[MIT開源]` `[VLM文件解析]`
  * **核心優勢**：**把長文件 OCR 從「幾十頁」推進到「幾百頁一次解析」，關鍵是每步解碼成本不再隨頁數膨脹。** 百度在 v1 的 R-SWA 基礎上提出 SR-SWA（Sparse Reference Sliding Window Attention，稀疏參考滑動窗口注意力）：把超長序列的圖文注意力壓縮成固定大小的工作參考集（官方以 512 tokens 為例；配置為 128 tokens 局部窗口＋32 tokens 分塊取 top-16，即 16×32＝512）。多頁模式每頁 273 個圖像 tokens，100 頁即 27,300 個輸入 tokens，但每步解碼延遲與顯存佔用幾乎維持恆定，官方稱此為有限上下文窗口內的「無限視野解析」。
  * **解決痛點 / 推薦場景**：**解決了「整本書、整套財報、整卷法務檔案必須逐頁切分、跨頁表格斷裂、章節結構丟失」的痛點。** 舊方法：逐頁解析再拼接，跨頁延續的表格、重複表頭、章節層級與前後引用全部靠後處理硬湊；通用大模型則在百頁規模直接被上下文與 KV 顯存拖垮。甜點區：整本書籍、學術論文集、財務年報、法務卷宗、掃描檔案館的端到端結構化解析（文字、公式、表格、閱讀順序、標題層級一次輸出），極度適合**企業 RAG 知識庫的巨型文件清洗管線**與**高併發文件解析服務**。推論支援 Transformers（快速測試）與 SGLang（官方建議的 serving 路線，頁窗口排程每窗 10 頁）。
  * **量化基準（皆百度官方自報，尚未有獨立複現）**：MPDocBench（公開基準，433 份文件、3,246 頁）84.6 分，次名 Qwen3.8-Max 78.3；MarathonDocBench（百頁基準，100 份 100–300 頁文件、共 18,000 頁，百度隨模型一併釋出）77.1 分，次名 Kimi-K3 33.7、Gemini-3.8-Flash 28.6、Qwen3.8-Max 22.9。分項（MPDocBench／MarathonDocBench）：文字 94.8／89.6、公式 89.4／87.9、閱讀順序 92.3／85.3、表格 87.8／74.8、標題層級 60.1／48.2。100 頁設定下每步解碼加速：相對全注意力 7.0 倍、相對 v1 的 R-SWA 5.6 倍。
  * **資源**：[🐙 GitHub 官方開源](https://github.com/baidu/Unlimited-OCR) | [🤗 HF 模型卡](https://huggingface.co/baidu/Unlimited-OCR-2) | [📄 論文（Unlimited OCR Works，arXiv:2606.23050，v1 論文；v2 技術細節以模型卡為準）](https://arxiv.org/abs/2606.23050)
  * **查證狀態**：參數量 3B 級與 MIT 授權來自次級報導彙整，官方模型卡本次查驗段落未明示參數量。對手分數皆出自百度自家榜單圖表，且百頁測試的對手落差可能混雜「解析品質」與「輸入處理（頁數上限、上下文處理）」兩種因素；前代 v1 在 MarathonDocBench 榜單上的 0.0 並非實測分數，而是 v1 僅支援最多 40 頁、未被納入評測的排除標記，不可解讀為 v1 得零分。SR-SWA 為有損摘要，極遠距離的細節（如第 3 頁註腳影響第 190 頁判讀）仍可能遺失；SGLang 小窗口也會削弱跨窗合併品質，官方建議 mem-fraction-static 取 0.7 而非 0.75 以保 32 併發以上穩定。

* **[Unlimited-OCR (無限 OCR)](https://github.com/baidu/Unlimited-OCR)** `[2026-06]` 🔥 `[長文件解析]` `[R-SWA注意力]` `[恆定顯存]` `[端到端SOTA]`
  * **核心優勢**：**打破長文件 OCR 記憶體暴增與降速死局，首創「恆定 KV Cache」的近無限解析黑科技！** 百度團隊針對傳統端到端大模型 (如 DeepSeek-OCR) 處理長文時效能斷崖式下跌的問題，受人類「邊看邊抄」的軟遺忘機制啟發，創新提出 R-SWA (參考滑動窗口注意力)。將解碼器切分為「全局可見的視覺參考段」與「固定寬度 (n=128) 的文字滑動窗口」。這讓模型在輸出超過 6000+ tokens 時，吞吐量依然穩如泰山 (7848 TPS)，並在 OmniDocBench v1.6 權威基準強勢奪下端到端 SOTA。
  * **解決痛點 / 推薦場景**：**完美解決了企業在進行「數十頁學術論文、厚重說明書、財務年報或書籍數位化」時，因顯存無限膨脹導致系統崩潰或推論極度緩慢的致命痛點。** 徹底終結過去必須「逐頁切分、反覆重置模型狀態」的工程補丁。極度適合用於**構建大模型 RAG 企業級巨型文檔清洗管線**、**自動化圖書掃描建檔**，以及對推論成本與 TPS 吞吐量要求極嚴苛的**高併發文檔解析雲端服務**。
  * **資源**：[🐙 GitHub 官方開源](https://github.com/baidu/Unlimited-OCR) | [📄 官方論文 (arXiv:2606.23050)](https://arxiv.org/abs/2606.23050)

* **[Chandra OCR 2](https://github.com/datalab-to/chandra)** `[2026-04-16]` 🔥
    * **[Chandra OCR](https://github.com/datalab-to/chandra)** `[2025-10-21]`：標榜超越 DeepSeek-OCR 的革命性突破，支援本地部署。[📝 真實評測](https://zhuanlan.zhihu.com/p/1969019468937144099)
    * **核心優勢**：**擊敗 GPT-4o 與 DeepSeek-OCR 的開源 SOTA 黑馬！** 僅 4B 參數卻具備頂級的「版面感知 (Layout-Aware)」能力。它不僅是提取純文字，而是像人類閱讀一樣理解文檔結構，能精準識別跨頁表格、手寫表單（含核取方塊）與複雜的 LaTeX 數學公式，並直接輸出支援渲染的 Markdown 或 HTML。
    * **解決痛點 / 推薦場景**：**徹底解決傳統 OCR「只認字、不認排版」導致資料破碎的致命痛點。** 原生支援 vLLM 容器化高速批量推論與超過 90 種語言。非常適合用作建構企業 RAG 知識庫的前處理引擎，或是科研論文數位化、歷史手稿與法務合約的自動化解析。
    * **資源**：[🐙 GitHub](https://github.com/datalab-to/chandra) | [🤗 HuggingFace](https://huggingface.co/datalab-to/chandra) | [🌐 官方線上 Playground](https://www.datalab.to/playground)

* **[Qianfan-OCR](https://github.com/baidubce/Qianfan-VL)** `[2026-03-25]` 🔥
  * **核心優勢**：**4B 參數達成「端對端文檔智慧」新標竿，KIE 任務表現超越 Gemini-3.1 Pro。** 百度千帆團隊推出的統一模型，不再需要傳統的偵測與識別分離流程。其核心 **Layout-as-Thought** 機制讓模型在解析文字前先進行佈局推理，大幅提升了對非結構化文檔的理解精度。
  * **解決痛點 / 推薦場景**：**完美解決了傳統 OCR 在處理複雜嵌套表格、多欄排版時「順序錯亂」與「關聯丟失」的問題。** 在 OmniDocBench 等多項權威基準測試中登頂，是目前兼顧「解析精度」與「推論效率」的工業級文檔處理首選。
  * **資源**：[🐙 GitHub](https://github.com/baidubce/Qianfan-VL) | [📄 論文](https://www.google.com/search?q=https://arxiv.org/abs/2603.XXXXX) (待正式釋出) | [📝 官方技術解析](https://www.google.com/search?q=https://cloud.baidu.com/article/qianfan-ocr-unified-model)

* **[DeepSeek-OCR 2](https://github.com/deepseek-ai/DeepSeek-OCR-2/)** `[2026-01-27]` 🔥
  * **核心優勢**：專精複雜場景的高精度文字辨識。能完美應對手寫、模糊與多語系發票，是企業自動化財報系統的高性價比底座。[📝 公眾號解讀](https://mp.weixin.qq.com/s/DOm_hg6DWA_OjcsLuUQ9Hw)

* **[HunyuanOCR](https://github.com/Tencent-Hunyuan/HunyuanOCR)** `[2025-11-30]`：騰訊混元釋出的 1B 級全能模型。

* **[PP-OCRv6 (PaddleOCR 第六代)](https://github.com/PaddlePaddle/PaddleOCR)** `[2026-06]` 🔥
  * **核心優勢**：**1.5M 極限輕量至 34.5M 伺服器級全算力覆蓋，在結構化文字檢測與複雜場景精度上全面碾壓百億參數 VLM！** 首度推出 Tiny / Small / Medium 三檔模型，文字檢測與識別精度較前代呈現「代際躍升」（分別提升 4.9% 與 5.1%）。Medium 版本在 Intel Xeon CPU 結合 OpenVINO 最佳化下端到端推理僅需 1.4 秒（提速 5.2 倍），而 Tiny 版本在純前端瀏覽器單圖推理更可極限壓低至 97ms 級別。
  * **解決痛點 / 推薦場景**：**完美解決了大型多模態模型 (VLM) 推理昂貴、幻覺漏字，以及傳統 OCR 在「極端邊緣設備」與「特殊工業場景（如 PCB 電路板、數碼管、點陣字元、CAD 圖紙）」辨識率低落的致命痛點。** 面對複雜的繁體中文混排、古籍、模糊與傾斜文本也能展現極高魯棒性。是企業打造**高併發伺服器文檔解析**、**IoT 邊緣運算設備**與**純網頁端文字辨識 (Web OCR)** 的工業級開源霸主。

* **[PaddleOCR-VL-1.6 (生成式文件解析開源霸主)](https://github.com/PaddlePaddle/PaddleOCR)** `[2026-05-28]` 🔥
  * **核心優勢**：**打破傳統 OCR 僅能「認字」的極限，以 0.9B 極輕量 VLM 刷新 OmniDocBench 96.3% 新 SOTA，實現全頁面結構化解析！** 捨棄傳統切割拼湊，採用「版面分析 (Layout Analysis) ＋ 視覺語言模型 (VLM)」雙階段架構。不僅能精準捕捉文字，更能完美還原複雜表格、數學公式 (LaTeX)、圖表數據與生僻古籍，並直接輸出高質量的結構化 Markdown 或 JSON，且完全相容舊版架構實現零成本替換。
  * **解決痛點 / 推薦場景**：**完美解決了企業在建置 RAG 知識庫時，面對「掃描檔、雙欄合約、財報圖表導致語意斷裂與表格錯亂」的致命痛點。** 由於其極低的硬體門檻與強大的離線解析能力，極度推薦用於打造**企業級私有化 RAG 前處理管線**、**內網機密合約自動化審查**，以及**無網環境的高併發文檔數位化產線**，是資料不出門的最高 CP 值首選。
  * **資源**：[🐙 官方 GitHub](https://github.com/PaddlePaddle/PaddleOCR) | [🤗 模型權重 (HF)](https://huggingface.co/PaddlePaddle/PaddleOCR-VL-1.6) | [📦 一鍵本地 WebUI 部署](https://github.com/CHEN010325/paddleocr-vl-local)
  <br>`[RAG前處理]` `[完全離線部署]` `[版面分析]` `[開源霸主]`

* **[DianJin-OCR-R1](https://github.com/aliyun/qwen-dianjin)** `[2025-08-18]`：點金 OCR，專攻模糊蓋章與跨頁表格。

### 2. PDF 解析與 RAG 資料清洗神器
將複雜排版的文件完美轉換為適合大語言模型閱讀的 Markdown 格式。  

* **[MinerU 2.5-Pro](https://github.com/opendatalab/MinerU)** `[2026-04-16]` 🔥
  * **[MinerU](https://github.com/opendatalab/MinerU)** `[2025-02-05]`：**解決痛點**：將 PDF 完美轉換為乾淨 Markdown 的開源神器。高保真還原數學公式與程式碼區塊，是準備 LLM 訓練語料的必備清洗工具。
  * **核心優勢**：**1.2B 極小參數逆襲 235B 巨獸，RAG 資料清洗的終極殺器！** 上海 AI Lab 重磅升級，憑藉極致的數據工程（四步協同質量飛輪），在 OmniDocBench 評測中擊敗千億級通用大模型。原生支援「跨頁表格自動合併」、「截斷段落接續」與「表格內圖像檢測」。
  * **解決痛點 / 推薦場景**：**徹底解決複雜 PDF (如雙欄論文、密集數學公式、嵌套表格) 轉換 Markdown 時的結構破碎問題。** 不需龐大算力即可精準還原版面邏輯，是企業建置 RAG 私有知識庫、大模型預訓練語料準備絕對不可或缺的高保真清洗神器。
  * **資源**：[🐙 GitHub](https://github.com/opendatalab/MinerU) | [📄 論文](https://arxiv.org/abs/2604.04771) | [📊 評測基準](https://github.com/opendatalab/OmniDocBench)

* **[PDFMathTranslate](https://github.com/PDFMathTranslate/PDFMathTranslate)** `[2025-11-12]` 🔥
  * **核心優勢**：**學術界頂會 EMNLP 2025 認證，地表首款完美保留排版、公式與圖表的 PDF 雙語翻譯大腦！** 採用先進的 `DocLayout-YOLO` 視覺模型進行版面佈局解析，徹底打破傳統 PDF 翻譯工具將公式文字化、導致排版盡毀的黑盒限制。它能精準「解剖」論文結構，完美復刻 LaTeX 數學公式、複雜嵌套表格與文獻引用，並原生對接 OpenAI、DeepL、Google 乃至本地部署的 Ollama 等多元 LLM 推理引擎。全球累積下載量已突破 22 萬次。
  * **解決痛點 / 推薦場景**：**完美解決了科研人員與開發者閱讀 STEM (理工科) 論文時公式錯亂、圖表移位的致命痛點。** 內建五大靈活接入模式（WebUI、CLI 腳本、Docker 隔離部署、MCP 智能體插件以及 Zotero 學術工作流一鍵右鍵翻譯），是企業打造**高保真學術文獻 RAG 知識庫前處理**、**學術團隊極速無障礙文獻調研**的工業級無損知識遷移神作。
  * **資源**：[官方主倉庫 🐙 GitHub](https://github.com/PDFMathTranslate/PDFMathTranslate) | [次世代實驗分支 🐙 GitHub-next](https://github.com/PDFMathTranslate/PDFMathTranslate-next) | [📄 EMNLP 論文](https://aclanthology.org/2025.emnlp-demos.71/) | [📝 arXiv 預印本](https://arxiv.org/abs/2507.03009)


* **[OCRFlux](https://github.com/chatdoc-com/OCRFlux)** `[2025-06-16]`
  * **解決痛點**：專治「反人類排版」的 PDF 解析救星！精準還原雙欄排版與跨頁表格，非常適合建立企業私有知識庫。

* **[markitdown](https://github.com/microsoft/markitdown)** `[2024-12-15]`：微軟官方開源的文件轉換工具。

* **[OmniParser](https://github.com/AlibabaResearch/AdvancedLiterateMachinery/tree/main/OCR/OmniParser)** `[2024-10-29]`：Alibaba 出品，通用文檔複雜場景抽取。

* **[olmocr](https://github.com/allenai/olmocr)** `[2025-03-03]`：支援本地部署精準提取 PDF。

### 3. 輕量化與傳統開源 OCR 生態

* **[Stirling-PDF (全能隱私安全 PDF 處理基礎設施)](https://github.com/Stirling-Tools/Stirling-PDF)** `[持續更新]` 🔥
  * **核心優勢**：**地表最強 100% 本地私有化 PDF 處理神兵利器，橫掃 50+ 種專業編輯與高精度 OCR 功能！** 在 GitHub 狂攬超過 63K Stars，這款基於 Java 的硬核開源專案，讓使用者能透過美觀的網頁介面完全離線操作。它徹底終結了敏感公文或商業機密必須上傳至公有雲轉換的資安洩漏風險，將商業級 PDF 編輯室完美封裝至本地端。
  * **解決痛點 / 推薦場景**：**完美解決了政府機關、金融合規與技術團隊處理機密合約、財務報表時的資料隱私痛點，是終結昂貴商業授權（如 Adobe Acrobat）的終極平替神作。** 原生整合強大的 **OCR 光學字元辨識**，能將沉悶的掃描檔秒變可搜尋、可編輯的乾淨文本。支援大批量 PDF 與 Word、Excel、Markdown、網頁及圖片的雙向無損轉換。極度適合用於**企業內部高度機密檔案處置**、**跨平台自動化財稅發票審計**，以及**大模型 RAG 知識庫前處理的資料去隱私與清洗管線**。
  * **資源**：[🐙 GitHub 官方開源](https://github.com/Stirling-Tools/Stirling-PDF) | [🌐 官方網站](https://www.stirlingpdf.com) | [📦 Docker Hub 鏡像](https://hub.docker.com/r/stirlingpdf/stirling-pdf)

* **[Falcon OCR](https://github.com/tiiuae/falcon-perception)** `[2026-04-01]` 🔥
  * **核心優勢**：**0.3B 極致輕量，效能吊打 10 倍大模型。** 採用與 Falcon Perception 相同的早融合單棧架構專為 OCR 訓練。表格識別準確率達 90.3%，OmniDocBench 總體得分與 DeepSeek OCR v2 等百億參數巨獸不相上下。
  * **解決痛點 / 推薦場景**：**打破高併發文件解析的吞吐量瓶頸。** 在 vLLM 環境下單卡 A100 吞吐量高達驚人的 5825 tok/s。更原生提供 MLX 支援，開發者可直接在 MacBook 上流暢部署，是本地端極速 OCR 的「殺手級」引擎。
  * **資源**：[🐙 GitHub](https://github.com/tiiuae/falcon-perception) | [📄 論文](https://arxiv.org/abs/2603.27365)

* **[OpenDoc-0.1B](https://github.com/Topdu/OpenOCR)** `[2026-01-28]` / **[OpenOCR](https://github.com/Topdu/OpenOCR)** `[2025-03-05]`：極度輕量化的開源 OCR 專案。

* **[dots.ocr](https://huggingface.co/rednote-hilab/dots.ocr)** `[2025-07-30]`：本地部署的 1.7B 超強 OCR。

* **[MonkeyOCR](https://deepwiki.com/Yuliang-Liu/MonkeyOCR)** `[2025-06-05]`：猴子家族的文檔辨識專案。

* **[PP-DocBee](https://github.com/PaddlePaddle/PaddleMIX/tree/develop/deploy/ppdocbee)** `[2025-03-05]`：百度文檔影像理解模型。

* **[GOT-OCR-2.0](https://mp.weixin.qq.com/s/rQL-Q0TGhT6e8Ti4zZalrg)** `[2024-09-11]`：宣告 OCR 2.0 時代來臨的代表作。

* **[RapidOCR](https://github.com/RapidAI/RapidOCR/blob/main/docs/README_zh.md)**：跨平台、高效率的實用 OCR 部署方案。

* **[TableStructureRec](https://github.com/RapidAI/TableStructureRec)**：專門對付複雜表格結構的辨識推理庫。

---

## Diffusion Model
**🎨 Diffusion Model (擴散模型與影像生成)**

> **擴散模型將生成式影像的控制精度提升至像素級別。** 透過 ControlNet 條件注入，Stable Diffusion 3 可以在 20 步內生成符合特定骨架或深度的 4K 圖像，將電商與遊戲資產的設計週期從數週壓縮至 3 小時內。擴散模型已經從單純的「文字生圖」，進化到「長影片生成」、「精準控制」與「一體化生成」。以下精選 2025-2026 年最具影響力的開源專案：

### 1. 影片生成大模型 (Video Generation)
突破硬體極限與時長限制，帶來電影級的視覺理解。

<a id="upd-magi-2-weights"></a>
* **[MAGI-2 開放權重 (Sand AI 482B 音視訊生成模型，畫面與聲音同一趟生成，非商用授權)](https://huggingface.co/sand-ai/MAGI-2)** `[2026-12-28]` `[開放權重]` `[影片生成]` `[音視訊]` `[MoE]`
  * **核心優勢**：**Sand AI 於台北時間 12 月 28 日 23:57 前後在 Hugging Face 上架 MAGI-2 基礎模型權重，推論程式同步公開於 GitHub；482B 總參數、每 token 約啟用 27B 的 MoE 擴散 Transformer，在同一趟生成裡同時產出影片與同步聲音，不是先做無聲片再配音。**開放版可生成 540p／720p；11 月託管版宣稱的 1080p、30 秒規格未隨權重釋出。擴散 Transformer 本體約 965 GB，加上文字編碼器與 VAE 等組件，整包下載約 1.02 TB，官方明載需 8 張約 240 GB 顯存的 GPU，80 GB 與 141 GB 卡裝不下。
  * **解決痛點 / 推薦場景**：**解決了「影片生成與聲音生成分兩套管線、口型與環境聲對不齊」的痛點。**舊方法：先生成無聲影片，再用配音與音效模型後製，同步靠人工對齊。甜點區：有研究級 GPU 叢集、做原生音視訊生成研究或非商用創作實驗的團隊；一般企業自架評估先過授權與硬體兩關，兩關都比模型本身硬。
  * **量化基準**：模型卡未附獨立基準數字，承諾的技術報告尚未發布；目前可核對的是參數、檔案體積與硬體門檻，品質主張來自官方 11 月發布材料，尚未獨立複現。
  * **資源**：[Hugging Face 權重](https://huggingface.co/sand-ai/MAGI-2)、[授權全文](https://huggingface.co/sand-ai/MAGI-2/blob/main/LICENSE)、[GitHub 推論程式](https://github.com/SandAI-org/MAGI-2)
  * **查證狀態**：授權為 MAGI Model Community License Agreement v1.0，非商用免費；任何營利組織的使用（包含內部評估）與託管服務都須另簽書面授權，且不得用權重或輸出訓練、蒸餾其他模型，授權文件落款日期為 12 月 29 日、晚於權重上架一日。「開源」一詞與授權實質有落差，本條以授權全文為準。社群量化版已出現但非官方釋出，品質未驗證。

<a id="upd-vidu-s3"></a>
* **[Vidu S3 (生數科技：即時 1080p 影片模型家族、Avatar 口說互動角色加 Editing 即時影片編輯、權重已釋出)](https://huggingface.co/GensPI/Vidu-S3)** `[2026-12-07]` `[開源權重]` `[即時影片]` `[1080p]` `[Avatar]` `[影片編輯]` `[MoE]` `[自訂授權]`
  * **核心優勢**：**生數科技與清華大學的 Vidu S3：即時 1080p 影片模型家族，Avatar 讓角色邊說話邊動作、可中途下指令改動作，Editing 對直播或錄影即時改裝扮、道具與場景，兩款皆支援離線生成。** Avatar Pro 為 133B 總參數、24B 激活的 MoE，Editing Pro 為 125B 總參數、16B 激活的 MoE，另有 19B 與 12.8B 的 Mini 密集版；四款共用任務專屬 refiner (Avatar 13B、Editing 6B，皆 INT8) 與 LightVAE 解碼器；權重以 W4A8／INT8 量化版釋出，論文與推論程式碼同步公開。
  * **解決痛點 / 推薦場景**：**解決了「即時互動影片要不是閉源 API、就是離線批次生成」的痛點。** 舊方法：閉源 API 延遲與資料外送兩頭燒；離線批次生成改一個地方整段重算，互動場景用不上。甜點區：虛擬主播與口播直播、即時換裝與場景編輯、想在本地跑即時互動影片的團隊；離線 CLI 也能用同一套權重做批次生成。
  * **量化基準**：本次釋出未附公開量化評測對照表 (官方未公布基準分數，引用時不可自行補上)。規模數字：Avatar Pro 133B 總／24B 激活、Editing Pro 125B 總／16B 激活、Avatar Mini 19B、Editing Mini 12.8B；Studio 即時串流 1080p (官方稱多張消費級 GPU 可跑)。
  * **資源**：[🤗 HF 模型卡 (GensPI/Vidu-S3)](https://huggingface.co/GensPI/Vidu-S3) | [📄 arXiv 論文 (2612.05429)](https://arxiv.org/abs/2612.05429) | [🐙 GitHub 推論程式碼 (shengshu-ai/Vidu-S3)](https://github.com/shengshu-ai/Vidu-S3)
  * **查證狀態**：權重於台北 12 月 7 日 21:28 前後上架 (HF 倉庫最後修改戳記 2026-12-07T13:28:11Z)；12 月 8 日班次因連結回 401／404 未能驗證而未收，本日補登。授權務必先讀：論文寫 CC BY 4.0，但實際釋出授權為 Vidu S3 Community Model License Agreement，排除地區含美國、歐盟、英國、韓國，台灣不在排除名單內；年營收逾 100 萬美元的相關產品商用須另行取得書面授權；產出不得用於訓練其他模型。釋出範圍：僅 Avatar 與 Editing 兩款，S3-Game 未釋出；下載權重須登入 HF 帳號並接受 T5Gemma 使用條款。授權文件日期為 2026 年 12 月 6 日。

* **[LongCat-Video-Avatar-1.6 (美團 LongCat：音訊驅動數位人影片、單支超過 10 分鐘、MIT 開源權重)](https://huggingface.co/meituan-longcat/LongCat-Video-Avatar-1.6)** `[2026-11-15]` 🔥 `[開源權重]` `[音訊驅動]` `[數位人]` `[長影片]` `[MIT]`
  * **核心優勢**：**一張照片加一段聲音，就能生出嘴型對得上、超過 10 分鐘不走樣的說話影片，而且權重 MIT 開源、商用免費。** 相較 1.5 版：嘴部動作更自然穩定 (減少誇張嘴型、過紅唇色與嘴部時序不穩)、臉部與身體動作更協調、長影片視覺一致性更好；自迴歸續寫的誤差累積獲得抑制，單支影片可穩定超過 10 分鐘；端到端推論管線與執行皆加速。架構與 1.5 相同底座，配兩個任務專用 LoRA：DMD (loraA) 與 OPSD (loraB)，可混用 (--mix_steps／--mix_alpha，預設前 4 步用 DMD、後 4 步用 OPSD)；另附可選的權重 INT8 DiT (--use_int8) 與 FP8 選項；FlashAttention-2 預設開啟，Hopper 卡可改用 FlashAttention-3 或 xformers；支援單人與多人音訊驅動，語音轉影片、語音加圖片轉影片、影片續寫三種模式。
  * **量化基準 (皆官方公布的人類偏好評比，尚未獨立複現)**：六系統全配對人類偏好 Arena，共 33,051 張有效票、15 組配對；Bradley–Terry Elo 1,068.1，排名第二，僅次於 OmniHuman-2.0，勝過 LongCat-Video-Avatar 1.5、HeyGen、OmniHuman-1.5 與 Kling Avatar 2.0。
  * **解決痛點 / 推薦場景**：**解決了「開源數位人影片只能做短片段，嘴型一久就崩、想商用還得付 API 費」的痛點。** 舊方法：閉源數位人服務 (HeyGen、Kling Avatar) 按量計費、無法本地部署；開源方案多半只穩幾十秒，長片誤差累積、身份與畫質逐段走樣。甜點區：虛擬主播與口播影片、教學與行銷短片的本地批量生成、想自己架設數位人服務而不被 API 綁住的團隊。先提醒：模型卡明載未針對所有下游應用完整評估，敏感或高風險場景部署前須自行評估安全與合規；參數規模模型卡未明載。
  * **資源**：[🤗 HF 模型卡 meituan-longcat/LongCat-Video-Avatar-1.6 (MIT)](https://huggingface.co/meituan-longcat/LongCat-Video-Avatar-1.6) | [🐙 GitHub 官方開源 LongCat-Video](https://github.com/meituan-longcat/LongCat-Video) | [📰 發布報導 (aigc.news)](http://aigc.news/events/meituan-longcat-released-longcat-video-avatar-1-6-on-hugging-face-2026-11-13-0ea35190/)
  * **查證狀態**：Elo 與排名皆為官方公布的人類偏好評比結果，尚未獨立複現；模型卡引用欄的 arXiv 編號為空，技術報告請以 GitHub 倉庫為準。

* **[NVIDIA Cosmos 3 (四款 16B 互動世界模型檢查點：自駕多鏡頭加光達、機器人雙臂模擬，OpenMDW1.1 開源權重)](https://huggingface.co/blog/nvidia/cosmos-interactive-world-simulation)** `[2026-11-06]` 🔥 `[開源權重]` `[世界模型]` `[互動模擬]` `[自駕]` `[具身智能]` `[OpenMDW1.1]`
  * **核心優勢**：**NVIDIA 第一次把「會動的世界」做成可下載的開源權重：四款 Cosmos 3 Nano 後訓練檢查點各 16B 可訓練參數，影像與幾何同步生成、還能隨動作即時演下去，自駕與機器人團隊不用再被封閉模擬器綁住。** 四款皆為 Cosmos 3 Nano 的後訓練版本，授權 OpenMDW1.1，商業與非商業使用皆在其條款下允許。Transfer-Auto 為離線雙向模型，生成最多 11 個鏡頭視角 (含魚眼) 的同步影片，支援 RGB 與光達聯合生成，以每鏡頭的世界場景地圖 (WSM) 控制場景結構與交通動態、文字提示控制外觀，可變換天氣、光線與時段。Sim-Auto 為 Transfer-Auto 的因果蒸餾串流版，數個去噪步驟即生成一小段同步影像與光達，靠生成歷史與更新後的駕駛控制支援快速串流與長程互動展開。Sim-Transfer 把物理模擬器的空間控制 (深度、分割、邊緣、模糊) 加文字提示轉成寫實 RGB 影像，物理與真實狀態留在模擬器。Sim-Bimanual 從機器人或相機動作預測下一段影像，支援 YAM 與 AgiBot 雙臂型態，可由策略或搖桿操作，控制序列共 59 個值 (訓練時補齊至 64)。架構為 Cosmos 3 的雙塔混合 Transformer (MoT)：文字處理塔與視覺生成塔以注意力連結，生成時以控制加歷史預測每段短片、去噪精煉壓縮後的影片表徵、時間因果注意力讀取歷史並遮住未來目標，每個潛在時間步代表四幀 RGB。訓練分四段：Stage 0 雙向適應、Stage 1 教師強制、Stage 2 一致性蒸餾 (學生只需四個去噪步驟)、Stage 3 自我強制 (以學生自己的生成歷史訓練，抑制誤差累積)。四款的後訓練配方皆公開，另附 agent skill 與 notebook 可直接照做；需求為 Linux、NVIDIA GPU、Docker 與 NVIDIA Container Toolkit，官方發布的 vLLM-Omni 設定在一張 GB200 上測試通過 (非最低規格)。
  * **解決痛點 / 推薦場景**：**解決了「自駕與機器人模擬長期卡在封閉系統：影像與光達對不上、離線生成無法閉迴路互動、換感測器配置就得重頭來」的痛點。** 舊方法：專有模擬器或單一視角生成模型，外觀與幾何各說各話，策略學到的行為搬到真實感測器就失真；離線批次生成也無法讓策略邊看邊動。甜點區：需要同步多鏡頭加光達合成資料的自駕團隊、要以生成影像當觀測做閉迴路策略訓練的機器人團隊，以及想在自家感測器配置上後訓練世界模型的實驗室 (官方路徑：先適應 Transfer-Auto，再蒸餾成 Sim-Auto)。不適合當成萬能模擬器替代品：官方明言仍需實測這些模型能否可靠支撐策略學習與評測。
  * **量化基準 (官方未公布基準表)**：本次發布沒有公開的量化評測對照表，官方部落格明言後續工作是量測模型在何處能忠實支撐策略學習與評測、理解其限制並改進；引用時不可自行補上未公布的分數。
  * **資源**：[🤗 HF 官方部落格 (四款檢查點總覽)](https://huggingface.co/blog/nvidia/cosmos-interactive-world-simulation) | [🤗 HF 模型合集 Cosmos3-Examples](https://huggingface.co/collections/nvidia/cosmos3-examples) | [📄 技術報告 (NVIDIA，部落格連結)](https://research.nvidia.com/labs/cosmos-lab/cosmos-simulation/technical-report.pdf) | [🤗 HF 模型卡 Transfer-Auto](https://huggingface.co/nvidia/Cosmos3-Nano-Transfer-Auto) | [🤗 HF 模型卡 Sim-Auto](https://huggingface.co/nvidia/Cosmos3-Nano-Sim-Auto) | [🤗 HF 模型卡 Sim-Transfer](https://huggingface.co/nvidia/Cosmos3-Nano-Sim-Transfer) | [🤗 HF 模型卡 Sim-Bimanual](https://huggingface.co/nvidia/Cosmos3-Nano-Sim-Bimanual)
  * **查證狀態**：範圍務必分清：這是 Cosmos 3 Nano 的四款後訓練檢查點，不是 Cosmos 3 家族首次開源 (Nano 16B 與 Super 64B 基底先前已發布)，不可寫成家族首發。授權為 OpenMDW1.1，條款細節以授權全文為準；次級整理稱下載前須先在 HF 接受授權，本次未親驗。所有能力描述皆為官方部落格說法，尚無獨立評測。

* **[Gemini Omni 1.2 Flash (Google：影片生成與編輯模型首度 GA，單片 15 秒、降價三成)](https://blog.google/innovation-and-ai/technology/developers-tools/introducing-gemini-omni-1-2-flash/)** `[2026-11-05]` 🔥 `[閉源API]` `[影片生成]` `[GA]` `[對話式編輯]` `[原生音訊]` `[SynthID]`
  * **核心優勢**：**Google 影片生成與編輯模型家族第一個正式版：單片原生 15 秒（1.1 的 10 秒）、整段對話式編輯、720p 每秒 0.07 美元、比 1.1 便宜三成。** 2026 年 11 月 5 日正式上線（GA），走 Gemini API 與 Gemini for business，模型 id 為 `gemini-omni-1.2-flash`，跑在有狀態的 Interactions API（每次生成回傳 interaction id，後續呼叫可接續），而非一般 `generateContent`。單片長度 3 至 15 秒、以 1 秒為單位任選；對話式編輯可整段修改（換產品或背景、調光線與天氣、換長寬比與鏡頭角度），另支援首尾關鍵幀插值、片段延伸、4K 升頻；Google 稱首尾一致性、唇形同步與多講者表現皆提升，音訊為原生生成。價目：720p 每秒 0.07 美元；影片輸出每百萬 token 12 美元（1.1 為 17.50 美元），720p 以每秒 5,792 token 計。輸出帶不可見的 SynthID 浮水印，並支援 C2PA 內容憑證。適用通路：Gemini API（付費層）、AI Studio、Cloud 控制台、Flow、Vids、Gemini 應用程式與 Ads，生產用量可走 Provisioned Throughput。
  * **解決痛點 / 推薦場景**：**解決了「AI 影片改一個地方就要整段重算：換背景、調光線、改鏡頭都得重新生成，成本與等待時間隨修改次數暴漲」的痛點。** 舊方法：一次生成、整段重算，或剪接軟體人工修補，15 秒以上的連貫短片很難一次到位。甜點區：產品短片與社群廣告（15 秒剛好一段完整口播）、需要多輪微調的影片編輯、要以對話逐步修到滿意的團隊。不適合當完整剪輯工具：沒有時間軸、字幕燒錄、排程等剪輯層功能；免費層不可用，音訊參考功能另有 allowlist 限制。
  * **量化基準 (Google 未公布基準數據)**：本次發布沒有公開的量化評測對照表，所有品質宣稱（一致性、唇形同步、相機控制）皆為 Google 官方說法，引用時不可自行補上未公布的分數，建議實測後再採用。價格數字以官方價目頁為準：720p 每秒 0.07 美元、影片輸出每百萬 token 12 美元。
  * **資源**：[🌐 Google 官方部落格 (Gemini Omni 1.2 Flash: 15-second video and lower pricing)](https://blog.google/innovation-and-ai/technology/developers-tools/introducing-gemini-omni-1-2-flash/) | [📝 實作與成本整理 (Dev.to)](https://dev.to/zforzain2000/gemini-omni-12-flash-in-nextjs-the-setup-and-the-real-cost-per-clip-kj5) | [📝 規格與上限整理 (Apidog)](https://apidog.com/blog/what-is-gemini-omni-1-2-flash/)
  * **查證狀態**：銜接時程：2026 年 12 月 3 日起，打到 `gemini-omni-1.1-flash` 的請求自動轉到 1.2、按 1.2 價目計費；12 月 5 日起，Flow 內的 Veo 3.1 Fast、Veo 3.1 Quality 與 Omni Flash 1.1 退役。範圍務必分清：這是影片生成與編輯模型，不是通用語言模型；15 秒、對話編輯與降價為本次 GA 的三項主軸，1.1 為預覽、1.2 為家族首個 GA。所有品質宣稱皆為廠商說法，尚未有獨立評測。

* **[SANA (NVIDIA 全端高效擴散生成生態系)](https://github.com/NVlabs/Sana)** `[2026-05]` 🔥
  * **核心優勢**：**徹底終結擴散模型算力霸權，以「線性注意力」與「32倍極致壓縮 (DC-AE)」重塑文生圖與世界模型的開源神作！** NVIDIA 聯合 MIT 與清華團隊重磅開源的 Apache 2.0 工具鏈。其基礎版僅需 0.6B 參數即可在不到 1 秒內產出極高畫質圖像，吞吐速度強勢輾壓 12B 的 Flux 達百倍；最新的 SANA-WM (世界模型) 更突破性地支援 720p、長達 1 分鐘且具備 6-DoF 相機精準控制的影片生成。全系列模型均可在 8GB~16GB 消費級顯卡上流暢運行。
  * **解決痛點 / 推薦場景**：**完美解決了傳統 DiT 模型「解析度/影片長度增加導致顯存 O(N²) 暴力膨脹」，以及「強化學習對齊訓練成本過高」的致命痛點。** 提供涵蓋極速 0.1 秒推理 (SANA-Sprint)、長影片生成 (LongSANA) 到低精度強化學習後訓練 (Sol-RL) 的全棧工具。極度推薦企業用於打造**即時互動設計畫布 (Real-time Canvas)**、**具身智能 (Embodied AI) 虛擬模擬環境**，以及需要極低算力門檻的**邊緣運算 (Edge AI) 視覺生成服務**。
  * **資源**：[🐙 GitHub 官方開源](https://github.com/NVlabs/Sana) | [🌐 官方線上 Demo](https://nv-sana.mit.edu/) | [🤗 Hugging Face 模型集](https://huggingface.co/collections/Efficient-Large-Model/sana)
  <br>`[線性擴散模型]` `[世界模型]` `[極低顯存門檻]` `[實時影片生成]`

* **[SVOR (Stable Video Object Removal)](https://github.com/xiaomi-research/svor)** `[2026-03]` 🔥 `[影片物件消除]` `[物理感知]` `[高容錯]`
  * **核心優勢**：**CVPR 2026 物理感知視頻實例消除挑戰賽冠軍神作，徹底終結影片消除的「陰影殘留」與「閃爍抖動」！** 由小米大模型應用團隊研發，首創 MUSE (窗口化聯合策略) 與 DA-Seg (去噪感知分割) 模組。透過時間窗口內的多影格聯合分析，即使輸入的 AI 識別遮罩有缺陷，也能穩定追蹤高速動態物件並智能修補邊界。
  * **解決痛點 / 推薦場景**：**完美解決了真實世界影片後製中，物件移除後容易「跟丟導致閃爍」與「殘留反光物理陰影」的致命痛點。** 搭配課程式兩階段訓練（真實背景自監督預訓練＋合成數據精調），極大幅度提升了跨場景的適應力。是打造**高質量影視特效擦除**、**短影音自動去浮水印/路人**，以及推動**智慧影片編輯工具商用落地**的工業級開源首選。
  * **資源**：[🐙 GitHub](https://github.com/xiaomi-research/svor) | [📄 論文](https://arxiv.org/abs/2603.09283) | [⚡ Skill 快速調用](https://clawhub.ai/wangfei1204/mi-visionforge-svor) | [🏆 挑戰賽榜單](https://docs.google.com/spreadsheets/d/18qfBQesVNpHadUP_cdL6T8hPGH_cXrnJ94Z5H-zuibs)

* **[Wan-Video (萬相)](https://github.com/Wan-Video/Wan2.1)** `[2025-02-25]`
  * **核心優勢**：阿里萬相大模型開源，主打全模態、全尺寸的高解析度影片生成。[📝 媒體報導](https://finance.sina.com.cn/jjxw/2025-02-26/doc-inemukxr9127437.shtml)

* **[SkyReels V2](https://github.com/SkyworkAI/SkyReels-V2)** `[2025-04-22]`：全球首個無限時長影片生成模型，具備電影級的場景理解能力。

* **[MAGI-1](https://github.com/SandAI-org/Magi-1)** `[2025-04-22]`：Sand AI 推出的全球首個自回歸影片生成大模型。

* **[Phantom](https://github.com/Phantom-video/Phantom)** `[2025-04-24]`：字節跳動開源。極度友善的硬體門檻，僅需 10G 顯存即可生成 1280x720 高清影片。

* **[Index-AniSora](https://deepwiki.com/bilibili/Index-anisora)** `[2025-05-19]`：B 站開源的 SOTA 動畫影片生成模型，二次元風格特化。

* **[Nemotron-Labs-Image-30B-A3B (NVIDIA：30B 自回歸生圖模型、每 token 只激活 3B、VisualCreation 的光柵引擎、權重已上 HF)](https://huggingface.co/nvidia/Nemotron-Labs-Image-30B-A3B)** `[2026-11-25]` `[開源權重]` `[圖像生成]` `[自回歸]` `[30B-A3B]` `[VisualCreation]` `[研究授權]`
  * **核心優勢**：**NVIDIA 釋出的自回歸圖像生成模型：30B 總參數、每 token 只激活 3B，以 Nemotron-H 混合架構 (Mamba-2 狀態空間層加注意力) 從 Nemotron 3 Nano 初始化、經漸進式中段訓練與 GRPO 調校，是 VisualCreation (Pixel as Code) 框架的光柵成像引擎。** VisualCreation 不只生圖：同一個 agentic 框架還能產出網頁、簡報、文件、圖表與 SVG 這類可編輯的視覺成品，請求會分流到直接光柵生成、瀏覽器結構化生成或原生格式生成三條路徑。權重為 32 個 safetensors 分片、約 133GB，官方參考設定為 4 張 H100 80GB。
  * **解決痛點 / 推薦場景**：**解決了「擴散模型生出來的圖是死像素、要改只能重抽」的痛點。** 舊方法：文生圖給你一張成品圖，改字、改排版、改圖表數字都得重來；簡報與文件類視覺成品更難一次到位。甜點區：需要「圖加可編輯成品」的 agentic 視覺工作流、以及研究自回歸生圖架構的團隊。提醒：這次只釋出光柵圖像模型與圖像 tokenizer，撐起高分的 agent 協調層與 VisionCode 模型 (30B 與 120B) 都還沒釋出，官方只說待法律 clearance，完整框架目前無法端到端重現。
  * **量化基準 (皆 NVIDIA 官方公布，尚未獨立複現；跨家數字宜打折看)**：GenEval2：圖像模型單獨 31.71、加 Nemotron agents 52.56、加 GPT-6 agents 65.43；BizGenEval：完整 VisualCreation 系統 86.0、GPT Image 2 為 83.2 (注意：86.0 是含 agent 協調層的完整系統分數，不是已釋出權重的單獨分數，引用時不可寫成模型本身勝過 GPT Image 2)。架構：30B 總參數、3B 激活、Nemotron-H 混合架構、圖像 tokenizer 約 642M 參數。
  * **資源**：[🤗 HF 模型卡 (nvidia/Nemotron-Labs-Image-30B-A3B)](https://huggingface.co/nvidia/Nemotron-Labs-Image-30B-A3B) | [📄 技術報告 arXiv:2611.31358 (Nemotron-Labs-VisualCreation)](https://arxiv.org/abs/2611.31358)
  * **查證狀態**：授權注意：權重採 NVIDIA 自有授權、限非商業研究與評估用途，不是 Apache 2.0 或 MIT，商用前請先讀授權條款。所有基準皆 NVIDIA 自評，尚未獨立複現。

* **[MAI-Image-2](https://microsoft.ai/news/today-were-announcing-3-new-world-class-mai-models-available-in-foundry/)** `[2026-04-16]` 🔥
  * **核心優勢**：**重新定義「廣告級」影像生成，畫面內文字清晰度與光影質感超越 DALL-E 3。** Microsoft AI 專為設計師打造，精準捕捉自然膚色紋理與細膩光影。其最強大的亮點在於解決了生成式 AI 常見的「圖中文字扭曲」痛點，能直接產出可商用的排版設計。
  * **解決痛點 / 推薦場景**：**解決了設計師在生成海報或 UI 時，必須手動修正文字與光影不自然的繁瑣流程。** 榮登 Arena.ai 榜單前三，是電商廣告創作、專業平面設計與社交媒體視覺素材的工業級利器。
  * **資源**：[🌐 Microsoft MAI Playground](https://www.google.com/search?q=https://microsoft.ai/playground) | [📄 官方發布報告](https://microsoft.ai/news/today-were-announcing-3-new-world-class-mai-models-available-in-foundry/)

### 2. 極速生成與大一統架構 (Speed & Unified Models)

* **[Kandinsky ImageSR 2.0 (Kandinsky Lab：單一步驟 2 倍／4 倍超解析、同一組權重、MIT 開源、H100 上 1K 轉 4K 約 7.8 秒)](https://huggingface.co/kandinskylab/Kandinsky-ImageSR-2.0)** `[2026-11-24]` `[開源權重]` `[超解析]` `[圖像增強]` `[一步擴散]` `[MIT]` `[最高8K]`
  * **核心優勢**：**Kandinsky Lab 在 11 月 24 日推出的圖像超解析模型：建立在 Kandinsky 5 變換器上、約 4.5B 參數，以 Diffusers 套件發布，變換器與管線採 MIT 授權，單一步驟就能把圖片放大 2 倍或 4 倍。** 關鍵設計是「一組權重、兩種倍率」：同一套變換器權重同時服務 2 倍與 4 倍放大，不必各存一份檢查點；拿掉文字編碼器，改把零文字條件預先烘進權重，輸入只有圖片、不用寫提示詞；創造力刻度 0 到 8 可調（預設 4），控制補細節的程度。官方 H100 計時：1K 圖片放大 2 倍約 2.9 秒、放大 4 倍約 8.0 秒，2K 放大 4 倍約 7.8 秒；分塊處理可一路做到 8K（8192×8192），編譯後 4 倍放大峰值只需約 9.4GB 顯示記憶體。另有 1 倍原尺寸增強模式，可直接清理圖片不放大。Hugging Face 有免費試玩、ComfyUI 節點與 GGUF 量化版齊全。
  * **解決痛點 / 推薦場景**：**解決了「舊照片、舊素材要放大，閉源工具按張計費、開源工具又要多步擴散慢慢等」的痛點。** 舊方法：想把 1K 素材印成大圖或修復老照片，要嘛上傳到付費服務、圖片得出門，要嘛本地跑多步擴散模型，一張圖等上數十秒、還要調提示詞。甜點區：歷史照片數位化批次修復、行銷與印刷素材從 1K、2K 放大到 4K、8K、內容平台按需生成高解析縮圖與預覽；MIT 授權可直接嵌進自家後端。提醒：官方只公布計時數字，沒有公開畫質對照基準，放大品質與其他超解析模型的勝負未經驗證；本地部署以 NVIDIA GPU 為主，官方安裝流程是 PyTorch 加 CUDA，不是隨裝即用。
  * **量化基準 (皆 Kandinsky Lab 官方公布，尚未獨立複現)**：H100 80GB、BF16、PyTorch 2.13、CUDA 12.9 計時：1K（1024×1024）放大 2 倍約 2.86 秒、放大 4 倍約 7.96 秒；2K 放大 2 倍約 7.84 秒、放大 4 倍約 37.5 秒；編譯後 4 倍放大峰值約 9.35GB 顯示記憶體。架構：約 4.5B 參數（變換器加 VAE）、Kandinsky 5 變換器、Diffusers 0.41 以上、1024 像素分塊加邊緣感知混合、最高輸出 8192×8192。
  * **資源**：[🤗 HF 模型卡 (kandinskylab/Kandinsky-ImageSR-2.0)](https://huggingface.co/kandinskylab/Kandinsky-ImageSR-2.0) | [🐙 GitHub 管線 (kandinskylab/kandinsky-image-sr)](https://github.com/kandinskylab/kandinsky-image-sr) | [🤗 HF GGUF 版 (kandinskylab/Kandinsky-ImageSR-2.0-GGUF)](https://huggingface.co/kandinskylab/Kandinsky-ImageSR-2.0-GGUF) | [📰 ReadModel 報導 (2026-11-28)](https://readmodelmag.com/stories/kandinsky-imagesr-2-free-image-upscaler)
  * **查證狀態**：授權注意：變換器與管線為 MIT，但隨附的 VAE 來自 Black Forest Labs 的 FLUX.1-schnell、採 Apache 2.0，兩者授權不同，商用前請分開確認。畫質方面官方未提供與其他超解析模型的公開對照基準，本條目不引用畫質排名；社群訊號僅供參考：Hugging Face 約 148 個讚、GitHub 約 48 顆星（發布後數日內）。

* **[Ming-Image-0.2-Design (Ant Group inclusionAI：6B 設計專用文生圖、開源權重第一、複雜構圖與文字渲染、圖層拆到字元級)](https://huggingface.co/inclusionAI/Ming-Image-0.2-Design)** `[2026-11-26]` `[開源權重]` `[MIT]` `[文生圖]` `[設計]` `[6B]` `[AA-Image-T2I 1095]`
  * **核心優勢**：**螞蟻集團 InclusionAI 在 11 月 26 日開源的 6B 設計專用文生圖模型，MIT 授權，權重上架 Hugging Face 與 ModelScope：在 Artificial Analysis 的 AA-Image-T2I v2.1 榜上以 Elo 1,095 拿下開源權重第一、總榜第 24 名。** 強項是電商主圖、介面草稿與空間渲染這類設計工作：複雜構圖、光線與文字渲染都有進步；圖層拆解功能可把設計拆成獨立可編輯的透明圖層、細到單一字元，方便後續編輯與動畫；搭配自家的 Ling-3.2-flash，能把設計概念轉成可互動的網頁；另有 Design Skill 與 PPT 代理工作流，可把生成的頁面或投影片圖片還原成可編輯的 PowerPoint。
  * **解決痛點 / 推薦場景**：**解決了「開源生圖能生圖、卻生不出能直接用的設計稿」的痛點。** 舊方法：通用文生圖模型構圖一塌糊塗、文字常寫錯，設計師拿到圖還得重畫；或只能用閉源服務，成本與授權綁在別人手上。甜點區：電商主圖、活動視覺、UI 草稿與空間渲染，需要圖層可編輯、文字正確的設計產出。提醒：官方驗證配置是一張 80GB 顯存的 GPU，不是家用電腦能跑的體量；圖層拆解的 Layer 版下週才開源。
  * **量化基準 (皆 Artificial Analysis 榜單數據、模型卡引用)**：AA-Image-T2I v2.1：Elo 1,095 (95% 區間 1,083 至 1,107、4,936 個樣本)，開源權重第一、總榜第 24 名 (排名區間 23 至 25)，榜單日期 2026 年 11 月 25 日。預設輸出 2048×2048、12 步採樣、CFG 1.0、BF16 精度，支援 vLLM-Omni 部署。架構：6B 擴散 Transformer (DiT)。
  * **資源**：[🤗 HF 模型卡 (inclusionAI/Ming-Image-0.2-Design)](https://huggingface.co/inclusionAI/Ming-Image-0.2-Design) | [🐙 GitHub (inclusionAI/Ming-Image)](https://github.com/inclusionAI/Ming-Image) | [📰 AI.info 報導 (2026-11-26)](https://ai.info/news/inclusionai-ming-image-02-design-open-source)
  * **查證狀態**：榜單數據為 11 月 23 日的初步評測、11 月 25 日榜單快照，開源第一的說法以 Artificial Analysis 榜單為準，未經獨立複現。Layer 版 (Ming-Image-0.2-Design-Layer) 預計下週開源，本條目只收已開源的 Design 版。

* **[MiniMax H3-Image (MiniMax：單一權重文生圖加編輯、原生 4K 十秒內、社群授權限區)](https://www.minimax.io/blog/minimax-h3-image)** `[2026-11-10]` 🔥 `[開源權重]` `[文生圖]` `[圖像編輯]` `[4K]` `[16MP]` `[6步蒸餾]` `[社群授權]`
  * **核心優勢**：**MiniMax 把 H3 多模態家族的影像分支單獨釋出：同一套 33.1B 擴散 Transformer 權重同時做文生圖、參考圖生成與圖像編輯，最多吃 16 張參考圖，4K (4096×4096) 原生直出不用超分，官方稱 10 秒內完成、比主流方案快最高 5 倍。** 底座為 MiniMax H3 (7 月底發布的多模態模型、8 月初釋出權重)；後訓練在資料、強化學習、採樣步數壓縮、提示增強與部署最佳化全線改進，最終蒸餾至 6 個採樣步。輸出解析度 4096×4096 至 6272×2688，各長寬比皆約 16MP，API 上限 20MP。權重共 68.65GB (Transformer 12 個分片、文字編碼器 14 個分片、VAE)，部署支援 SGLang、vLLM-Omni、diffusers 與 ComfyUI；另可走 MiniMax API、MiniMax Code 與 Hailuo AI。官方稱標準模式比主流方案快 1.5–2 倍、高速模式快 3–4 倍，價格約為同級方案的 50%–70%；上線週 4K 以上生成另享 5 折 (至 11 月 17 日 16:00 UTC)。
  * **解決痛點 / 推薦場景**：**解決了「4K 生圖又慢又貴、還要靠超分接力；生成與編輯分屬不同模型、換工具就換權重；多參考圖編輯一致性差」的痛點。** 舊方法：1K 或 2K 生成後再超分到 4K，細節與速度雙輸；或生成、編輯各用一套模型，工作流與成本都翻倍。甜點區：要一次出可直接用的 4K 素材、又要同一套權重兼顧生成與多參考圖編輯的團隊，以及想在本地部署開源生圖基座的開發者。但授權是硬限制：MiniMax-H3-Image Community License 排除歐盟、英國、韓國與美國四地使用，年營收逾 100 萬美元或對第三方提供託管服務須另獲 MiniMax 事先書面授權 (次級整理)；台灣不在排除名單內，但商用前務必讀授權全文。透明背景不支援 (官方 API 文件)。
  * **量化基準 (官方未公布基準數據)**：本次發布沒有公開的量化評測對照表，Artificial Analysis 影像榜截至 11 月 11 日亦無本模型紀錄；「開源模型中最強提示遵循」為 MiniMax 自稱，未經獨立驗證。速度數字為官方說法 (託管服務實測，非本地 GPU 時間)，引用時不可自行補上未公布的分數，建議實測後再採用。API 價目 (次級整理)：每張圖定價 0.06879 美元，上線週 5 折為 0.03439 美元，僅適用 1,660 萬畫素以上輸出。
  * **資源**：[🌐 MiniMax 官方部落格 (MiniMax H3-Image: Bringing 4K Image Generation into the 10-Second Era)](https://www.minimax.io/blog/minimax-h3-image) | [🤗 HF 權重倉庫 (MiniMaxAI/MiniMax-H3-Image，社群授權)](https://huggingface.co/MiniMaxAI/MiniMax-H3-Image) | [📰 PANews 報導 (2026-11-10)](https://www.panews.io/articles/01a1c625-9021-743f-960d-733355662823) | [📝 深度對照：H3-Image vs Seedream 5.5 (OrcaRouter)](https://www.orcarouter.ai/blog/minimax-h3-image-vs-seedream-5-5)
  * **查證狀態**：速度口徑務必分清：部落格寫 4K 10 秒內、官方 X 貼文寫 10–20 秒，取部落格為準並標示差異。文字編碼器：HF 倉庫含 14 個分片；次級整理稱借用 Qwen3-VL-32B，未經模型卡逐字核實。次級分析稱本模型為 H3 去除音訊分支、改以潛在影像為輸出並蒸餾至 6 步的版本，屬分析推論、非官方說法。所有品質與速度宣稱皆為廠商說法，尚未有獨立評測。

* **[SenseNova-Vision](https://github.com/OpenSenseNova/SenseNova-Vision)** `[2026-07]` 🔥 `[視覺任務大一統]` `[統一多模態生成UMM]` `[免專屬預測頭]` `[7B-MoT]` `[50M語料庫]`
  * **核心優勢**：**徹底終結傳統 CV「各任務外掛專屬預測頭 (Task-Specific Head)」的縫合怪時代，商湯科技開源首個將全部視覺任務統一表述為多模態生成問題的 7B 基礎模型！** 論文（arXiv:2607.06560）基於 Bagel-7B-MoT 底座構建統一多模態模型（UMM），無需修改架構或添加專屬預測頭；創新將全部視覺輸出統一為「文字生成（符號化座標與類別）、圖像生成（稠密空間深度/法線/分割掩碼）、圖文混合生成（對話/指涉分割）」三種原生能力，使所有任務在共享表徵空間內相互反哺。依託涵蓋 5,000 萬條高質量樣本的 SenseNova-Vision Corpus 進行指令微調，在目標檢測、OCR、指涉分割、單目深度估計、鏡面場景幾何預測以及多視角 3D 相機位姿重建四大領域全面比肩甚至超越任務專用系統。
  * **解決痛點 / 推薦場景**：完美解決了傳統電腦視覺「為每個任務單獨設計網路頭部導致監督訊號孤立（如分割邊界無法輔助檢測定位）、多模型拼裝部署維護成本高昂、以及新增任務無法享受統一 Scaling 紅利」的骨灰級架構痛點。 實現「自然語言指令即介面」，一次推理直接輸出對標任務的結構化文字或空間圖像。極度適合**打造具身智能 (Embodied AI) 空間幾何感知大腦**、**全能型多模態視覺 Agent 整合中樞**、以及**免切換多模型的高併發通用工業質檢與 3D 視覺管線**。
  * **資源**：[🐙 GitHub 官方倉庫](https://github.com/OpenSenseNova/SenseNova-Vision) | [📄 arXiv 論文 (2607.06560)](https://arxiv.org/abs/2607.06560) | [🤗 Hugging Face 模型合集](https://huggingface.co/collections/sensenova/sensenova-vision) | [🤖 ModelScope 模型首頁](https://modelscope.cn/models/SenseNova/SenseNova-Vision-7B-MoT)

* **[Vision Banana](https://vision-banana.github.io/)** `[2026-04]` 🔥
  * **核心優勢**：**迎來視覺領域的 LLM 時刻！以「圖像生成」一統 2D/3D 感知任務的通用視覺霸主。** Google DeepMind 重磅發布（何愷明與謝賽寧聯合支持），基於 Nano Banana Pro 圖像生成基座打造。它徹底打破「一任務一模型」的孤島，首創將語義分割、實例分割與 3D 深度/表面法線估計，全部轉化為「生成可解碼 RGB 圖像」的單一任務。在零樣本 (Zero-shot) 設定下，其分割效能強勢超越專用模型 SAM 3，深度估計更在「無相機內參」的嚴苛條件下擊敗 Depth Anything V3。
  * **解決痛點 / 推薦場景**：**完美解決了傳統視覺任務需要海量特定標註資料、模型架構臃腫，以及 3D 任務極度依賴硬體相機參數的致命痛點。** 透過極簡的「自然語言指令微調」，同一套權重即可無縫切換多種感知能力，且完全不犧牲原有的高畫質文生圖與圖像編輯性能。這是引領 AI 走向「視覺大語言模型」時代的燈塔級專案，極度適合用於構建**通用具身智能 (Embodied AI) 視覺大腦**、**零樣本自動駕駛環境感知**與**全能型多模態 Agent**。
  * **資源**：[🌐 專案主頁](https://vision-banana.github.io/) | [📄 官方論文 (arXiv:2604.20329)](https://arxiv.org/abs/2604.20329) | [📝 謝賽寧深度點評](https://x.com/sainingxie/status/2047339789926429166)
  <br>`[生成即理解]` `[零樣本 SOTA]` `[超越 SAM 3]` `[通用視覺基座]`

* **[SceneScribe-1M (百萬級 3D 幾何與語意真實影片資料庫)](https://arxiv.org/abs/2604.07990)** `[2026-04]` 🔥
  * **核心優勢**：**打破 3D 幾何感知與影片生成的資料壁壘，首創全面自帶「連續深度圖、精準相機位姿、3D 點軌跡與結構化語意描述」的百萬級真實動態影片彈藥庫！** 憑藉強大的多模態自動標註管線與「語意＋幾何」雙軸篩選機制，一舉統整了感知與生成任務的底層數據需求，規模高達 1.56 億幀。
  * **解決痛點 / 推薦場景**：**完美解決了傳統影片生成模型「缺乏實體幾何常識（只能文生片，無法控制運鏡與物理空間）」以及 3D 感知模型「極度缺乏真實世界動態場景數據」的致命痛點。** 極度推薦給致力於打造**世界基礎模型 (World Foundation Model)**、**可控影片生成 (相機/深度條件引導 T2V)**、以及**自動駕駛與空間計算 4D 場景重建**的頂尖 AI 研發團隊，是邁向真實物理世界模擬器的必備底層資源。
  * **資源**：[🤗 Hugging Face 資料集](https://huggingface.co/datasets/wangyunnan/SceneScribe-1M) | [📄 論文](https://arxiv.org/abs/2604.07990)
  <br>`[世界基礎模型]` `[可控影片生成]` `[4D場景重建]` `[超大真實數據]`

* **[Nucleus-Image 17B](https://github.com/WithNucleusAI/Nucleus-Image)** `[2026-04]` 🔥
  * **核心優勢**：**全球首個將 MoE (混合專家) 架構引入文生圖領域的擴散大模型**。具備高達 170 億參數的龐大知識容量，但每次推論（Inference）僅需激活約 20 億參數。獨創「解耦路由機制」與「文本 KV 緩存加速」，不需依賴 RLHF 偏好微調，純預訓練效能即超越 Imagen 4，並在空間位置理解上輾壓 FLUX.1。
  * **解決痛點 / 推薦場景**：完美解決了傳統頂尖生圖模型「吃顯存、推理極慢、算力成本高昂」的致命痛點，真正實現「大模型品質，小模型成本」。對於需要高併發、低延遲生成複雜畫面（例如：精準物件排版、高難度密集提示詞遵循）的企業級 AI 繪圖服務與商業設計平台，這是極具性價比的新一代開源基座首選。
  * **資源**：[🐙 GitHub](https://github.com/WithNucleusAI/Nucleus-Image) | [🤖 ModelScope](https://modelscope.cn/models/NucleusAI/Nucleus-Image)
    <br>`[MoE擴散模型]` `[極低推理成本]` `[精準空間佈局]`

* **[Sana (ICLR 2025 Oral)](https://github.com/NVlabs/Sana)** `[2025-01-28]` 🔥
  * **核心優勢**：由 NVIDIA、MIT 與清華共同開源。導入新架構，生成高清圖片的速度比 FLUX 快 100 倍！[📝 中文解讀](https://zhuanlan.zhihu.com/p/19489214543)

* **[Jodi](https://vipl-genun.github.io/Project-Jodi/)** `[2025-05-28]`：視覺理解與生成大一統模型，打破辨識與生成的界線。

* **[FlashVideo](https://github.com/FoundationVision/FlashVideo)** `[2025-02-14]`：字節跳動視訊增強演算法，102 秒即可生成 1080P 影片。

### 3. ComfyUI 實用工具與精準控制
專注於解決 AI 生成過程中的臉部崩壞、手部變形與硬體限制。

* **[MOSS-Image (OpenMOSS 開源文生圖：5B DiT 專攻文字渲染與版面控制)](https://github.com/OpenMOSS/MOSS-Image)** `[2026-10-16]` 🔥 `[文字渲染]` `[版面控制]` `[Apache 2.0]` `[ComfyUI]`
  * **核心優勢**：**補上開源文生圖最大短板：中英長文字渲染＋精確版面控制。** OpenMOSS 團隊 10 月 16 日開源的 5B 參數單流 DiT，從零預訓練、專為「圖文並茂」設計：自測新基準 LongLongTextBench（中英長文本渲染）開源模型第一、文字覆蓋率 96.3%；JSON 座標輸入精確控制文字與物件排版，支援 4K token 長提示；另有意圖感知的 agentic prompt enhancer，把模糊需求自動翻成內容＋版面規格。權重 Apache 2.0（Base＋SFT 雙版），HF 與 ModelScope 上架，SGLang／vLLM-Omni／ComfyUI day-0 支援，Gradio demo 與 LoRA 訓練指南齊全。技術報告 10-19 上 arXiv（arXiv:2610.23374），repo 四天約千星。
  * **解決痛點 / 推薦場景**：**解決了開源 T2I「生成密集文字就走鐘、排版只能碰運氣」的致命痛點。** 舊方法：FLUX／SD 系列排版靠 prompt 機率，海報上中文長文字幾乎不可用；想要可靠的圖文設計，只能被閉源模型綁架。甜點區：海報、資訊圖表、白板圖解、商品包裝這類「資訊密集圖形」，直接給 JSON 版面規格精準控制，改文字改框不用重抽。極度適合**中文內容團隊做圖文素材、電商廣告排版**，以及需要可複現版面的研究與開發場景。
  * **資源**：[🐙 GitHub](https://github.com/OpenMOSS/MOSS-Image) | [📄 論文](https://arxiv.org/abs/2610.23374) | [🤗 HF：MOSS-Image-Base](https://huggingface.co/OpenMOSS-Team/MOSS-Image-Base) | [🤗 HF：MOSS-Image-SFT](https://huggingface.co/OpenMOSS-Team/MOSS-Image-SFT) | [🌐 專案主頁](https://openmoss.github.io/MOSS-Image)
  * **查證狀態**：LongLongTextBench（96.3%）與 RealLayoutArena 皆為作者自測，論文僅摘要層級核實、未逐項核對 PDF；架構細節（如文本編碼器選型、VAE 配置）引自官方 repo／模型卡，我未逐項核對論文。

* **[RefineAnything](https://github.com/limuloo/RefineAnything)** `[2026-04]` 🔥 `[局部精修]` `[背景凍結]` `[Qwen-Image底座]`
  * **核心優勢**：**完美終結 AI 生圖「修臉壞背景、改字大走鐘」的局部修復黑科技！** 基於 Qwen2.5-VL 多模態架構，首創反直覺的「Focus-and-Refine (裁剪-放大-修復-無縫貼回)」策略。它將高解析度運算資源 100% 集中在瑕疵區域，搭配專屬的邊界一致性損失函數，實現了背景結構相似性 (SSIMbg) 高達 0.9997 的驚人表現（背景近乎紋絲不動）。
  * **解決痛點 / 推薦場景**：**徹底解決了傳統擴散模型 (Diffusion Models) 進行局部重繪 (Inpainting) 時，容易導致「換臉」失真、手部越修越畸形、文字 Logo 無法還原，甚至意外竄改非編輯區背景的致命痛點。** 這是打造**電商產品細節無痕替換**、**廣告海報文字與 Logo 修正**，以及**人物崩壞特徵救援工作流**的工業級首選。
  * **資源**：[🐙 GitHub](https://github.com/limuloo/RefineAnything) | [📄 論文](https://arxiv.org/abs/2604.06870) | [🌐 專案主頁](https://limuloo.github.io/RefineAnything)

* **[FramePack](https://github.com/kijai/ComfyUI-FramePackWrapper)** `[2025-04-14]`：ComfyUI 擴充神套件，能在 6G 顯存下跑 13B 模型，最高支援生成 1 分鐘的長影片。

* **Flux 生態系與控制網**：
  * **[Flux Models 官方底座](https://huggingface.co/black-forest-labs)**：目前最強開源生圖底座。
  * **[PuLID](https://github.com/ToTheBeginning/PuLID)** `[2024-11-29]`：極強的人物特徵保持與換臉工具。
  * **[Leffa](https://github.com/franciszzj/Leffa)** `[2024-12-17]`：Meta AI 推出的人物特徵保持方案。

* **[HivisionIDPhotos](https://deepwiki.com/Zeyi-Lin/HivisionIDPhotos)** `[2025-05-23]`：超實用！智慧證件照生成神器，全自動精準摳圖、換背景、裁切任意尺寸。

* **[ComfyUI Impact Pack](https://github.com/ltdrdata/ComfyUI-Impact-Pack)**：ComfyUI 必裝節點包，提供最強臉部與細節修復。

* **[AnomalyAny (CVPR 2025)](https://hansunhayden.github.io/AnomalyAny.github.io/)** `[2025-05-27]`：利用 Stable Diffusion 協助進行視覺異常檢測，完全無需訓練。

---

## Embodied AI
**🤖 Embodied AI (具身智慧與多機器人協作)**

<a id="upd-xiaomi-robotics-2"></a>
* **[Xiaomi-Robotics-2 (小米通用機器人基座模型，200+ 未見場景任務免微調，工廠連折 20 小時料箱)](https://robotics.xiaomi.com/zh/xiaomi-robotics-2.html)** `[2026-12-30]` `[具身智慧]` `[機器人基座模型]` `[VLA]` `[工廠自動化]`
  * **核心優勢**：**小米於 12 月 30 日發布通用機器人基座模型 Xiaomi-Robotics-2：視覺語言模型骨幹加 Diffusion Transformer 動作頭，以 flow matching 產生連續動作，參數僅公布逾 100 億。**官方稱一組權重、免微調即可在訓練未見過的環境憑自然語言完成 200 多項開放任務，涵蓋柔性物體、鉸鏈開合、工具使用與精細操作；在小米汽車工廠兩台機器人連續 20 小時折疊 3,294 個料箱，家庭場景完成 25 分鐘衣物送洗收納。
  * **解決痛點 / 推薦場景**：**解決了「機器人換場景就要重新蒐集示範、微調一遍」的痛點。**舊方法：每項任務各自訓練策略，資料蒐集成本隨任務數線性成長。甜點區：製造與倉儲的多任務自動化評估；官方稱每任務少於 2 小時微調資料（約全量五分之一）時，成功率仍逾上一代與 π0.5 兩倍，資料效率是其主張核心。
  * **量化基準（官方公布，尚未獨立複現）**：48 項任務量化評測（96 次試驗）平均進度 78.1%、成功率 54.2%；RoboCasa365 非 Agent 組平均成功率 69.2%。成功率與進度是兩個口徑，不可只看進度數字。
  * **資源**：[官方專案頁](https://robotics.xiaomi.com/zh/xiaomi-robotics-2.html)、[程式碼倉庫](https://github.com/XiaomiRobotics/Xiaomi-Robotics-2)、[發布整理](https://poixeai.github.io/blog/posts/en/xiaomi-robotics-2/)
  * **查證狀態**：全部數據為官方自測、尚未獨立複現。權重與 API 尚未釋出，GitHub 倉庫目前只有 README 與 Apache-2.0 授權檔，論文與模型頁標示即將推出，官方稱近期開源；權重釋出前無法下載驗證，現階段適合作為具身基座模型進展觀察，不宜直接寫進產線導入承諾。

<a id="upd-look-ahead-together"></a>
* **[Look Ahead Together, Act Locally (台大與 NVIDIA 共享預測 Brain 多機器人協作，ICLR 2027)](https://arxiv.org/abs/2612.45387v1)** `[2026-12-29]` `[多機器人]` `[具身智慧]` `[共享預測]` `[ICLR 2027]`
  * **核心優勢**：**台大與 NVIDIA 團隊於台北時間 12 月 29 日 02:59 在 arXiv 公開論文，把多機器人協作拆成兩層：一個共享預測 Brain 看所有機器人的畫面與任務指令，預測團隊工作區未來 8 步的三維特徵；每台機器人各自的 Action Expert 拿預測指引加本地觀測產生動作。**Brain 以 Qwen2.5-0.5B 為骨幹加凍結的 DINOv2、SigLIP 編碼器，訓練後凍結；換更好的單機控制器不需重訓 Brain，論文以 NVIDIA GR00T N1.7 驗證可抽換。
  * **解決痛點 / 推薦場景**：**解決了「去中心化各做各的沒協調、中心化全綁一起換一台全重訓」的痛點。**舊方法：每台機器人獨立規劃，成功率低；或單一策略同時管全隊，控制器與協調層耦合。甜點區：多臂協作、倉儲與產線多機分工的研究與導入評估；目前證據全在模擬，實體產線導入前須先做真機驗證。
  * **量化基準（作者公布，尚未獨立複現）**：RoboFactory 六項多機器人任務平均成功率 86.8%，最強對照組 CLS-DP 為 37.7%；RoboTwin 2.0 雙臂任務 73.5%。四台機器人任務在單張 H200 上每次重規劃總計算延遲約 599 毫秒，其中 Brain 占約 72 毫秒。
  * **資源**：[論文 arXiv:2612.45387](https://arxiv.org/abs/2612.45387v1)、[程式碼倉庫](https://github.com/y-y-sheng/Look-Ahead-Together-Act-Locally)
  * **查證狀態**：全部結果來自 RoboFactory 與 RoboTwin 2.0 模擬，未在實體機器人上驗證，86.8% 不可讀成產線成功率。授權分層：Action Expert 與配接器為 MIT，但 Brain 訓練蒸餾所用的 VGGT-1B 權重為 CC-BY-NC-4.0，商用前須逐項審授權。論文標註 ICLR 2027。

---

## Video Understanding

* **[WeMM-Video (騰訊 WeChat Vision：中英雙語全模態影片理解家族、35B-A3B 開源新 SOTA、音畫聯合推理、Apache 2.0)](https://arxiv.org/abs/2611.26409)** `[2026-11-19]` `[開源權重]` `[影片理解]` `[全模態]` `[音畫聯合]` `[MoE]` `[Apache-2.0]`
  * **核心優勢**：**影片理解第一次能同時聽懂畫面加原聲：騰訊 WeChat Vision 與清華大學的 WeMM-Video 家族，2B、4B、9B 三個稠密模型加 35B-A3B MoE 旗艦（35B 總參數、每 token 只激活約 3B），文字、圖像、音訊、影片四種輸入一次吃進、輸出文字，中英雙語，Apache 2.0 開源權重。** 架構以視覺與音訊雙編碼器把媒體轉成 token、影片幀自帶時間戳，約 1.2 兆多模態 token 預訓練，再經多教師 OPD、抗重複 MrDPO 與專家強化學習三段後訓練；hybrid-thinking 雙模式，不思考的 instruct 模式直接回答、思考模式逐步推理。旗艦 35B-A3B 自稱開源全模態影片理解新 SOTA，大幅勝過 Qwen3.5-Omni-Flash 與 Seed2.0-Mini-0428，9B 更勝過大一號的 Qwen3-Omni-30B-A3B-Instruct。四尺寸各帶 FP8、AWQ、GGUF、NVFP4 量化版，程式碼與評測復現管線一併開源。
  * **解決痛點 / 推薦場景**：**解決了「開源影片理解模型只看畫面、不聽聲音：會議、訪談、教學片的關鍵資訊一半在原聲裡，模型卻只能靠字幕或靜音幀硬猜」的斷鏈。** 舊方法：影片模型看幀、音訊模型聽聲，兩邊分開跑、再人工拼結論；或走閉源全模態 API，成本與資料外送兩頭燒。甜點區：會議與訪談摘要（畫面加原聲一起理解）、教學與演講片問答、影音內容檢索與標註，以及想在本地跑中英雙語全模態理解的團隊。不適合直接當通用聊天模型：視覺與音訊編碼器為理解而生，輸出只有文字、不能生成圖片或影片；部署須用官方 runtime 補丁（vLLM 0.18.0／0.31.0 或 SGLang 0.5.16／0.5.19），上游框架尚未原生支援。
  * **量化基準 (皆論文與模型卡自報，尚未獨立複現；跨家數字宜打折看)**：規模：120 餘項基準評測，預訓練約 1.2 兆多模態 token。影片理解：旗艦 35B-A3B 在全模態影片理解評測自稱開源新 SOTA，大幅勝過 Qwen3.5-Omni-Flash 與 Seed2.0-Mini-0428，縮小與 Gemini-3.0-Flash 的差距；9B 勝過 Qwen3-Omni-30B-A3B-Instruct。音訊：35B-A3B 與 9B 在通用音訊理解自稱領先。部署：旗艦 BF16 權重 67.39 GiB，官方以張量並行 2 卡跑 vLLM／SGLang，上限 8,192 token；已驗證 H20 上 vLLM 載入與四種輸入生成、Transformers 載入與 CPU 文字生成。具體分項數字見論文圖表，條目不另行轉錄。
  * **資源**：[📄 arXiv 論文 (WeMM-Video, 2611.26409)](https://arxiv.org/abs/2611.26409) | [🤗 HF 模型合集 (tencent/wemm-video)](https://huggingface.co/collections/tencent/wemm-video) | [🤗 HF 旗艦模型卡 (tencent/WeMM-Video-35BA3B)](https://huggingface.co/tencent/WeMM-Video-35BA3B) | [🐙 GitHub (Tencent/WeMM-Video)](https://github.com/Tencent/WeMM-Video)
  * **查證狀態**：架構底座：4B 模型卡設定顯示 model_type 為 qwen3_5、客製 WeMMVideo 類別，屬 Qwen3.5 架構衍生，論文未明言。所有基準皆論文與模型卡自報，尚未獨立複現；「大幅勝過」「縮小差距」等相對表述皆引自摘要與模型卡原文，分項數字以論文圖表為準。
## Digital Human
**🧑‍💻 Digital Human (虛擬數字人)**

> **神經輻射場 (NeRF) 與 3D Gaussian Splatting 加速了即時擬真分身的商用普及。** 採用單張照片驅動的 3D 虛擬人，能在 RTX 4090 上實現 4K 解析度 60 FPS 即時渲染，口型同步延遲低於 50ms，適用於全天候智能客服。虛擬數字人技術結合了語音驅動 (Audio-Driven)、唇形對齊 (Lip-Sync) 與 3D 渲染，是目前 AI 客服與虛擬直播的技術核心。

### 1. 語音驅動與動態頭像生成 (Audio-Driven Avatar)

* **[CyberVerse](https://github.com/dsd2077/CyberVerse)** `[2026-04-18]` 🔥 `[即時視訊對話]` `[零建模單圖生成]` `[WebRTC流式傳輸]` `[全鏈路Agent]`
  * **核心優勢**：**真正意義上的 JARVIS 級開源即時數位人神作，單張照片即可開啟超低延遲視訊對話！** 採用極致的微服務與熱插拔插件架構，內建 WebRTC P2P 與 LiveKit SFU 雙流模式。徹底打破傳統數位人「預錄、回合制」的侷限，無縫整合 FlashHead/LiveAct 視覺驅動、Qwen Omni 語音大模型、RAG 記憶資料庫與 Agent 工具調用，實現「視覺、聽覺、執行」三位一體的全鏈路即時互動。
  * **解決痛點 / 推薦場景**：**完美解決了以往開源數位人「對話延遲高達數秒」、「不支援語音即時打斷 (Voice Barge-in)」以及「缺乏後台任務執行力」的致命痛點。** 結合 GPU 分散式推理與首次預熱機制，成功將首幀延遲壓縮至 1.5 秒以內。是企業低成本打造**24 小時高擬真視訊客服**、**沉浸式 AI 陪伴角色**，以及**跨硬體裝置具身智能中樞**的工業級首選框架。
  * **資源**：[🐙 GitHub 官方開源](https://github.com/dsd2077/CyberVerse) | [📄 官方中文技術文件](https://github.com/dsd2077/CyberVerse/blob/main/README.zh-CN.md)

* **[LongCat-Video-Avatar 1.5](https://github.com/meituan-longcat/LongCat-Video)** `[2026-05]` 🔥
  * **核心優勢**：**打破數字人「完美演練」的實驗室假象，真正走向商用落地的極速影片生成霸主！** 由美團團隊開源，搭載 Whisper-large 音訊解碼器，並首創將 GRPO 偏好對齊細化至逐幀層面，完美修正了手部畸變與長時序動作崩塌。最震撼的是引入 DMD (Distribution Matching Distillation) 蒸餾技術，將 50 步生成暴力壓縮至 8 步，達成 15 倍推理加速（10 秒影片僅需 1 分鐘），徹底引爆規模化商用潛能。
  `[8步極速生成]` `[GRPO偏好對齊]` `[多人互動支援]` `[商業級擬真]`
  * **解決痛點 / 推薦場景**：**完美解決了傳統虛擬人「講長句口型崩壞」、「多人同框時嘴部亂動」以及「生成太慢吃垮算力」的致命痛點。** 憑藉極高的身份一致性與音畫協調度，在盲測中強勢擊敗 Kling Avatar 2.0 與 HeyGen。是打造**高併發電商直播帶貨**、**千人千面的 AI 客服/講師**，以及**複雜多人互動情境**的工業級基礎模型首選。
  * **資源**：[🐙 GitHub](https://github.com/meituan-longcat/LongCat-Video) | [📄 官方技術報告](https://github.com/meituan-longcat/LongCat-Video/blob/main/assets/LongCat-Video-Avatar-1.5-Tech-Report.pdf) | [🌐 專案主頁與線上 Demo](https://meigen-ai.github.io/LongCat-Video-Avatar-1.5-Page/)

* **[InfiniteTalk](https://github.com/Meituan-AutoML/InfiniteTalk)** `[2026-04]` 🔥
  * **核心優勢**：**打破「面癱」配音魔咒，首創「全身聯動」的無限時長說話影片生成模型！** 由美團 (MeiGen-AI) 團隊重磅開源 (Apache 2.0)。採用獨創的「稀疏幀影片配音」範式與流式音訊驅動架構，支援圖生影片 (I2V) 與影片到影片 (V2V)。它全面超越 MuseTalk 等傳統僅能「修補嘴型」的方案，不僅對口型，更能讓數字人的頭部動作、面部表情與身體姿態完美契合音訊節奏。
  * **解決痛點 / 推薦場景**：**徹底解決傳統 AI 虛擬人「身體僵硬、表情死板」以及生成長度受限的致命痛點。** 具備強大的軟參考機制，能在極致保留原始人物身份與背景的同時，實現無卡頓的幀間平滑過渡。生態系極度友善，已原生支援 ComfyUI 節點與低顯存量化加速。極度適合教育工作者零門檻打造**生動的虛擬講師微課**，也是**影視多語言在地化無縫配音**與**高互動遊戲 NPC 動畫**的工業級首選。
  * **資源**：[🐙 GitHub (Meituan-AutoML)](https://github.com/Meituan-AutoML/InfiniteTalk) | [📄 技術報告](https://arxiv.org/abs/2504.09459) | [🌐 專案主頁與線上 Demo](https://meituan-automl.github.io/InfiniteTalk/)
  <br>`[全身同步]` `[無限時長]` `[開源可商用]` `[ComfyUI支援]`

* **[Duix Avatar (全離線 AI 數位分身框架)](https://github.com/duixcom/Duix-Avatar)** `[持續更新]` 🔥
  * **核心優勢**：**打破虛擬人必須依賴雲端 API 的隱私痛點，實現「零資料外洩」的全離線影音同步黑科技！** 深度整合 ASR、TTS 與 CV 高精度唇動捕捉技術，只需極少樣本即可精準克隆個人的外貌輪廓與聲音特質。其最大的亮點在於本地端極致流暢的「唇形對位 (Lip-sync)」與表情連動，徹底擺脫傳統套殼工具的 PPT 配音生硬感。
  * **解決痛點 / 推薦場景**：**完美解決了企業與知識型創作者「不想頻繁真人出鏡，又擔心機密資料或臉部生物特徵上傳雲端遭濫用」的致命痛點。** 支援 8 國語言腳本生成，極度推薦給擁有獨立硬體（建議配備 RTX 4070 顯示卡、32GB 記憶體）的開發者與影音團隊，用來打造**企業內部多語培訓教材、本地閉環自動化短影音產線**，或是**無代碼/低代碼的個人專屬虛擬主播**。
  * **資源**：[🐙 GitHub](https://github.com/duixcom/Duix-Avatar) | [🌐 官方網站](https://www.duix.com) 
  <br>`[完全離線部署]` `[數位分身]` `[高精度唇形同步]` `[免上雲護隱私]`

* **[SoulX-LiveAct](https://github.com/Soul-AILab/SoulX-LiveAct)** `[2026-03-16]` 🔥
  * **核心優勢**：**首款突破「小時級」穩定生成的實時數字人框架，低延遲且具備極致性價比。** 來自 Soul App AI Lab，首創 Neighbor Forcing 與 ConvKV Memory 技術，解決了 AR 擴散模型在流式生成中常見的身份漂移與顯存爆量問題。在 H100 達成 20 FPS、0.94s 延遲，甚至支援在 RTX 5090 等消費級顯卡上流暢運行。
  * **解決痛點 / 推薦場景**：**徹底解決長時直播中常見的「人物變形」與「顯存線性增長」瓶頸。** 提供高精準度的口型同步 (Sync-C: 9.40) 與動作/表情 JSON 精細控制。是打造 24 小時不斷線直播、實時視訊通話（FaceTime 級體驗）與企業級虛擬客服的技術天花板方案。
  * **資源**：[🐙 GitHub](https://github.com/Soul-AILab/SoulX-LiveAct)

* **[StreamAvatar](https://streamavatar.github.io)** `[2025-12]` 🔥
  * **核心優勢**：**打破高質量、實時性與強交互的「不可能三角」，首創具備「聆聽反應」的流式擴散數字人！** 由清華、人大與騰訊混元聯合發表。透過創新的自回歸蒸餾（Auto-regressive Distillation），將傳統笨重的雙向 DiT 模型轉化為僅需 3 步去噪的因果生成器。在雙 H800 GPU 環境下，達成 1.20 秒超低延遲與 RTF < 1 的完美實時串流生成。
  * **解決痛點 / 推薦場景**：**徹底解決傳統擴散模型「無法即時串流」、「長時生成身份漂移」以及「只會說不會聽」的三大致命傷。** 獨創 Reference Sink 機制確保長影片不變形，並導入音訊交互注意力模組，讓數字人在用戶說話時能給出點頭、微笑等極度自然的「聽覺反饋」。是打造次世代雙向視訊客服、高保真 AI 實況主與沉浸式虛擬陪伴的巔峰架構。
  * **資源**：[🌐 官方專案主頁與 Demo](https://streamavatar.github.io) | [📄 論文](https://arxiv.org/abs/2512.22065)

* **[Live Avatar](https://github.com/Alibaba-Quark/LiveAvatar)** `[持續更新]` 🔥
  * **核心優勢**：**阿里巴巴 (Quark) 開源的 14B 頂規即時交互數字人模型。** 建立在強大的 `Wan2.2-S2V-14B` 基礎模型之上，支援流式生成（Streaming Generation），能透過單張照片與音訊，生成畫質極高且「無限時長」的動態說話影片。
  * **解決痛點 / 實戰避坑指南**：**主打「再也不用真人直播」，但硬體要求極為嚴苛。** 完美解決了 24 小時虛擬直播帶貨的需求，但**部署前請注意**：這是一頭在電腦裡跑的大象，強烈建議使用具備 **24GB 顯存** 的顯卡（如 RTX 3090/4090）進行推理。12GB 顯卡極易觸發 CUDA Out of Memory (OOM) 報錯。適合擁有高階算力、追求極致畫質與無斷點直播的企業級用戶。
  * **資源**：[🐙 GitHub](https://github.com/Alibaba-Quark/LiveAvatar) | [🌐 官方專案主頁](https://liveavatar.github.io/)

* **[SoulX-FlashTalk](https://github.com/Soul-AILab/SoulX-FlashTalk)** `[2025-12-24]` 🔥
  * **核心優勢**：**14B 參數數字人開源新標竿，0.87 秒極速啟動 + 32 FPS 實時流生成。** Soul AI Lab 針對實時交互場景打造的重磅模型，首創「雙向流蒸餾技術」與「多步回顧自校正機制」。不僅將訓練效率暴力提升 23 倍，更打破了傳統模型長序列生成的崩壞魔咒，實現亞秒級的超低延遲與高保真吞吐。
  * **解決痛點 / 推薦場景**：**徹底終結數字人長時直播「越播越崩」與「身份漂移」的致命痛點。** 具備強大的長時生成穩定性，完美支援 7×24 小時不斷線實時互動。極度適合用於高強度的電商 AI 直播帶貨、需要極低延遲的視訊智能客服，以及元宇宙多語言虛擬社交場景。
  * **資源**：[🐙 GitHub](https://github.com/Soul-AILab/SoulX-FlashTalk) | [📄 論文](https://arxiv.org/abs/2512.23379) | [🌐 官方 Demo 與展示](https://soul-ailab.github.io/soulx-flashtalk/) | [🤗 HuggingFace 權重](https://huggingface.co/Soul-AILab/SoulX-FlashTalk-14B)

* **[JoyStreamer-Flash](https://joystreamer.github.io/)** `[2025-12]`
  * **核心優勢**：強大的音訊驅動 (Audio-driven) 自回歸擴散模型。具備即時推論能力，且標榜支援「無限時長 (Infinite-length)」的數字人與影片生成，是打造長時間不斷線 AI 實況主的極佳底座。

* **[EchoMimic V3](https://github.com/antgroup/echomimic_v3)** `[持續更新]` 🔥
  * **核心優勢**：**螞蟻集團開源的統一多模態人體動畫生成大模型。** V3 版本底層大換血，深度整合了 `Wan2.1-Fun-V1.1-1.3B` 與 `wav2vec2-base-960h`，進一步強化了臉部表情的細節與唇形同步的精準度，是目前最受矚目的開源數字人框架之一。
  * **解決痛點 / 實戰避坑指南**：**高畫質但硬體門檻極高，部署前請注意算力評估。** 雖然官方曾聲稱 12GB 顯存可運行，但根據開發者最新實測，在生成高幀數影片時，單一 Python 進程顯存極易飆破 21GB（甚至在 RTX 4090 D 上遭遇 OOM）。**部署建議**：需嚴格檢查模型權重路徑（如 `models/transformer`），並適度在 `app_mm.py` 中下調 `num_frames`（分段長度）以降低顯存壓力。適合具備高階算力（如 24G+ VRAM）的企業級開發者進行二次開發。
  * **資源**：[🐙 GitHub](https://github.com/antgroup/echomimic_v3) | [🤗 Wan2.1 基礎模型](https://huggingface.co/alibaba-pai/Wan2.1-Fun-V1.1-1.3B-InP) | [🤖 魔搭 ModelScope 權重](https://modelscope.cn/models/BadToBest/EchoMimicV3) | [📝 V3 官方原理解讀](https://mp.weixin.qq.com/s/cHL-ROirvxLxJNtabke0Fg)

* **[Fantasy-talking](https://fantasy-amap.github.io/fantasy-talking/)** `[2025-04-14]`：基於強大的 Wan2.1 影片生成底座，打造的高畫質音訊驅動數字人。

* **[Hallo3 (CVPR 2025)](https://github.com/fudan-generative-vision/hallo3)**：復旦大學開源，主打高度動態且極具表現力的肖像動畫生成。

* **[FlowAct-R1](https://grisoon.github.io/FlowAct-R1/)**：基於流匹配技術的高效能數字人生成框架。

### 2. 完整互動系統與 3D 建模 (Interactive System & 3D)

* **[Hi3D V1.0 (前身 Sparc3D：參考圖＋粗網格→高解析幾何細化)](https://github.com/hi3d-official/Hi3Dv1.0)** `[2026-10-23]` 🔥 `[3D幾何細化]` `[Image-to-3D]` `[Sparse VAE]` `[1536³]` `[Hi3D Open License]` `[推論限定]`
  * **核心優勢**：**第一個生產驗證過的開源 AI 3D 幾何模型：輸入一張參考圖＋粗網格，三級漸進把幾何細化到有效 1536³ 稀疏提取網格。** 建基於 Sparc3D（NeurIPS 2025，arXiv:2505.14521）的稀疏表示架構：漸進採樣稀疏 latent、自剪枝稀疏 VAE 解碼、再提取網格；三 pass 為 64³→512³、128³→1024³、192³→1536³（transformer_512／transformer_1024）。訓練資料從 50 萬擴到約 200 萬精選 3D 資產。程式碼＋權重（safetensors，8 個 runtime 檔）全釋出，Python API（`Sparc3DPipeline`）與 CLI 即裝即用；DINOv2＋CLIP 作條件編碼器。官方自稱多視角保真度與細節豐富度評測最高、90% 切片成功率。
  * **解決痛點 / 推薦場景**：**解決了「開源 3D 生成幾何品質粗糙、商用模型又封閉」的痛點。** 舊方法：image-to-3D 開源管線細節糊、結構崩；商用 3D 模型（Hi3D 自家 V3.0 走 2048³ 商業路線）不給權重。甜點區：幾何細化專用（非端到端生成），可接任何粗網格來源（官方 demo 用 Hunyuan3D-2 mini 當上游、可換），極度適合**3D 列印、電商產品建模、工業設計、VR／動畫**等要高精度幾何的團隊做私有部署。授權提醒：自訂的 Hi3D Open License 1.0 商用允許，但月活 20 萬或月營收 100 萬美元以上須另簽授權、商用整合須標示 Powered by Hi3D 1.0，不是無條件的 OSI 式開源；且只給推論碼，訓練碼與評測 harness 未釋出。
  * **資源**：[🐙 GitHub：hi3d-official/Hi3Dv1.0](https://github.com/hi3d-official/Hi3Dv1.0) | [🤗 HF 模型卡（含技術報告 PDF）](https://huggingface.co/hi3d-official/Hi3Dv1.0) | [📄 Sparc3D 論文（arXiv:2505.14521，NeurIPS 2025）](https://arxiv.org/abs/2505.14521) | [💻 上游 Sparc3D repo](https://github.com/lizhihao6/Sparc3D)
  * **查證狀態**：評測數字（多視角保真最高、90% 切片成功）皆官方自報；repo 不含訓練碼與評測 harness，無法複現比較表。1536³ 僅在 96GB H20 上驗證過，小卡可行性未定；無 CPU 推論路徑。PR 通稿同時宣傳的 Hi3D V3.0（2048³）、Hi3D Agent、Hi3D MCP 為商業產品線，非本次開源範圍。

* **[OpenTalking](https://github.com/datascale-ai/opentalking)** `[2026-05]` 🔥
  * **核心優勢**：**打通從 Demo 到生產部署的最後一哩路，工業級「全鏈路」實時數字人編排框架！** 它不重複造底層模型的輪子，而是專注於產線編排，將 LLM 流式對話、句級 TTS、口型同步渲染與 WebRTC 低延遲傳輸完美串接。首創「樂高式」可插拔設計，無縫相容輕量級 Wav2Lip 到高質量 FlashTalk，更原生支援華為昇騰 910B 等企業級 NPU 私有化部署。
  `[工業級編排]` `[實時互動]` `[WebRTC低延遲]` `[全鏈路串接]`
  * **解決痛點 / 推薦場景**：**完美解決了傳統數字人開源專案「只能做短片 Demo」、「缺乏實時打斷控制」與「模組碎片化難以整合」的致命痛點。** 透過 100-300ms 的極低 WebRTC 傳輸延遲與精細的事件流控制，提供從「5 分鐘免顯卡 API 快速體驗」到「本地端高畫質渲染」的四階段落地路徑。是企業打造**高併發電商虛擬直播帶貨**、**24 小時無斷點視訊客服**、以及**高沉浸感 AI 陪伴角色**的底層中樞首選。
  * **資源**：[🐙 GitHub 官方開源](https://github.com/datascale-ai/opentalking) | [🌐 官方架構解析](https://github.com/datascale-ai/opentalking/blob/main/docs/architecture.md) | [📦 OmniRT 模型服務庫](https://github.com/datascale-ai/omnirt)

* **[PersonaLive](https://github.com/GVCLab/PersonaLive)** `[CVPR 2026]` 🔥
  * **核心優勢**：**打破硬體高牆的無限時長虛擬主播，12GB 顯存即刻開播！** 澳門大學與大灣區大學 GVC Lab 研發的即時肖像動畫框架。首創流式生成策略（Streaming Generation），將影片分塊處理，徹底解決傳統擴散模型生成長影片時「顯存隨時間線性暴增」導致 OOM 的致命瓶頸。單張靜態照片即可透過攝像頭即時驅動，支援 TensorRT 加速與 WebUI 互動。
  `[流式生成]` `[無限時長]` `[低硬體門檻]` `[ComfyUI支援]`
  * **解決痛點 / 推薦場景**：**完美解決了傳統數位人系統需要昂貴動捕設備或頂規顯卡才能長時段直播的痛點。** 極度適合缺乏高階算力的個人創作者與中小企業，用於打造**高擬真虛擬實況主 (VTuber)**、**線上教育虛擬講師**與**隱私保護視訊會議**。專案生態成熟，已原生支援 ComfyUI 工作流與 Apache-2.0 商業授權。
  * **資源**：[🐙 GitHub 官方開源](https://github.com/GVCLab/PersonaLive) | [📄 arXiv 論文](https://arxiv.org/abs/2512.11253) | [📦 ComfyUI 擴展節點](https://github.com/okdalto/ComfyUI-PersonaLive)

* **[Linly-Talker](https://github.com/Kedreamix/Linly-Talker)** `[持續更新]` 🔥
  * **核心優勢**：**開源數字人界的「多模態全家桶」，高度模組化的智能交互系統！** 在 GitHub 狂攬 3.1K+ Stars，它打破了單純「圖片轉影片」的框架，將 ASR (Whisper)、LLM 大腦 (Qwen/Gemini)、TTS 音色克隆 (GPT-SoVITS) 與面部驅動 (SadTalker/MuseTalk) 完美串接。支援流式語音與 WebRTC 即時通訊，模組可按需求自由抽換。
  * **解決痛點 / 推薦場景**：**徹底推翻了高質量數字人需要昂貴動捕設備與專業團隊的成本高牆。** 只需要「一張任意人像照片 + 一段語音/文字」，就能打造具備上下文記憶、會聽、會說、會動的專屬 AI 分身。極度適合低成本部署虛擬面試官、24 小時 AI 客服、線上教育導師，或是支援本地端部署的隱私安全對話機器人。
  * **資源**：[🐙 GitHub](https://github.com/Kedreamix/Linly-Talker)

* **[Open Avatar Chat](https://zread.ai/HumanAIGC-Engineering/OpenAvatarChat)**：爆火的開源神器，主打本地部署、無套路，輕鬆打造個人虛擬助理。

* **[MimicTalk (NeurIPS 2024)](https://github.com/yerfor/MimicTalk)**：專注於 3D Talking Face 生成的學術級框架。

* **商用級別開源 (克隆與真人還原)**：
  * **[Duix](https://github.com/GuijiAI/duix.ai)**：全球首個開源的「真人」數字人系統。
  * **[HeyGem](https://github.com/GuijiAI/HeyGem.ai)**：被譽為數字人克隆神器，高度還原真人神態。

---

## Image Recognition
**🖼️ 基礎圖像識別 (Image Recognition)**

在追求酷炫的生成式 AI 之前，理解圖像分類的底層架構仍然是電腦視覺的必修課。以下是從 CNN 時代走向 Transformer 時代的三大奠基之作：

* **[Kanana-2-Vision Encoder (Kakao 自研 VLM 專用視覺編碼器：426M／98M)](https://huggingface.co/collections/kakaocorp/kanana-2-vision-encoder)** `[2026-10-21]` 🔥 `[視覺編碼器]` `[VLM]` `[Native Resolution]` `[韓文 OCR]` `[Kanana Open License]`
  * **核心優勢**：**Kakao 親自下場做的 VLM 專用視覺編碼器：426M（medium）／98M（tiny）雙尺寸，42 項基準、9 類別平均雙雙拿下第一。** 基於 Kanana-2-0.9B，砍掉文字生成模組、純特徵提取，為「訓練 VLM」這個單一任務優化。技術兩招：Native Resolution（可變解析度、保持長寬比，不硬縮放）＋ Sliding Window Attention／Grouped Query Attention 壓高解析度運算成本。官方對照表（同款 kanana-2-1.3b-instruct＋patch merger、相同訓練評估條件）：medium 對 AIMv2、Perception Encoder、SigLIP2、Qwen3.5（300–415M 級），9 類別平均 55.62（對手 47.31–51.54）；tiny 對 MobileCLIP2、PE-Core、SigLIP2-base、Qwen3.5-0.8B（86–98M 級），平均 51.81（對手 44.20–49.62）。強項在文件與 grounding：KoOCRBench 86.80、CountBenchQA 79.88（對手最高 61.05）、RefCOCO 平均 76.14。
  * **解決痛點 / 推薦場景**：**解決了「開源 vision encoder 選擇少、訓 VLM 只能拿 CLIP／SigLIP 湊合」的痛點。** 舊方法：SigLIP／AIMv2 是通用對齊編碼器，韓文 OCR 與細粒度 grounding 偏弱；自己從頭訓 encoder 成本太高。甜點區：Kanana Open License 對自家服務開發營運免另取商業授權、transformers 一行載入，適合**要訓韓文／文件理解 VLM 的團隊**，以及**想換掉 SigLIP、試試原生解析度編碼器的研究者**。
  * **資源**：[🤗 HF 模型集](https://huggingface.co/collections/kakaocorp/kanana-2-vision-encoder)（[medium 426M](https://huggingface.co/kakaocorp/kanana-2-vision-encoder-medium)｜[tiny 98M](https://huggingface.co/kakaocorp/kanana-2-vision-encoder-tiny)；Kanana Open License）| [📝 官方部落格（韓文）](https://tech.kakao.com/posts/840)
  * **查證狀態**：基準皆為官方自測、未經第三方獨立驗證；「平均第一」不等於每項都贏（medium 的 MMBench-EN、WildVision、KoFoodQA 等為對手勝）。授權細節：自家服務開發營運免另取商業授權；但以 API／雲端轉售存取權、SI／on-premise 轉售、on-device 嵌入轉售需另向 Kakao 取得商業授權；散布須標示 Powered by Kanana。部落格為韓文，僅核實標題、作者、發布時間。

* **[FiNDR](https://github.com/demidovd98/findr)** `[CVPR 2026]` 🔥 `[無固定詞表]` `[細粒度識別]` `[推理增強LMM]` `[VLM名稱過濾]` `[視覺-語言原型耦合]`
  * **核心優勢**：**首個推理增強 LMM 的無固定詞表細粒度識別框架，先讓模型「給世界命名」，再用這些名字完成分類！** MBZUAI 團隊提出三階段全自動管線：(1) 推理型 LMM 從少量未標註發現集生成數據集級元信息（分類群、應區分的粒度、專家身份），再逐圖產生候選類名；(2) VLM 計算候選名文本嵌入與發現集圖像嵌入的平均余弦相似度，把「語言上成立」的名字過濾成「視覺上對得上」的名字；(3) 文本原型＋視覺原型（偽標註樣本增強平均）耦合成輕量多模態分類器，輸出人類可讀的細粒度類名。全程無預定義詞表、無人工標註、無監督訓練。
  * **解決痛點 / 推薦場景**：**徹底擺脫傳統細粒度識別「先等人工整理好類別名單」的前提假設。** 傳統方法連 zero-shot 都還要預先給候選類名，開放世界裡根本寫不出這份名單；舊的無詞表方法（FineR）則依賴僵硬大詞表或脆弱的多階段啟發式管線，誤差逐級傳遞。FiNDR 在 CUB-200、Stanford Cars、Stanford Dogs、Oxford Flowers、Oxford Pets 五個基準上刷新無詞表 SOTA，相對前代最高提升 18.8%，甚至超過使用人工 ground-truth 類名的 zero-shot 參考線——證明人工標籤表不是性能上限。極度適合**開放世界圖像分類**（野外物種監測、新品 SKU 上架、未知缺陷類別發現）、**冷啟動視覺系統**（每類僅需 3 張未標註圖即可啟動發現），以及**多正確名稱並存的場景**（拉丁學名 vs 俗名、地區市場命名差異）。
  * **資源**：[🐙 GitHub 官方源碼](https://github.com/demidovd98/findr) | [📄 arXiv 論文 (CVPR 2026)](https://arxiv.org/abs/2512.18897v1) | [📄 CVPR 2026 官方論文頁](http://openaccess.thecvf.com/content/CVPR2026/papers/Demidov_Thinking_Beyond_Labels_Vocabulary-Free_Fine-Grained_Recognition_using_Reasoning-Augmented_LMMs_CVPR_2026_paper.pdf)
  * **查證狀態**：原文表格：五數據集平均 cACC 67.9、sACC 70.6；vs E-FineR 的 cACC +9.5pp、sACC +4.3pp；Flowers-102 cACC 64.8→79.8、Pets-37 cACC 71.7→86.5；消融：加入 meta-category 後 Birds/Cars/Pets cACC +1.1/+2.1/+5.2pp；Qwen2.5-VL 顯式推理提示下 sACC 76.65，接近 Gemini2.5-Flash 內部推理的 78.04；視覺-文本原型混合係數 0.7。另原文把流程寫成四步，官方 repo 為三階段（發現→篩選→耦合＋推理）。


* **[EUPE (Efficient Universal Perception Encoder)](https://arxiv.org/pdf/2603.22387)** `[2026-03]` 🔥 `[通用視覺編碼器]` `[多任務聚合]` `[邊緣運算]`
  * **核心優勢**：**終結視覺基礎模型「嚴重偏科」的開源神作，單一輕量編碼器完美聚合 CLIP、DINO 與 SAM 的多領域超能力！** Meta Reality Labs 創新提出「先擴展再縮小」的兩階段蒸餾範式（先由巨型代理教師融合跨域知識，再固定解析度蒸餾給輕量學生模型），徹底突破了過往高效編碼器無法兼顧「全局語意理解」與「像素級密集預測」的瓶頸，各項基準測試效能全面輾壓 NVIDIA 的 RADIO 系列。
  * **解決痛點 / 推薦場景**：**完美解決了傳統電腦視覺專案為了應付不同任務，必須「同時掛載多個專家模型」導致記憶體爆滿、硬體算力消耗過大的致命痛點。** EUPE 的極致高效與統一的特徵空間，不僅是資源極度受限的**邊緣運算設備 (Edge AI)** 與**多任務工業視覺感知系統**的落地首選，更是為下一代**多模態大語言模型 (MLLM)** 裝上了一雙能同時看懂語意與幾何細節的「全能之眼」。
  * **資源**：[📄 arXiv 論文](https://arxiv.org/pdf/2603.22387)

* **[[Sapiens2]](https://github.com/facebookresearch/sapiens2)** `[2026-04-23]` 🔥 `[開源人體視覺霸主]` `[零依賴部署]` `[單文件架構]` `[4K高解析度]`
  * **核心優勢**：**打破多模型拼湊的工程噩夢，Meta Reality Labs 推出的次世代「人體視覺基礎模型」！** 採用 10 億張人體圖像預訓練、最大 5B 參數與原生 4K 解析度，一舉統籌 308 個全身關鍵點姿態估計、29 個部位分割、表面法線、3D 點圖與人體摳圖（Matting）五大密集預測任務。創新推出 `standalone/sapiens2.py` 單文件零依賴架構，只需 `torch` 與 `safetensors` 即可極速集成。
  * **解決痛點 / 推薦場景**：**完美解決了過去打造人體視覺應用時「必須拼湊五六個不同模型、依賴衝突不斷（如 mmcv/mmdet），且高解析度下細節嚴重失真」的工業級痛點。** 由於具備極致友善的工程封裝與卓越的跨任務遷移能力，極度適合創業公司和小團隊用來打造**健身動作精準評估**、**虛擬試衣體型擬合**、**無動捕服遊戲動捕**，以及**影視特效髮絲級自動摳圖**等高質量人體視覺應用。
  * **資源**：[🐙 GitHub](https://github.com/facebookresearch/sapiens2) | [📄 論文 (ICLR 2026)](https://arxiv.org/abs/2604.21681)

* **[[IMDD-1M]](https://github.com/)** `[2026-03]` 🔥
  * **核心優勢**：**引領工業 AOI 質檢邁向「從看見異常到理解缺陷」的百萬級多模態開源地基！** 入選 CVPR 2026。首創橫跨 63 個製造領域、涵蓋 421 類缺陷的 **124 萬張工業缺陷圖文對資料集**，徹底打破 MVTec AD 等傳統資料集僅數千張且缺乏語意結構的黑盒限制。架構採取「兩階段冷啟動策略」：第一階段在百萬圖文對上從頭訓練 860M 參數的**工業特化文本條件擴散 U-Net**，將工藝術語（如砂眼、拉傷、崩邊）與形貌、位置及嚴重程度完美融合成行業語言底座；第二階段直接凍結大底座，僅微調 45M 的 Mask2Former 輕量分割頭，確保大底座不被現場小樣本沖壞，且能反向按文本生成稀有瑕疵進行數據增強。
  * **解決痛點 / 推薦場景**：完美攻克傳統工業視覺檢測中「換了品項、光源或工位，原本訓練好的 YOLO 演算法與閾值突發性大崩潰」的產線老頑疾。 實測在每類僅 200 張圖的超低樣本「冷啟動設定」下已進入可用區間，多工業數據集平均分類準確率達 96.7%。在實戰落地中，極度適合作為**製造業跨工藝段（如焊接、熱處理、燒結）的柔性通用底座**，在新品項導入初期以極少工位數據適配上工，徹底斬斷動輒重頭煉丹的高昂部署成本。
  * **資源**：[📄 論文](https://www.google.com/search?q=https://arxiv.org/abs/2603.XXXXX) *(註：請依據學術檢索即時更正連結)* | [📝 深度解讀](https://mp.weixin.qq.com/s/6ombnL0b7sZI5AYOrGWuMg)

* **[[MAGIC]](https://github.com/SpatialAILab/MAGIC)** `[2026-03]` 🔥
  * **核心優勢**：**少樣本缺陷生成全新 SOTA，打通「學術優雅」與「產線現實」的擴散模型神作！** 入選 CVPR 2026 Findings。採取 Stable Diffusion inpainting 作為底座，疊加三大硬核組件：**GPP**（高斯提示擾動）在訓練與推理端同時施加噪訊，逼模型學出連續平滑的異常流形；**SAG**（空間自適應引導）打破全局固定引導權重，動態調度異常區紋理多樣性與背景保真度；**CAMA**（上下文感知掩碼對齊）引入 GeoAware-SC 語意匹配，讓缺陷精準落在瓶蓋、瓶身等合理位置，徹底解決少樣本過擬合魔咒。在 MVTec-AD、VisA 等四大指標資料集上刷新 KID 與分類準確度，平均暴漲 13.81 個百分點！
  * **解決痛點 / 推薦場景**：完美解決製造業品管中「缺陷樣本稀缺、無法靠 YOLO 為新品項硬攢成千上萬張標註圖」的致命痛點。 落地部署中最適合作為「離線高品質合成數據集工廠」，在產線換品項或更換模具早期，僅靠極少樣本即可量產出邊界case覆蓋率極高的真實缺陷圖，大幅縮減下游檢測器的訓練冷啟動週期。
  * **資源**：[🐙 GitHub](https://github.com/SpatialAILab/MAGIC) | [📄 論文](https://www.google.com/search?q=https://arxiv.org/abs/2408.13509v3) | [📝 深度解讀](https://mp.weixin.qq.com/s/6ombnL0b7sZI5AYOrGWuMg)

* **[[MoECLIP]](https://github.com/CoCoRessa/MoECLIP)** `[2026-03-29]` 🔥
  * **核心優賽**：**裝上一群分工明確的專家，解鎖零樣本異常檢測（ZSAD）全新工業級霸主！** 韓國延世大學發表於 CVPR 2026 的神作。採取「凍結 CLIP 主幹 + 引入 MoE 專家小隊」架構，首創進門 FOFS 正交子空間切分與出門 ETF Loss 最大等角分離兩道關卡，徹底逼出專家真分工，粉碎傳統 MoE 越學越像的內捲冗餘；搭配 PAA 鄰域聚合小模組，看一眼周圍鄰居，將破碎跨邊界的異常完美拼回，在工業缺陷與醫療影像等 14 個跨域資料集上強勢刷榜，圖級與像素級效能雙雙狂飆。
  * **解決痛點 / 推薦場景**：**完美攻克工業產線、倉儲、疏散通道等安防場景中「危險隱患樣本天生稀缺、無法提前枚舉攢成乾淨訓練集」的死結。** 繞開有監督模型每類需幾千張圖的常規打法，完全不靠隱患樣本，僅憑「正常 vs 異常」語義比對即可定位。實戰落地中極度適合做為排查系統中的「未知風險兜底網」，與負責枚舉已知隱患的有監督檢測器（如 YOLO）疊加協同，織出工業級柔性製造與智慧安防的零漏檢安全網。
  * **資源**：[🐙 GitHub](https://github.com/CoCoRessa/MoECLIP) | [📄 論文](https://arxiv.org/abs/2603.03101) | [📝 深度解讀](https://mp.weixin.qq.com/s/6ombnL0b7sZI5AYOrGWuMg)

* **[ViT (Vision Transformer)](https://github.com/google-research/vision_transformer)**
  * **技術意義**：Google 團隊將 NLP 領域的 Transformer 架構完美移植到視覺領域的開山之作，徹底改變了 CV 的發展軌跡。[📝 解析文章](https://zhuanlan.zhihu.com/p/445122996)

* **[Swin Transformer](https://github.com/microsoft/Swin-Transformer)**
  * **技術意義**：微軟開源。透過移動窗口 (Shifted Window) 機制，解決了 ViT 運算量過大與難以處理多尺度物件的問題，「用 CNN 的方式打敗了 CNN」。[📝 原理通俗解析](https://zhuanlan.zhihu.com/p/362690149)

* **[EfficientNetV2](https://github.com/d-li14/efficientnetv2.pytorch)**
  * **技術意義**：CNN 架構的極致優化版。透過神經架構搜尋 (NAS)，在極小的參數規模下達到了前所未有的準確度與訓練速度。[📝 更小更快的訓練解析](https://zhuanlan.zhihu.com/p/361873583)

---

## Document AI
**📄 Document AI (文檔理解與複雜排版解析)**

傳統 OCR 只能單純提取文字，但真實世界的文檔（如財報、發票、學術論文）充滿了複雜的表格與版面設計。本區塊收錄了從「版面分析」到「端對端解析」的核心基礎模型：

### 1. 端對端與無 OCR 解析框架 (End-to-End & OCR-Free)
跳過傳統的文字檢測與辨識步驟，直接將圖片轉化為結構化文本。

* **[Infinity-Parser2](https://github.com/infly-ai/INF-MLLM)** `[2026-05]` 🔥
  * **核心優勢**：**打破大廠閉源壟斷的文檔解析天花板，單一模型通吃六大任務的開源霸主！** 徹底拋棄傳統 OCR 繁瑣的「版面分析 + 表格辨識 + 文字提取」多階段 Pipeline。透過首創的「可驗證獎勵聯合強化學習」，一個端到端模型就能完美解析複雜雙欄排版、跨頁表格、甚至高難度的 LaTeX 數學公式與化學式。在權威 ParseBench 中，其 35B Pro 版得分 (74.3%) 強勢超越 Gemini-3-Pro，而 2B Flash 版更能以 1624 tokens/s 的極速狂飆。
  * **解決痛點 / 推薦場景**：**完美解決企業建置 RAG (檢索增強生成) 系統時「PDF 轉 Markdown 格式破碎、表格資料流失」的致命痛點。** 告別難以維護的舊式 OCR 工具鏈。Flash 版 (2B) 非常適合部署於算力受限的邊緣運算設備或高併發的 C 端應用；Pro 版 (35B) 則是打造**企業級私有知識庫**、**科研論文自動化歸檔**與**醫療/金融報表深度解析**的工業級清洗神器。
  * **資源**：[🐙 GitHub 官方源碼](https://github.com/infly-ai/INF-MLLM) | [🤗 HuggingFace 線上體驗](https://huggingface.co/spaces/infly/Infinity-Parser2-Demo)
  `[RAG前處理]` `[端到端解析]` `[超越Gemini]` `[極速推論]`

* **[Logics-Parsing (含 Omni/v2)](https://github.com/alibaba/Logics-Parsing)** `[2026-03]` 🔥
  * **核心優勢**：阿里開源的端對端 (End-to-End) 文件解析王者。採用單一模型架構，完全拋棄了傳統複雜的多階段 Pipeline。
  * **解決痛點**：能直接將圖片轉換為帶有邏輯標籤的「結構化乾淨 HTML」。不僅能看懂高難度的排版，連複雜的數理公式、甚至化學結構式都能智慧識別並精準轉成 SMILES 格式，是目前建立企業 RAG 知識庫的最強清洗方案。
* **Donut (2022)**：OCR-free Document Understanding Transformer。不依賴底層 OCR 引擎的文檔理解架構。[📄 arXiv:2111.15664](./donut.md)
* **Nougat (2023)**：Neural Optical Understanding for Academic Documents。Meta 推出的學術文獻解析神器，能完美處理論文中的數學公式與排版。[📄 arXiv:2308.13418](https://facebookresearch.github.io/nougat/)

### 2. 版面分析與視覺預訓練模型 (Layout Analysis & Pre-training)
* **LayoutParser (2021)**：基於深度學習的文檔版面分析統一工具包，提供強大的開箱即用 API。[📄 arXiv:2103.15348](./LayoutParser.md)
* **DiT (2022)**：Document Image Transformer。專為文檔影像設計的自監督預訓練模型，大幅提升下游任務效能。[📄 arXiv:2203.02378](./DiT.md)
* **TrOCR (2021)**：微軟提出的 Transformer-based OCR 模型，首創結合預訓練影像與語言模型的文字識別架構。[📄 arXiv:2109.10282](./TrOCR.md)

<details>
<summary><strong>📚 經典 LayoutLM 家族系列 (點擊展開)</strong></summary>
由微軟亞研院 (MSRA) 提出，開啟了圖文多模態文檔理解的新紀元。
<ul>
  <li><b>LayoutLM (2020)</b>: 首次將文字與版面位置 (Layout) 聯合預訓練。[📄 arXiv:1912.13318](./LayoutLM.md)</li>
  <li><b>LayoutLMv2 (2021)</b>: 引入視覺特徵的多模態預訓練升級版。[📄 arXiv:2012.14740](./LayoutLMv2.md)</li>
  <li><b>LayoutXLM (2021)</b>: 支援多語系的視覺化文檔理解大模型。[📄 arXiv:2104.08836](./LayoutXLM.md)</li>
  <li><b>LayoutLMv3 (2022)</b>: 統一文本與影像 Masking 機制的預訓練架構。[📄 arXiv:2204.08387](./LayoutLMv3.md)</li>
</ul>
</details>

### 3. 場景文字辨識 (Scene Text Recognition)
專門對付自然場景中形狀扭曲、光影複雜的文字辨識。
* **ABINet (2021)**：主打「像人類一樣閱讀」，結合語言模型進行視覺特徵的迭代糾錯。[📄 arXiv:2103.06495](./ABINet.md)
* **ABINet++ (2022)**：ABINet 的進化版，強化了文字定位與語言建模的交互深度。[📄 arXiv:2211.10578](./ABINet%2B%2B.md)
* **ABCNet v2 (2021)**：自適應貝茲曲線網路 (Adaptive Bezier-Curve Network)，專治任意形狀的彎曲文字與招牌。[📄 arXiv:2105.03620](./ABCNet_v2.md)
* **SVTR (2022)**：單一視覺模型的場景文字識別，捨棄了複雜的 RNN 架構，在推論速度與準確率上取得雙優。[📄 arXiv:2205.00159](./SVTR.md)

---

## DeepFake Detection
**🕵️‍♂️ 深度偽造與換臉偵測 (DeepFake Detection)**

隨著生成式 AI (AIGC) 的爆發，如何防範惡意的 AI 換臉與造假成為資安重頭戲。以下收錄 CVPR 2021 針對深度偽造偵測的三大經典防禦架構：

* **Multi-attentional Deepfake Detection**
  * **核心概念**：多重注意力機制。透過捕捉臉部不同區域（如五官邊緣、紋理）的微小竄改痕跡來提升偵測準確率。*(H. Zhao et al., CVPR 2021)*
* **Geometric Features**
  * **核心概念**：精確幾何特徵提取。分析臉部器官的幾何比例與邊緣連續性，藉此提升對抗各種偽造技術的穩健性 (Robustness)。*(Sun, Zekun et al., CVPR 2021)*
* **3D Decomposition**
  * **核心概念**：3D 臉部解構。將 2D 影像逆向分解為 3D 形狀、光照與紋理特徵，從物理立體空間的合理性中，找出換臉演算法的破綻。*(Xiangyu Zhu et al., CVPR 2021)*


## FAQ
**❓ 電腦視覺開發常見問題解答 (FAQ)**

**Q1: 工業 AOI 瑕疵樣本太少怎麼辦？**
A: 採用基於 PatchCore 的無監督異常檢測方案，僅需約 50-100 張「正常樣本」即可建立基準，檢出率可達 98% 以上。

**Q2: 邊緣運算 (Edge AI) 該選哪個物體偵測模型？**
A: 首選 YOLOv11 或 YOLO-NAS。在 Jetson Nano 級別設備上，INT8 量化後可維持 30 FPS 以上的即時偵測效能。

**Q3: 如何快速標註大量圖像分割資料集？**
A: 導入 SAM (Segment Anything) 作為輔助工具，點擊目標即可自動生成邊界，實測可節省 85% 以上的人工框選時間。

**Q4: 傳統 OCR 無法處理複雜表格怎麼解？**
A: 改用多模態大模型 (如 MinerU 或 DeepSeek-VL) 進行端到端解析，版面分析與文字提取的綜合準確率可提升至 96%。

**Q5: 虛擬數字人 (Digital Human) 的口型延遲可以多低？**
A: 結合最新的 3D Gaussian Splatting 與輕量化語音驅動模型，端到端的口型同步延遲已可穩定控制在 50ms 以內。

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@graph": [
    {
      "@type": "TechArticle",
      "mainEntityOfPage": {
        "@type": "WebPage",
        "@id": "https://deep-learning-101.github.io/Computer-Vision"
      },
      "headline": "2026 電腦視覺 (Computer Vision) 工業級模型資源彙整",
      "description": "一份詳盡的電腦視覺資源清單，涵蓋 AOI 瑕疵檢測、YOLOv11 目標偵測、高精度 OCR、擴散模型與 Edge AI 邊緣部署實戰指南。",
      "image": "https://raw.githubusercontent.com/Deep-Learning-101/TonTon/refs/heads/main/_includes/DL101-Logo.jpg",
      "author": {
        "@type": "Person",
        "name": "TonTon Huang Ph.D.",
        "url": "https://twman.org/"
      },
      "publisher": {
        "@type": "Organization",
        "name": "Deep Learning 101, Taiwan",
        "url": "https://deep-learning-101.github.io/"
      },
      "datePublished": "2026-03-29",
      "dateModified": "2026-07-28"
    },
    {
      "@type": "FAQPage",
      "mainEntity": [
        {
          "@type": "Question",
          "name": "傳統工業視覺 AOI 產線檢測過殺率過高，如何透過 AI 優化？",
          "acceptedAnswer": {
            "@type": "Answer",
            "text": "可導入少樣本 (Few-shot) 學習技術與多模態分析，突破傳統 AOI 的光影與形變瓶頸，在極少瑕疵樣本下精準訓練，提升產線良率並降低標註成本。"
          }
        }
      ]
    }
  ]
}
</script>