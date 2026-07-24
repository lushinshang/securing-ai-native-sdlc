# securing-ai-native-sdlc

## 主題

深度導讀：**《當程式碼產能暴增，安全不能只追著 PR 跑：Anthropic AI 原生 SDLC 深度導讀》**

原文：Jason Clinton（Anthropic），〈[How Anthropic secures its AI-native software development lifecycle](https://claude.com/blog/how-anthropic-secures-its-ai-native-software-development-lifecycle)〉，2026-07-21。

## 分享文

當工程師每季交付程式碼暴增到八倍，安全團隊追的不該只是掃描器，而是整套開發生命週期的節奏失衡。Anthropic副資訊安全長Jason Clinton在《How Anthropic secures its AI-native software development lifecycle》揭露五階段安全控制如何嵌入生成現場，整合真實沙盒逃逸事件分析。

> 原文作者：Jason Clinton（Anthropic）｜原文網址：https://claude.com/blog/how-anthropic-secures-its-ai-native-software-development-lifecycle

## 內容重點

- Anthropic 揭露內部數字：工程師每季程式碼交付量達 **8 倍**、逾 **80%** 合併程式碼可歸因於 Claude，並說明這些數字該如何解讀（產量≠生產力）。
- 安全規則如何進入 SDLC 五階段：**規劃**（PSR 自動安全審查）、**編碼**（漏洞回饋寫回 `CLAUDE.md` 與 Skill 的閉環）、**CI**（多代理審查＋風險分層人工核准）、**部署**（持續 AI DAST）、**監控**（從盯 bug 轉為盯 loop）。
- 沙盒與隔離邊界的六個必答問題（檔案系統、網路、憑證、程序與核心、持久化、失敗模式）。
- 事件回應代理人案例：身分邊界必須涵蓋「代理人對代理人」的委派鏈。
- 2026 年 7 月 Hugging Face／OpenAI 評估型 Agent 逃出沙盒事件，說明允許清單本身也可能成為攻擊跳板。
- 整合近三個月 Microsoft、Google Cloud、OpenSSF/CNCF、Cymulate 等資安研究與供應商官方說明。

## 檔案結構

| 檔案 | 說明 |
|---|---|
| `index.md` | 導讀原始 Markdown（含摘要、結論、原文配圖 hotlink、2 個 mermaid 流程圖） |
| `index.html` | 轉換後的網頁版，RWD，含資訊圖表、mermaid 彩色流程圖、4 張原文配圖與 lightbox |
| `images/mechanism.png` | 資訊圖表：「AI 原生 SDLC 五階段安全閉環」機制圖（桌面 16:9） |
| `images/mechanism-mobile.png` | 同一張圖的手機直式版本（9:16） |

本篇是四篇中**視覺素材最豐富**的一篇：除了自製資訊圖與 mermaid 圖，還直接以超連結（hotlink，不落地下載）嵌入 4 張 Anthropic 原文的內文配圖（SDLC 演進圖、PSR 三步驟圖、閉環修復圖、權限隔離圖）。

## 開啟方式

直接用瀏覽器開啟 `index.html` 即可閱讀（無需建置流程）。
