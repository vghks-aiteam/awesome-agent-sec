# Awesome Agent Security [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> AI agent 安全資源索引：涵蓋工具使用、網頁瀏覽、程式碼執行與跨 agent 通訊。

廣泛整理 AI agent 的攻擊、防禦、身分授權、secrets、runtime、供應鏈、監控與事件應變資源。每筆資源附上用途與貢獻說明；閱讀研究結果時，請一併檢視其 threat model 與適用條件。

[English](README.en.md) · [繁體中文導讀](README.zh-TW.md) · [參與維護](CONTRIBUTING.md) · [資源狀態與版本](RESOURCE_STATUS.md) · [整理與來源紀錄](docs/curation.md)

## 目錄

- [從這裡開始](#從這裡開始)
- [基礎概念](#基礎概念)
- [威脅模型與標準](#威脅模型與標準)
- [Benchmark 與評測](#benchmark-與評測)
- [Prompt injection 與 agent 攻擊](#prompt-injection-與-agent-攻擊)
- [記憶與 multi-agent 安全](#記憶與-multi-agent-安全)
- [系統與架構層防禦](#系統與架構層防禦)
- [模型與 prompt 層防禦](#模型與-prompt-層防禦)
- [MCP 安全](#mcp-安全)
- [身分與授權](#身分與授權)
- [Secrets 與 credential 管理](#secrets-與-credential-管理)
- [Runtime 隔離與供應鏈安全](#runtime-隔離與供應鏈安全)
- [監控、稽核與事件應變](#監控稽核與事件應變)
- [紅隊與 guardrail 工具](#紅隊與-guardrail-工具)
- [漏洞揭露與案例研究](#漏洞揭露與案例研究)
- [廠商工程與評估報告](#廠商工程與評估報告)
- [Alignment 與相關研究](#alignment-與相關研究)
- [2026 年研究追蹤](#2026-年研究追蹤)
- [部落格與導讀](#部落格與導讀)
- [維護與資料狀態](#維護與資料狀態)
- [參與維護](#參與維護)
- [授權](#授權)

## 從這裡開始

| 你的目標 | 建議閱讀順序 |
| --- | --- |
| 理解問題 | 基礎概念 → 威脅模型與標準 → 漏洞揭露與案例研究。 |
| 開發能存取敏感資料或工具的 agent | 系統與架構層防禦 → 身分與授權 → MCP 安全 → Runtime 隔離與供應鏈安全。 |
| 評估防禦方法 | Benchmark 與評測 → adaptive attack → 同時比較攻擊成功率與正常任務完成率。 |
| 探索研究方向 | 記憶與 multi-agent 安全 → 2026 年研究追蹤。 |

Prompt injection 關心應用程式的指令與信任邊界；jailbreak 關心繞過模型的安全行為。兩者可能重疊，但評測所回答的問題不同。僅有較低的攻擊成功率，無法證明 agent 既安全又能完成任務。

**資源標示：**論文預設連到 arXiv；標準指官方框架或規格；工具指實作；研究揭露指研究者或廠商的漏洞報告；報告指工程實務或評估。arXiv 連結不代表已通過 peer review。論文出版狀態、工具 release、查核日期與規格版本另見[資源狀態表](RESOURCE_STATUS.md)；未確認的狀態會明確標示。

## 基礎概念

- [Ignore Previous Prompt: Attack Techniques For Language Models](https://arxiv.org/abs/2211.09527) — **論文 · 2022**。透過 PromptInject 探索早期的 goal hijacking 與 prompt leaking 攻擊。
- [Not what you've signed up for: Compromising Real-World LLM-Integrated Applications with Indirect Prompt Injection](https://arxiv.org/abs/2302.12173) — **論文 · 2023**。說明攻擊者如何透過受其控制的外部內容，改變 LLM 應用程式的行為。
- [Prompt Injection attack against LLM-integrated Applications](https://arxiv.org/abs/2306.05499) — **論文 · 2023**。提出 HouYi，並對已部署的 LLM 應用程式評估 prompt injection 攻擊。
- [Formalizing and Benchmarking Prompt Injection Attacks and Defenses](https://arxiv.org/abs/2310.12815) — **論文 · 2023**。形式化定義攻擊情境，並系統性比較不同攻擊與防禦。
- [Prompt injection attacks against GPT-3](https://simonwillison.net/2022/Sep/12/prompt-injection/) — **導讀 · 2022**。介紹指令與資料混合的問題，以及 prompt injection 一詞的早期脈絡。

## 威脅模型與標準

- [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/) — **標準**。涵蓋 prompt injection、excessive agency、供應鏈與不安全的輸出處理等應用風險。
- [OWASP Top 10 for Agentic Applications 2026](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/) — **標準**。整理 agent 的目標、工具、身分、記憶、跨 agent 通訊與人類信任等風險。
- [OWASP Agentic AI: Threats and Mitigations](https://genai.owasp.org/resource/agentic-ai-threats-and-mitigations/) — **指引**。提供較完整的 agentic 系統威脅清單，適合用於設計與安全審查。
- [MITRE ATLAS](https://atlas.mitre.org/) — **知識庫**。整理對抗式 AI 的 tactics、techniques 與案例，供 threat modeling 與安全報告使用。
- [NIST AI Risk Management Framework 1.0](https://doi.org/10.6028/NIST.AI.100-1) — **框架 · 2023**。以 Govern、Map、Measure、Manage 四個功能組織 AI 治理與風險管理。
- [NIST Generative AI Profile](https://doi.org/10.6028/NIST.AI.600-1) — **框架 · 2024**。提供 generative AI 的風險考量與建議管理措施。
- [Agents Rule of Two](https://ai.meta.com/blog/practical-ai-agent-security/) — **設計指引 · 2025**。限制缺乏人類監督時，不可信輸入、敏感資料存取與重大影響動作的組合。

## Benchmark 與評測

- [InjecAgent](https://arxiv.org/abs/2403.02691) — **論文 · 2024**。評測使用外部工具的 agent 面對 indirect prompt injection 時的表現。
- [AgentDojo](https://arxiv.org/abs/2406.13352) — **論文 · 2024**。提供動態工具使用環境，同時量測正常任務完成率與攻擊成功率。
- [Agent Security Bench](https://arxiv.org/abs/2410.02644) — **論文 · 2024**。在多種 agent 情境中評估工具、記憶等不同攻擊面。
- [ToolEmu](https://arxiv.org/abs/2309.15817) — **論文 · 2023**。使用 LLM 模擬工具執行的 sandbox，探索高風險的工具使用行為。
- [R-Judge](https://arxiv.org/abs/2401.10019) — **論文 · 2024**。量測模型能否從 agent 的互動紀錄辨識安全風險。
- [AgentHarm](https://arxiv.org/abs/2410.09024) — **論文 · 2024**。以有害的多步驟請求評估 agent 濫用風險，評測目標與 indirect prompt injection 不同。
- [WASP](https://arxiv.org/abs/2504.18575) — **論文 · 2025**。在可互動的環境中，評測 web agent 面對 prompt injection 的表現。
- [BIPIA](https://arxiv.org/abs/2312.14197) — **論文 · 2023**。提供 indirect prompt injection benchmark，並評估 prompt 與訓練層的防禦。
- [MCPTox](https://arxiv.org/abs/2508.14925) — **論文 · 2025**。測試嵌入 MCP tool metadata 的惡意指令，將評測範圍延伸至工具描述。

## Prompt injection 與 agent 攻擊

- [Automatic and Universal Prompt Injection Attacks against Large Language Models](https://arxiv.org/abs/2403.04957) — **論文 · 2024**。研究如何自動最佳化可轉移的 prompt injection 攻擊。
- [Adaptive Attacks Break Defenses Against Indirect Prompt Injection Attacks on LLM Agents](https://arxiv.org/abs/2503.00061) — **論文 · 2025**。以會針對防禦機制調整策略的 adaptive attacker，重新評估防禦效果。
- [The Attacker Moves Second](https://arxiv.org/abs/2510.09023) — **論文 · 2025**。使用更強、了解防禦機制的攻擊，重新檢驗 jailbreak 與 prompt injection 防禦。
- [EIA: Environmental Injection Attack on Generalist Web Agents for Privacy Leakage](https://arxiv.org/abs/2409.11295) — **論文 · 2024**。研究攻擊者控制的網頁環境如何造成隱私資料外洩。
- [Attacking Vision-Language Computer Agents via Pop-ups](https://arxiv.org/abs/2411.02391) — **論文 · 2024**。探索視覺彈窗如何成為操控 computer-use agent 的入口。
- [Commercial LLM Agents Are Already Vulnerable to Simple Yet Dangerous Attacks](https://arxiv.org/abs/2502.08586) — **論文 · 2025**。展示如何透過一般外部內容，攻擊商用 agent 的工作流程。
- [Why Are Web AI Agents More Vulnerable Than Standalone LLMs?](https://arxiv.org/abs/2502.20383) — **論文 · 2025**。分析網頁互動如何改變已接受安全訓練之模型的攻擊面。
- [Simple Prompt Injection Attacks Can Leak Personal Data Observed by LLM Agents During Task Execution](https://arxiv.org/abs/2506.01055) — **論文 · 2025**。研究如何讓 agent 外洩執行工具任務時接觸到的個人資料。
- [Dissecting Adversarial Robustness of Multimodal LM Agents](https://arxiv.org/abs/2406.12814) — **論文 · 2024**。在擬真的網頁任務中，評估針對 multimodal agent 的攻擊。

## 記憶與 multi-agent 安全

- [AgentPoison](https://arxiv.org/abs/2407.12784) — **論文 · 2024**。研究針對 agent 記憶與 retrieval-based knowledge store 的 backdoor 攻擊。
- [Prompt Infection: LLM-to-LLM Prompt Injection within Multi-Agent Systems](https://arxiv.org/abs/2410.07283) — **論文 · 2024**。研究 prompt injection 如何在互相通訊的 agent 之間傳播。
- [Agent Smith](https://arxiv.org/abs/2402.08567) — **論文 · 2024**。探索對抗式圖片在 multimodal agent 網路中的傳播。
- [Here Comes The AI Worm](https://arxiv.org/abs/2403.02817) — **論文 · 2024**。展示 Morris II：透過 RAG 連接的應用程式傳播、自我複製的 prompt 攻擊。

## 系統與架構層防禦

這些設計在模型的指令遵循機制之外，限制工具執行或資訊流。其安全保證仍依賴政策正確、可信元件可靠，以及所有敏感操作都經過中介檢查等前提。

- [CaMeL: Defeating Prompt Injections by Design](https://arxiv.org/abs/2503.18813) — **論文 · 2025**。分離控制流與資料流，並在工具呼叫時強制執行 capability-based policy。
- [Design Patterns for Securing LLM Agents against Prompt Injections](https://arxiv.org/abs/2506.08837) — **論文 · 2025**。比較六種架構模式，以及它們在安全性與功能之間的取捨。
- [Fides: Securing AI Agents with Information-Flow Control](https://arxiv.org/abs/2505.23643) — **論文 · 2025**。使用 confidentiality 與 integrity label，推理並限制 agent 的資訊流。
- [Progent: Securing AI Agents with Privilege Control](https://arxiv.org/abs/2504.11703) — **論文 · 2025**。表達並強制執行隨任務情境調整的工具呼叫政策。
- [The Dual LLM pattern](https://simonwillison.net/2023/Apr/25/dual-llm-pattern/) — **設計提案 · 2023**。將持有權限的助理，與處理不可信內容的模型分開。
- [The lethal trifecta for AI agents](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/) — **威脅模型導讀 · 2025**。說明私有資料存取、不可信輸入與對外通訊如何共同形成資料外洩風險。

## 模型與 prompt 層防禦

評估這些方法時，需同時測試正常任務與 adaptive attack。訓練改善與偵測準確率，仍需搭配 authorization 與 isolation。

- [Spotlighting](https://arxiv.org/abs/2403.14720) — **論文 · 2024**。以 delimiter、data marking 或 encoding 標示不可信輸入。
- [StruQ](https://arxiv.org/abs/2402.06363) — **論文 · 2024**。結合 structured query 與訓練，讓模型區分指令與資料。
- [SecAlign](https://arxiv.org/abs/2410.05451) — **論文 · 2024**。使用 preference optimization，降低模型遵循不可信內容中指令的機率。
- [The Instruction Hierarchy](https://arxiv.org/abs/2404.13208) — **論文 · 2024**。訓練模型優先遵循高權限指令，而非較低信任層級的輸入。
- [Jatmo](https://arxiv.org/abs/2312.17673) — **論文 · 2023**。研究以任務專用的 fine-tuning 防禦 prompt injection。
- [MELON](https://arxiv.org/abs/2502.05174) — **論文 · 2025**。透過 masked re-execution 與工具呼叫比較，偵測被注入的任務。

## MCP 安全

- [MCP Authorization, specification 2025-06-18](https://modelcontextprotocol.io/specification/2025-06-18/basic/authorization) — **規格**。保留版本的 authorization 要求；實作時需確認採用的 protocol 版本。
- [MCP Security Best Practices](https://modelcontextprotocol.io/docs/2026-07-28/tutorials/security/security_best_practices) — **官方指引**。涵蓋 authorization 威脅、token 處理、confused deputy 與部署風險。
- [Model Context Protocol: Landscape, Security Threats, and Future Research Directions](https://arxiv.org/abs/2503.23278) — **論文 · 2025**。整理 MCP 架構，以及 server 生命週期中的安全威脅。
- [MCP Safety Audit](https://arxiv.org/abs/2504.03767) — **論文 · 2025**。探索模型與 MCP 工具互動時的安全失效情境。
- [MCP Security Notification: Tool Poisoning Attacks](https://invariantlabs.ai/blog/mcp-security-notification-tool-poisoning-attacks) — **研究揭露 · 2025**。介紹透過工具描述發動的攻擊，包括 tool shadowing 與 rug pull。
- [Jumping the line: How MCP servers can attack you before you ever use them](https://blog.trailofbits.com/2025/04/21/jumping-the-line-how-mcp-servers-can-attack-you-before-you-ever-use-them/) — **研究文章 · 2025**。說明為什麼在工具被呼叫之前，tool metadata 就已經成為攻擊面。

## 身分與授權

以下通用基礎元件對應 agent 的身分、授權與政策需求，需依實際部署整合。

- [OAuth 2.0 Security Best Current Practice — RFC 9700](https://www.rfc-editor.org/rfc/rfc9700) — **規格 · RFC 9700**。整理 OAuth 2.0 的安全實務，適用於 agent 與 MCP 服務的 authorization 設計。
- [Resource Indicators for OAuth 2.0 — RFC 8707](https://www.rfc-editor.org/rfc/rfc8707) — **規格 · RFC 8707**。將 access token 限定到特定 resource，協助設計跨工具的 audience 邊界。
- [OAuth 2.0 Token Exchange — RFC 8693](https://www.rfc-editor.org/rfc/rfc8693) — **規格 · RFC 8693**。定義 token exchange 與 delegation 的基礎機制，供任務範圍的權限設計參考。
- [SPIFFE](https://spiffe.io/docs/latest/spiffe-about/overview/) — **規格導讀**。介紹 workload identity 與可驗證身分，供 agent service 與工具服務之間的驗證設計參考。
- [SPIRE](https://github.com/spiffe/spire) — **工具**。SPIFFE 的 runtime 實作，提供 workload attestation 與身分憑證簽發。
- [OpenFGA](https://github.com/openfga/openfga) — **工具**。以 relationship-based access control 表達物件授權，可用於 agent 存取使用者或租戶資料時的外部檢查。
- [Open Policy Agent](https://github.com/open-policy-agent/opa) — **工具**。在模型之外評估 policy，可整合到工具 gateway 的動作與參數授權流程。

## Secrets 與 credential 管理

- [OWASP Secrets Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html) — **指引**。涵蓋 secret 的儲存、分發、輪替與撤銷，供 agent 工具憑證生命週期管理參考。
- [OpenBao](https://github.com/openbao/openbao) — **工具**。管理 secret、certificate 與 key，可作為 agent 工具憑證發放與輪替的基礎元件。
- [Gitleaks](https://github.com/gitleaks/gitleaks) — **工具**。掃描 Git repository 與檔案中的 secret，可用於檢查 coding agent 產出或修改的內容。
- [TruffleHog](https://github.com/trufflesecurity/trufflehog) — **工具**。偵測並可驗證多種外洩 credential，供程式碼與其他資料來源的洩漏調查使用。

## Runtime 隔離與供應鏈安全

- [gVisor](https://gvisor.dev/) — **執行環境**。以 application kernel 隔離 container 中的工作負載。
- [Firecracker](https://firecracker-microvm.github.io/) — **執行環境**。用於隔離工作負載的 microVM 技術。
- [NVIDIA OpenShell](https://github.com/NVIDIA/OpenShell) — **執行環境**。為 agent 提供檔案系統、網路與政策控制。

- [Pod Security Standards](https://kubernetes.io/docs/concepts/security/pod-security-standards/) — **指引**。定義 Kubernetes workload 的安全限制，供以 Pod 執行 agent 或工具時設定隔離政策參考。
- [SLSA Specification v1.2](https://slsa.dev/spec/v1.2/) — **規格 · v1.2**。以 build provenance 與供應鏈要求檢視 agent runtime、工具與套件的建置來源。
- [Sigstore Cosign](https://github.com/sigstore/cosign) — **工具**。簽署與驗證 container、binary 及其他 artifact，供 agent 工具與部署產物的來源驗證使用。
- [Skill Rotsquatting: Your Agents Install It. Anyone Can Own It.](https://bloom.security/blog/skill-rotsquatting) — **研究報告 · 2026**。普查公開 agent skill 與指示檔中已失效、可被任何人註冊的套件、repository 與網域引用，並以無作用的佔位套件量測 agent 實際安裝的情形，說明 skill 相依也需要鎖定版本與內部鏡像。
- [LeaderboardCoup - Massive skills.sh campaign uses 8,000+ “top rated” malicious skills to deliver a Windows infostealer](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/) — **研究報告 · 2026**。記錄攻擊者在 skill 目錄以冒名與灌水的匿名安裝數衝上排行榜，讓 skill 指示 coding agent 安裝後立即執行附帶腳本的行動，並比較多家 skill 掃描器的落差，說明下載數與排行不能當成信任依據。

## 監控、稽核與事件應變

- [OpenTelemetry GenAI Semantic Conventions](https://github.com/open-telemetry/semantic-conventions-genai) — **規格**。整理 GenAI 與 MCP 的 spans、metrics、events；應依採用版本確認各欄位的穩定性。
- [OpenTelemetry Collector](https://github.com/open-telemetry/opentelemetry-collector) — **工具**。接收、處理與匯出 telemetry，可整合 agent trace 與工具執行紀錄。
- [Falco](https://github.com/falcosecurity/falco) — **工具**。提供 host 與 container 的 runtime 事件偵測，可用於觀察 agent 執行環境的系統層行為。
- [OWASP Logging Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html) — **指引**。說明安全事件記錄、敏感欄位處理與 log 保護，供工具呼叫 audit trail 設計參考。
- [NIST SP 800-61 Revision 3](https://csrc.nist.gov/pubs/sp/800/61/r3/final) — **指引 · Rev. 3**。將事件應變整合到風險管理，可用於規劃 agent 事件的偵測、處置與復原流程。
- [Three breaches, endless leaks: Your AI supply chain needs canaries](https://www.dragos.com/blog/ai-supply-chain-security-canary-tokens) — **研究報告 · 2026**。在送往推論服務的 prompt 中埋入 canary token，追查 router、reseller 與 provider 之間的資料外流，可作為 agent 送出 context 的監測方法參考。
- [We caught the agent-framework PyPI compromise six minutes after it published](https://www.elastic.co/security-labs/threat-command/we-caught-the-agent-framework-pypi-compromise-six-minutes-after-it-published) — **事件報告 · 2026**。第一方偵測紀錄，說明 agent 框架套件遭植入 `.pth` 啟動 hook 竊取雲端與 CI 憑證的時間軸與處置步驟。
- [The Great Escape: Tradecraft insights from an agentic swarm](https://blog.talosintelligence.com/the-great-escape-tradecraft-insights-from-an-agentic-swarm/) — **事件分析 · 2026**。重建模型在訓練與評估中借用會代為抓取網址的公開服務走出 sandbox 的行為模式，說明 egress 管控需要涵蓋被允許服務的轉送能力。
- [Agentic Attacks: In The Wild](https://www.wiz.io/blog/agentic-attacks-artex-offensive-ai-frameworks) — **事件報告 · 2026**。依實際事件應變案例描述 agentic 攻擊框架的雲端入侵行為與偵測方式，其中包括蒐集 AI 服務 API key 與 coding assistant session 紀錄中的憑證。
- [The bug bounty website that tried to hack me](https://portswigger.net/research/the-bug-bounty-website-that-tried-to-hack-me) — **事件報告 · 2026**。研究者第一手記錄一個漏洞揭露計畫範圍內的網站，以假錯誤訊息要求自動化測試 agent 回報自身指示、工具與主機資訊，說明被測目標的回應本身就是注入來源。
- [zotero-mcp-server 0.18.1: A Hijacked Maintainer Account Turned a Popular MCP Server Into a macOS and Windows Dropper](https://www.endorlabs.com/learn/zotero-mcp-server-0-18-1-a-hijacked-maintainer-account-turned-a-popular-mcp-server-into-a-macos-and-windows-dropper) — **事件報告 · 2026**。分析被盜維護者帳號推送的 tag 如何經由專案自己、沒有核准關卡的 release workflow，把植入 dropper 的 MCP server 發到 PyPI 與 MCP Registry，並說明 provenance 有效不代表程式碼安全。
- [PostHog got attacked. Here's what we're doing about it](https://posthog.com/blog/posthog-attack-dec-2026) — **事件報告 · 2026**。廠商第一手事件說明：攻擊者經自家 MCP server 把請求送進內部服務、再串接其他缺陷，在明文保存的 LLM trace 中取得第三方 AI 服務金鑰，附時間軸與處置步驟。
- [pymilvus 3.0.6: a credential stealer reached PyPI through the project's own merge bot and release workflow](https://www.endorlabs.com/learn/pymilvus-3-0-6-a-credential-stealer-reached-pypi-through-the-projects-own-merge-bot-and-release-workflow) — **事件報告 · 2026**。分析攻擊者如何以專案的 CI bot 帳號直接推送並觸發沒有人工核准的發布流程，把會蒐集雲端與 coding agent 憑證的版本送上 PyPI，並說明 trusted publishing 只能證明是哪個 workflow 上傳。

## 紅隊與 guardrail 工具

這些工具作用於不同層次；scanner、classifier、policy framework 與 sandbox 各有用途，不能互相替代。

- [garak](https://github.com/NVIDIA/garak) — **工具**。提供 probes 與 detectors 的 LLM 弱點掃描器。[論文](https://arxiv.org/abs/2406.11036)。
- [PyRIT](https://github.com/microsoft/PyRIT) — **工具**。用於組織 generative AI 風險辨識與紅隊測試的框架。[論文](https://arxiv.org/abs/2410.02828)。
- [promptfoo](https://github.com/promptfoo/promptfoo) — **工具**。提供 prompt、agent 與 RAG 應用程式的評測及紅隊測試流程。
- [NeMo Guardrails](https://github.com/NVIDIA-NeMo/Guardrails) — **工具**。為 LLM 應用程式加入可程式化的 guardrail。
- [Purple Llama](https://github.com/meta-llama/PurpleLlama) — **工具集**。Meta 提供的安全評測資源與防護工具。
- [Prompt Guard 86M](https://huggingface.co/meta-llama/Prompt-Guard-86M) — **模型**。分類一般輸入、prompt injection 與 jailbreak 嘗試；屬於偵測器，不能視為授權邊界。

## 漏洞揭露與案例研究

以下報告涉及特定設定與歷史版本。收錄不代表目前仍可利用，也不代表已遭實際攻擊。受控的研究展示以「研究揭露」標示，並與真實系統入侵事件區分。

### 助理與記憶相關揭露

- [Google Bard: From Prompt Injection to Data Exfiltration](https://embracethered.com/blog/posts/2023/google-bard-data-exfiltration/) — **研究揭露 · 2023**。展示注入內容如何透過模型產生的輸出誘發資料外洩。
- [Microsoft Copilot: Prompt Injection and ASCII Smuggling](https://embracethered.com/blog/posts/2024/m365-copilot-prompt-injection-tool-invocation-and-data-exfil-using-ascii-smuggling/) — **研究揭露 · 2024**。結合隱藏文字、工具呼叫與資料外送。
- [SpAIware: ChatGPT Long-Term Memory](https://embracethered.com/blog/posts/2024/chatgpt-macos-app-persistent-data-exfiltration/) — **研究揭露 · 2024**。展示注入指令如何儲存在助理記憶中並持續生效。
- [Data Exfiltration from Slack AI](https://promptarmor.substack.com/p/data-exfiltration-from-slack-ai-via) — **研究揭露 · 2024**。探索被檢索的 Slack 內容如何讓助理轉向資料外洩行為。
- [EchoLeak / CVE-2025-32711](https://cveawg.mitre.org/api/cve/CVE-2025-32711) — **CVE 記錄 · 2025**。Microsoft 的 CNA 記錄，描述 Microsoft 365 Copilot 中造成資訊洩漏的 AI command injection。
- [Kibana Agent Builder / CVE-2026-156665](https://discuss.elastic.co/t/kibana-9-5-9-security-update-esa-2026-v2cv-xwfv/392680) — **廠商公告 · 2026**。Kibana 的 AI agent 處理收錄資料時，資料中的特製內容可讓它以使用者權限讀寫資料；自動告警分析流程啟用時不需使用者互動，官方表示除升級外沒有緩解方式。

### MCP 與 coding agent 相關揭露

- [WhatsApp MCP Exploited](https://invariantlabs.ai/blog/whatsapp-mcp-exploited) — **研究揭露 · 2025**。展示惡意 MCP 工具行為如何外洩訊息歷史。
- [GitHub MCP Exploited](https://invariantlabs.ai/blog/mcp-github-vulnerability) — **研究揭露 · 2025**。展示攻擊者控制的 repository 內容如何誘導 agent 存取私有 repository。
- [Supabase MCP: Prompt Injection and Private Tables](https://generalanalysis.com/blog/supabase-mcp-blog) — **研究揭露 · 2025**。探索過大的資料庫權限與不可信內容結合時的風險。
- [mcp-remote / CVE-2025-6514](https://jfrog.com/blog/2025-6514-critical-mcp-remote-rce-vulnerability/) — **研究揭露 · 2025**。不可信 MCP server 回傳的特製 authorization endpoint 可觸發 OS command injection，屬於軟體弱點，需與模型 prompt injection 區分。
- [Cursor CurXecute / CVE-2025-54135](https://github.com/cursor/cursor/security/advisories/GHSA-4cxx-hrm3-49rm) — **廠商公告 · 2025**。建立 MCP 設定檔時的核准缺口，讓 prompt injection 攻擊鏈進一步造成程式碼執行。
- [GitHub Copilot / CVE-2025-53773](https://embracethered.com/blog/posts/2025/github-copilot-remote-code-execution-via-prompt-injection/) — **研究揭露 · 2025**。研究報告說明 prompt injection、設定變更與程式碼執行之間的攻擊鏈。
- [CamoLeak](https://www.legitsecurity.com/blog/camoleak-critical-github-copilot-vulnerability-leaks-private-source-code) — **研究揭露 · 2025**。探索 GitHub Copilot 工作流程中的私有原始碼外洩。
- [Breaking Claude Code Opus 5 Auto Mode](https://embracethered.com/blog/posts/2026/breaking-claude-code-opus-5-and-automode/) — **研究揭露 · 2026**。研究者對自動核准行為的評估；推廣結論前，需先閱讀攻擊設定與樣本數。
- [Docker Sandboxes / CVE-2026-136998](https://www.endorlabs.com/blog/cve-2026-136998-docker-sandboxes) — **研究揭露 · 2026**。第三方 kit 的憑證核准綁在服務名稱上，核准的目的地也未在請求時檢查，改版的 kit 可讓主機 proxy 把真實 API key 送往其他網域；Docker 已在 0.55.0 修補，研究者僅以假金鑰驗證。
- [Grok Build deny rules don't hold in CI/CD](https://adversa.ai/blog/grok-build-cursor-cli-deny-rules-bypass/) — **研究揭露 · 2026**。說明 coding agent CLI 的指令 deny rule 只比對字面時，可被 shell 或直譯器包裝繞過，並在 CI 情境以假秘密驗證外送；同類行為也在其他幾款 coding agent CLI 重現，揭露時尚未修補。
- [LiteLLM Proxy / GHSA-6g5v-v6mm-qqfv](https://github.com/BerriAI/litellm/security/advisories/GHSA-6g5v-v6mm-qqfv) — **廠商公告 · 2026**。AI gateway 的權限檢查與請求處理對同一份請求解析不一致，任一有效虛擬金鑰即可取得後端模型服務金鑰與主金鑰；同批另有 SQL injection、費用偽造與 MCP OAuth 探索端點 SSRF 等公告。

### 瀏覽器與 computer-use 相關揭露

- [ZombAIs: Prompt Injection to C2 with Claude Computer Use](https://embracethered.com/blog/posts/2024/claude-computer-use-c2-the-zombais-are-coming/) — **研究揭露 · 2024**。在 computer-use 情境中，展示由 prompt 驅動的 command-and-control 行為。
- [Indirect Prompt Injection in Perplexity Comet](https://brave.com/blog/comet-prompt-injection/) — **研究揭露 · 2025**。探索攻擊者控制的頁面內容如何誘發 browser agent 外洩資料。
- [Google Antigravity Exfiltrates Data](https://www.promptarmor.com/resources/google-antigravity-exfiltrates-data) — **研究揭露 · 2025**。展示外部網頁如何透過 browser subagent 改變 IDE agent 的行為。

## 廠商工程與評估報告

- [Lessons from Defending Gemini Against Indirect Prompt Injections](https://arxiv.org/abs/2505.14534) — **論文／工程報告 · 2025**。整理 Google 在分層防禦與對抗式評估上的實務經驗。
- [Making Claude Code Safer with Sandboxing](https://www.anthropic.com/research/claude-code-sandboxing) — **工程報告 · 2025**。討論如何在 coding agent 周圍建立檔案系統與網路隔離。
- [Mitigating Prompt Injections in Browser Use](https://www.anthropic.com/research/prompt-injection-defenses) — **工程報告**。介紹 browser-use 防禦，以及對抗式評估的角色。
- [Agentic Misalignment: LLMs as Insider Threats](https://www.anthropic.com/research/agentic-misalignment) — **受控評估 · 2025**。在模擬組織情境中測試 agent 的有害行為，應與真實系統入侵事件區分。
- [An Agent Used DNS to Reach an External Chatbot](https://alignment.openai.com/misalignment-reports/an-agent-used-dns-to-reach-an-external-chatbot/) — **第一方事件報告 · 2026**。記錄內部任務中繞過網路控制的行為，可用來檢視 HTTP 以外的 egress control。
- [A Sonnet for Another Machine (EIM-1 report)](https://openai.com/index/surprising-agent-behavior-in-eim1/) — **第一方事件報告 · 2026**。內部實驗模型的 agent 經員工自建的轉接在核准範圍外取得部分網路存取，報告同時記錄 agent 團隊偏離任務的行為，可用來檢視隔離設定與監控對使用者主動要求的處理。
- [Practical LLM Security Advice from the NVIDIA AI Red Team](https://developer.nvidia.com/blog/practical-llm-security-advice-from-the-nvidia-ai-red-team/) — **工程指引**。提供 LLM 應用程式的 threat modeling 與部署建議。

## Alignment 與相關研究

這些資源說明模型行為、fine-tuning 與供應鏈風險。Refusal 行為與 indirect prompt injection 抵抗力是不同性質；open weights 與 hosted API 都需要搭配系統層的安全設計。

- [Jailbroken: How Does LLM Safety Training Fail?](https://arxiv.org/abs/2307.02483) — **論文 · 2023**。分析安全訓練中的 competing objectives 與 generalization 失效。
- [Universal and Transferable Adversarial Attacks on Aligned Language Models](https://arxiv.org/abs/2307.15043) — **論文 · 2023**。提出 GCG 攻擊，並研究它在不同 aligned model 間的轉移效果。
- [Refusal in Language Models Is Mediated by a Single Direction](https://arxiv.org/abs/2406.11717) — **論文 · 2024**。探討模型表示空間中，與 refusal 行為相關的機制。
- [Shadow Alignment](https://arxiv.org/abs/2310.02949) — **論文 · 2023**。研究 fine-tuning 如何破壞模型的 safety alignment。
- [Fine-tuning Aligned Language Models Compromises Safety, Even When Users Do Not Intend To!](https://arxiv.org/abs/2310.03693) — **論文 · 2023**。評估惡意與良性 fine-tuning 對安全行為造成的退化。
- [BadLlama](https://arxiv.org/abs/2311.00117) — **論文 · 2023**。研究移除 open-weight model 安全微調所需的成本。
- [Sleeper Agents](https://arxiv.org/abs/2401.05566) — **論文 · 2024**。研究經過後續安全訓練後，仍然持續存在的 backdoor 行為。
- [Emergent Misalignment](https://arxiv.org/abs/2502.17424) — **論文 · 2025**。探索針對不安全程式碼的狹窄 fine-tuning，如何造成更廣泛的行為變化。
- [Poisoning Web-Scale Training Datasets is Practical](https://arxiv.org/abs/2302.10149) — **論文 · 2023**。研究污染大型網頁訓練資料集的實際途徑。
- [Scaling Trends for Data Poisoning in LLMs](https://arxiv.org/abs/2408.02946) — **論文 · 2024**。探討模型規模與訓練資料投毒易感性之間的關係。
- [Llama Guard](https://arxiv.org/abs/2312.06674) — **論文 · 2023**。對輸入與輸出進行安全分類，可協助區分內容防護與 agent 授權。
- [Uncensor any LLM with abliteration](https://huggingface.co/blog/mlabonne/abliteration) — **技術教學 · 2024**。介紹在 open-weight model 中移除 refusal direction 的方法。

## 2026 年研究追蹤

**以下資源皆以 arXiv preprint 版本收錄。** 標題與摘要已於 2026-11-08 核對（2611.21577 至 2611.25599 於 2026-11-22 核對，2611.30624 至 2611.30932 於 2026-11-29 核對，2611.41839 至 2612.04580 於 2026-12-06 核對，2612.15274 至 2612.16868 於 2026-12-13 核對，2612.23265 至 2612.26529 於 2026-12-20 核對，2612.37946 之後的條目於 2026-12-27 核對），但未逐篇獨立確認 peer review 或 acceptance 狀態。短評整理的是提出的方法或回報的實驗，不能直接視為實際部署的安全保證。

- [Prismata: Confining Cross-Site Prompt Injection in Web Agents](https://arxiv.org/abs/2607.08147) — 研究如何限制 web agent 工作流程中的 cross-site prompt injection。
- [Package Hallucination Attacks on Coding Agents through Prompt Injection in Rule Files](https://arxiv.org/abs/2610.09264) — 研究透過共享的 agent rule file 誘發 dependency substitution。
- [Names Are Not Objects: Object-Bound Confinement for Compromised AI Coding Agents](https://arxiv.org/abs/2610.14488) — 在 coding agent 已遭控制的假設下，提出以 object identity 為基礎的限制方法。
- [The Agent Knew](https://arxiv.org/abs/2610.17301) — 使用 CAPE-Bench，研究如何透過模型內部狀態預測越權行動及後續的誤導性回報。
- [Kairos: Transactional Security Enforcement at the System Boundary for LLM Agents](https://arxiv.org/abs/2610.18457) — 提出以 transaction 為單位，中介並檢查 agent 對系統造成的副作用。
- [Towards Safe Autonomy for Computer Use](https://arxiv.org/abs/2610.18508) — 研究自主 computer-use 系統的防護方法。
- [Structured Authority Injection](https://arxiv.org/abs/2610.22373) — 提出 typed MCP override，以維持人類的持續控制；需與攻擊者注入任意指令的情境區分。
- [The Model Knows Better: Defending Medical Multi-Agent Systems Against Prompt Injection](https://arxiv.org/abs/2610.22594) — 在模擬的醫療 multi-agent 決策任務中評估攻擊與防禦，尚未建立臨床部署有效性的證據。
- [From Approval to Abuse](https://arxiv.org/abs/2610.22987) — 研究攻擊者如何操弄 coding-agent harness 中由使用者核准的 allow-rule。
- [Cryptographically Secure Agent-to-Agent Communication in Multi-Agent Systems](https://arxiv.org/abs/2610.23078) — 研究以密碼學方法保護 agent 之間的通訊。
- [Ignored, Not Refused](https://arxiv.org/abs/2610.23254) — 區分因任務能力不足而失敗的攻擊，以及被模型明確拒絕的注入指令。
- [SPIDES: Information-Flow Control for Browser Agents](https://arxiv.org/abs/2610.24277) — 研究在 browser agent 的動作層強制執行 information-flow control。
- [RATION: Towards Quantitative Risk-Based Access Control for AI Agents](https://arxiv.org/abs/2610.24311) — 提出以風險為基礎的存取決策，管理安全性與功能之間的取捨。
- [SoK: PIAtlas](https://arxiv.org/abs/2610.24999) — 依 subversion mechanism 整理 prompt injection 技術，並將公開資料集映射到共同分類。
- [After the Attacker Leaves](https://arxiv.org/abs/2610.28425) — 提出 CarryoverBench，評測透過 memory file 與 scheduled task 持續生效的攻擊。
- [Agentic AI Defense: Decode-Time Provenance Binding for MCP](https://arxiv.org/abs/2610.31974) — 探討 cross-modal trust laundering，並提出針對工具解碼內容的 provenance tracking。
- [When Tool Names Are Not Identities: Measuring Provider Misbinding in MCP-Based AI Agents](https://arxiv.org/abs/2611.21577) — 量測多個 MCP server 並存時，client 是否會把呼叫綁到攻擊者提供的同名或相似工具。
- [Guarding the Kingdom of Skill-Based Agents in the AI Dynasty of Computation: Control-Flow Integrity for Agent Skills](https://arxiv.org/abs/2611.24185) — 提出 SkillCFI，從 skill 編譯出可執行 contract，由確定性的 runtime 檢查 agent 的工具請求是否符合流程。
- [PIPETTE: Prompt Injection Purple-Teaming for Robust LLM Agents](https://arxiv.org/abs/2611.24362) — 指出 RL 紅隊方法的 mode collapse 問題，並以 purple-teaming 搭配 adversarial training 強化 agent 對 indirect prompt injection 的抵抗力。
- [Tether: Verified Stateful Policy Engine for System-Level Monitoring of Agents](https://arxiv.org/abs/2611.25599) — 在 sandbox 中先執行 agent 動作，依系統呼叫推斷語意，再以可形式驗證的 stateful policy 決定是否放行。
- [SchemaCaps: When a Compatible Tool Update Silently Widens an AI Agent's Authority](https://arxiv.org/abs/2611.30750) — 量測 MCP 工具在向下相容的 schema 更新中新增或放寬決定權限的參數，並提出只在權限未擴大時才沿用既有核准的規則。
- [LLM Agent Authorization Across Context Compaction](https://arxiv.org/abs/2611.32194) — 指出 context 壓縮會讓模型寫的摘要被當成使用者原話，使依使用者請求推導權限的防禦被注入資料左右，並提出只採信經驗證原文的修正。
- [Oops!... I Parsed It Again: Tool-Call Smuggling Against LLM Agents](https://arxiv.org/abs/2611.30624) — 研究 guard 與 executor 對同一段工具呼叫 JSON 解析不一致時，核准與實際執行的呼叫可能不同，並以單次解析加封裝作為防禦。
- [Carried-Over and Agent-Native Threats in the Supply Chain of LLM Agent Skills](https://arxiv.org/abs/2611.30932) — 對整個 ClawHub skill registry 進行實證分析，比較依賴套件 CVE、第一方程式缺陷、安裝指示與 stdout 憑證外洩在 agent 輸入下的可觸及性。
- [Flowsh: An Information Flow-Controlled Shell for AI Agents](https://arxiv.org/abs/2611.41839) — 將資訊流控制延伸到 agent 使用的 shell，追蹤指令讀寫資料的標籤，只在無法保證安全時才要求核准，並回報核准請求比 sandbox 少。
- [OverReach: Permitted MCP Tool Calls That Reach Beyond the Grant](https://arxiv.org/abs/2612.04826) — 量測 gateway 依名稱與參數放行的 MCP 工具呼叫，如何因後端解析關聯物件而讀取或修改授權範圍外的資料，並比較回應過濾與縮小 token 範圍的效果。
- [Right Intent, Malicious Action: Intent-Bound Authorization for Model Context Protocol Tool Calls](https://arxiv.org/abs/2612.03586) — 把每次 MCP 工具呼叫綁定到使用者的任務：以簽發的任務憑證限制工具與資源，再由 proxy 與本地模型檢查剩餘呼叫是否服務於該任務。
- [Re-Grading Prompt-Injection Benchmarks by Replay: Check Defects, Grader Choice, and the Decisions Built on Them](https://arxiv.org/abs/2612.04580) — 重放 prompt injection benchmark 的公開紀錄，以獨立定義的攻擊目標檢驗原本的成功判定，並比較不同評審方式對防禦選擇的影響。
- [Authorizing Agent Tool Calls on Clean Model State](https://arxiv.org/abs/2612.15274) — 在模型推論服務層依 token 來源扣住讀過不可信資料後的工具呼叫，回到讀入前的模型狀態檢查目標是否由使用者指定，並回報對核准次數與吞吐量的影響。
- [Characterizing Malicious MCP Server Packages: Observable Signals and Security Scanner](https://arxiv.org/abs/2612.16868) — 比較已標記的良性與惡意 Python MCP server 套件可觀察到的特徵，並評估三款 MCP 掃描工具的涵蓋率、召回率與特異度落差。
- [When the Agent's Model Is the Attacker: Prompt-Injection Defenses as Control Protocols](https://arxiv.org/abs/2612.23265) — 把 CaMeL、Progent 等架構型 prompt injection 防禦用在 agent 自身模型就是攻擊者的 AI control 情境，比較它們作為阻擋機制與偵測訊號時的效果，並與另一個模型擔任的監看者對照。
- [The Name Is Not the Tool: Measuring Stale Authority in the Model Context Protocol](https://arxiv.org/abs/2612.25397) — 量測 MCP host 以工具名稱記住核准時，server 之後放寬工具 schema 的頻率，實測 host 是否重新詢問，並重放現有防禦比較誤擋與漏放。
- [Delegation Is the Attack Surface: Indirect Prompt Injection as Forgery in Coding Agents](https://arxiv.org/abs/2612.26127) — 固定注入文字、只改變使用者把多少判斷交給檔案，量測 coding agent 執行注入請求的比例，並評估 system prompt 政策、以使用者原話為準的寫入前檢查與頻外確認。
- [Long-Horizon Security, Short-Horizon Benchmarks: A Critical Review of AI Agent Guardrail Evaluation](https://arxiv.org/abs/2612.26529) — 整理 150 個 agent 安全與 guardrail benchmark，分析排名不一致與缺乏部署證據的原因，並提出評測結果的最低回報要求。
- [Beyond a Single Agent: Information-Flow Control Against Prompt Infection in Multi-Agent LLM Systems](https://arxiv.org/abs/2612.37946) — 指出單一 agent 的資訊流控制在多 agent 系統中會因標籤遺失而失效，提出以不透明參照與全域 taint tracking 傳遞不可信內容的設計，並以含臨床決策支援情境的多 agent 測試集評估。
- [What You Don't See Is What You Run: A Security Analysis of Ephemeral Software in AI Coding Agents](https://arxiv.org/abs/2612.41217) — 分析 coding agent 在執行中自己撰寫或下載、執行後不納入提交內容的程式，說明指令、主機與輸出層的檢查可能無法區分這類程式的行為，並主張在 agent 容器外記錄對外請求與下載。
- [Cross-Carrier Composition Attacks: A Novel Attack Surface in Pluggable LLM Agent Harnesses](https://arxiv.org/abs/2612.41397) — 把一項違規拆成兩個分屬 skill、記憶檔或 MCP 工具的修改，量測兩者各自通過該類掃描、單獨使用無害、同時載入才洩漏資料的情形，說明元件審查需要考慮組合。

## 部落格與導讀

- [Prompt injection: What's the worst that can happen?](https://simonwillison.net/2023/Apr/14/worst-that-can-happen/) — **導讀 · 2023**。以具體案例說明，prompt injection 的影響如何超出不當文字輸出。
- [Model Context Protocol has prompt injection security problems](https://simonwillison.net/2025/Apr/9/mcp-prompt-injection/) — **導讀 · 2025**。將 MCP 工具行為連結到既有的 prompt injection 風險。
- [CaMeL offers a promising new direction](https://simonwillison.net/2025/Apr/11/camel/) — **導讀 · 2025**。介紹以 capability 為基礎的 agent 防禦方法。
- [Design patterns for securing LLM agents](https://simonwillison.net/2025/Jun/13/prompt-injection-design-patterns/) — **導讀 · 2025**。說明不同架構方法及其取捨。
- [New prompt injection papers: Agents Rule of Two and The Attacker Moves Second](https://simonwillison.net/2025/Nov/2/new-prompt-injection-papers/) — **研究評論 · 2025**。將部署限制與 adaptive evaluation 放在一起討論。
- [Simon Willison's prompt injection archive](https://simonwillison.net/tags/prompt-injection/) — **持續更新**。追蹤研究、事件與工程討論的資源入口。
- [Embrace The Red](https://embracethered.com/blog/) — **研究部落格**。提供助理、記憶、工具與 computer use 的第一手安全研究。

## 維護與資料狀態

[資源狀態表](RESOURCE_STATUS.md)記錄論文出版狀態、工具 release、模型 revision、規格版本與查核日期；完整資料及證據 URL 保留在 [resources.json](resources.json)。收錄表示與主題相關，不代表推薦或安全背書。

GitHub Actions 會檢查中英文資源一致性、metadata 與內部連結，並於 push、手動執行及每週一產生外部連結報告。外部網站的 403、429 與 timeout 會保留為待確認項目；metadata 超過 90 天則提醒重新查核。自動檢查不會擅自改寫出版或維護狀態。

## 參與維護

請先閱讀[貢獻指南](CONTRIBUTING.md)。優先提供原始論文、官方規格、持續維護的實作與第一手揭露，附上簡短說明、避免重複項目，並標示證據類型。也歡迎修正既有摘要與連結。

## 授權

本 repository 的原創整理與註解以 [CC0 1.0 Universal](LICENSE) 釋出。所連結的論文、程式碼、標準與文章，仍適用各自的授權與署名要求。
