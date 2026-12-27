# Awesome Agent Security [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A broad resource index for AI agent security across tools, browsing, code execution, and inter-agent communication.

Resources on agent attacks, defenses, identity, secrets, runtimes, supply chains, monitoring, and incident response. Each entry explains what it contributes; research results should be read within their stated threat models.

[繁體中文首頁](README.md) · [繁體中文導讀](README.zh-TW.md) · [Contributing](CONTRIBUTING.md) · [Resource status and versions](RESOURCE_STATUS.md) · [Curation and source notes](docs/curation.md)

## Contents

- [Start here](#start-here)
- [Foundations](#foundations)
- [Threat models and standards](#threat-models-and-standards)
- [Benchmarks and evaluation](#benchmarks-and-evaluation)
- [Prompt injection and agent attacks](#prompt-injection-and-agent-attacks)
- [Memory and multi-agent security](#memory-and-multi-agent-security)
- [System and architectural defenses](#system-and-architectural-defenses)
- [Model and prompt defenses](#model-and-prompt-defenses)
- [MCP security](#mcp-security)
- [Identity and authorization](#identity-and-authorization)
- [Secrets and credentials](#secrets-and-credentials)
- [Runtime isolation and supply-chain security](#runtime-isolation-and-supply-chain-security)
- [Monitoring, audit and incident response](#monitoring-audit-and-incident-response)
- [Red teaming and guardrails](#red-teaming-and-guardrails)
- [Vulnerability disclosures and case studies](#vulnerability-disclosures-and-case-studies)
- [Vendor engineering and evaluation reports](#vendor-engineering-and-evaluation-reports)
- [Alignment and adjacent research](#alignment-and-adjacent-research)
- [2026 research watchlist](#2026-research-watchlist)
- [Blogs and explainers](#blogs-and-explainers)
- [Maintenance and metadata](#maintenance-and-metadata)
- [Contributing](#contributing)
- [License](#license)

## Start here

| Goal | Reading route |
| --- | --- |
| Understand the problem | Foundations → threat models → vulnerability disclosures. |
| Build an agent with sensitive data or tools | Architectural defenses → identity and authorization → MCP security → runtime isolation. |
| Evaluate a defense | Benchmarks → adaptive attacks → compare attack success with legitimate task completion. |
| Explore research directions | Memory and multi-agent security → 2026 research watchlist. |

Prompt injection concerns an application's instruction and trust boundaries. Jailbreaking concerns bypassing model safety behavior; the two can overlap, but their evaluations answer different questions. A low attack success rate alone does not establish that an agent is secure or useful.

**Reading labels:** Paper = research manuscript, linked to arXiv unless stated otherwise; standard = official framework or specification; tool = implementation; disclosure = a researcher's or vendor's vulnerability report; report = engineering account or evaluation. An arXiv link does not establish peer review. Publication status, tool releases, check dates, and specification versions are recorded in the [resource status table](RESOURCE_STATUS.md); unverified states are explicit.

## Foundations

- [Ignore Previous Prompt: Attack Techniques For Language Models](https://arxiv.org/abs/2211.09527) — **Paper · 2022.** Early exploration of goal hijacking and prompt leaking through PromptInject.
- [Not what you've signed up for: Compromising Real-World LLM-Integrated Applications with Indirect Prompt Injection](https://arxiv.org/abs/2302.12173) — **Paper · 2023.** Explains how attacker-controlled external content can redirect an LLM application's behavior.
- [Prompt Injection attack against LLM-integrated Applications](https://arxiv.org/abs/2306.05499) — **Paper · 2023.** Introduces HouYi and evaluates injection attacks against deployed applications.
- [Formalizing and Benchmarking Prompt Injection Attacks and Defenses](https://arxiv.org/abs/2310.12815) — **Paper · 2023.** Formalizes the attack setting and systematically compares attacks and defenses.
- [Prompt injection attacks against GPT-3](https://simonwillison.net/2022/Sep/12/prompt-injection/) — **Explainer · 2022.** An early account of the instruction-versus-data problem and the prompt injection terminology.

## Threat models and standards

- [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/) — **Standard.** Application risks including prompt injection, excessive agency, supply chains, and unsafe output handling.
- [OWASP Top 10 for Agentic Applications 2026](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/) — **Standard.** Agent-specific risks involving goals, tools, identities, memory, inter-agent communication, and human trust.
- [OWASP Agentic AI: Threats and Mitigations](https://genai.owasp.org/resource/agentic-ai-threats-and-mitigations/) — **Guidance.** A broader threat inventory for designing and reviewing agentic systems.
- [MITRE ATLAS](https://atlas.mitre.org/) — **Knowledge base.** Adversarial AI tactics, techniques, and case studies for threat modeling and reporting.
- [NIST AI Risk Management Framework 1.0](https://doi.org/10.6028/NIST.AI.100-1) — **Framework · 2023.** Governance and risk management through Govern, Map, Measure, and Manage.
- [NIST Generative AI Profile](https://doi.org/10.6028/NIST.AI.600-1) — **Framework · 2024.** Generative AI risk considerations and suggested risk management actions.
- [Agents Rule of Two](https://ai.meta.com/blog/practical-ai-agent-security/) — **Design guidance · 2025.** Restricts the combination of untrusted inputs, sensitive access, and consequential actions without human oversight.

## Benchmarks and evaluation

- [InjecAgent](https://arxiv.org/abs/2403.02691) — **Paper · 2024.** Indirect prompt injection benchmark for agents using external tools.
- [AgentDojo](https://arxiv.org/abs/2406.13352) — **Paper · 2024.** Dynamic tool-use environments for measuring both legitimate task completion and attack success.
- [Agent Security Bench](https://arxiv.org/abs/2410.02644) — **Paper · 2024.** Evaluates multiple attack surfaces, including tools and memory, across agent scenarios.
- [ToolEmu](https://arxiv.org/abs/2309.15817) — **Paper · 2023.** Uses an LLM-emulated sandbox to investigate risky tool-use behavior.
- [R-Judge](https://arxiv.org/abs/2401.10019) — **Paper · 2024.** Measures whether models recognize safety risks in agent interaction records.
- [AgentHarm](https://arxiv.org/abs/2410.09024) — **Paper · 2024.** Evaluates agent misuse through harmful multi-step requests; distinct from indirect prompt injection testing.
- [WASP](https://arxiv.org/abs/2504.18575) — **Paper · 2025.** Benchmarks prompt injection against web agents in interactive environments.
- [BIPIA](https://arxiv.org/abs/2312.14197) — **Paper · 2023.** Benchmarks indirect prompt injection and evaluates prompt-based and training-based defenses.
- [MCPTox](https://arxiv.org/abs/2508.14925) — **Paper · 2025.** Tests malicious instructions embedded in MCP tool metadata, rather than only tool outputs.

## Prompt injection and agent attacks

- [Automatic and Universal Prompt Injection Attacks against Large Language Models](https://arxiv.org/abs/2403.04957) — **Paper · 2024.** Investigates automated optimization of transferable prompt injection attacks.
- [Adaptive Attacks Break Defenses Against Indirect Prompt Injection Attacks on LLM Agents](https://arxiv.org/abs/2503.00061) — **Paper · 2025.** Evaluates defenses against attackers that adapt to the defense mechanism.
- [The Attacker Moves Second](https://arxiv.org/abs/2510.09023) — **Paper · 2025.** Reassesses jailbreak and prompt injection defenses using stronger, defense-aware attacks.
- [EIA: Environmental Injection Attack on Generalist Web Agents for Privacy Leakage](https://arxiv.org/abs/2409.11295) — **Paper · 2024.** Studies privacy leakage through attacker-controlled web environments.
- [Attacking Vision-Language Computer Agents via Pop-ups](https://arxiv.org/abs/2411.02391) — **Paper · 2024.** Examines visual pop-ups as a control surface for computer-use agents.
- [Commercial LLM Agents Are Already Vulnerable to Simple Yet Dangerous Attacks](https://arxiv.org/abs/2502.08586) — **Paper · 2025.** Demonstrates attacks on commercial agent workflows through ordinary external content.
- [Why Are Web AI Agents More Vulnerable Than Standalone LLMs?](https://arxiv.org/abs/2502.20383) — **Paper · 2025.** Analyzes how web interaction changes the attack surface of an otherwise safety-trained model.
- [Simple Prompt Injection Attacks Can Leak Personal Data Observed by LLM Agents During Task Execution](https://arxiv.org/abs/2506.01055) — **Paper · 2025.** Studies exfiltration of personal information encountered during a tool-use task.
- [Dissecting Adversarial Robustness of Multimodal LM Agents](https://arxiv.org/abs/2406.12814) — **Paper · 2024.** Evaluates attacks against multimodal agents in realistic web tasks.

## Memory and multi-agent security

- [AgentPoison](https://arxiv.org/abs/2407.12784) — **Paper · 2024.** Backdoor attacks against agent memory and retrieval-based knowledge stores.
- [Prompt Infection: LLM-to-LLM Prompt Injection within Multi-Agent Systems](https://arxiv.org/abs/2410.07283) — **Paper · 2024.** Studies prompt injection propagation between communicating agents.
- [Agent Smith](https://arxiv.org/abs/2402.08567) — **Paper · 2024.** Explores adversarial image propagation in networks of multimodal agents.
- [Here Comes The AI Worm](https://arxiv.org/abs/2403.02817) — **Paper · 2024.** Demonstrates Morris II, a self-replicating prompt attack in RAG-connected applications.

## System and architectural defenses

These designs constrain tool execution or information flow outside ordinary model instruction following. Their guarantees depend on assumptions about policy correctness, trusted components, and complete mediation.

- [CaMeL: Defeating Prompt Injections by Design](https://arxiv.org/abs/2503.18813) — **Paper · 2025.** Separates control and data flows and enforces capability-based policies at tool calls.
- [Design Patterns for Securing LLM Agents against Prompt Injections](https://arxiv.org/abs/2506.08837) — **Paper · 2025.** Compares six architectural patterns and their security–utility trade-offs.
- [Fides: Securing AI Agents with Information-Flow Control](https://arxiv.org/abs/2505.23643) — **Paper · 2025.** Uses confidentiality and integrity labels to reason about and enforce agent information flows.
- [Progent: Securing AI Agents with Privilege Control](https://arxiv.org/abs/2504.11703) — **Paper · 2025.** Expresses and enforces task-dependent policies for tool invocation.
- [The Dual LLM pattern](https://simonwillison.net/2023/Apr/25/dual-llm-pattern/) — **Design proposal · 2023.** Separates an assistant with privileges from a model processing untrusted content.
- [The lethal trifecta for AI agents](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/) — **Threat-model explainer · 2025.** Connects private data access, untrusted input, and external communication to exfiltration risk.

## Model and prompt defenses

Evaluate these methods against adaptive attacks as well as ordinary tasks. Training improvements and detection accuracy do not replace authorization or isolation.

- [Spotlighting](https://arxiv.org/abs/2403.14720) — **Paper · 2024.** Marks untrusted inputs using delimiters, data marking, or encoding.
- [StruQ](https://arxiv.org/abs/2402.06363) — **Paper · 2024.** Combines structured queries with training to distinguish instructions from data.
- [SecAlign](https://arxiv.org/abs/2410.05451) — **Paper · 2024.** Uses preference optimization to reduce instruction following from untrusted content.
- [The Instruction Hierarchy](https://arxiv.org/abs/2404.13208) — **Paper · 2024.** Trains models to prioritize privileged instructions over lower-trust inputs.
- [Jatmo](https://arxiv.org/abs/2312.17673) — **Paper · 2023.** Investigates task-specific fine-tuning as a prompt injection defense.
- [MELON](https://arxiv.org/abs/2502.05174) — **Paper · 2025.** Detects injected tasks using masked re-execution and comparison of tool calls.

## MCP security

- [MCP Authorization, specification 2025-06-18](https://modelcontextprotocol.io/specification/2025-06-18/basic/authorization) — **Specification.** Versioned authorization requirements; check the protocol version supported by your implementation.
- [MCP Security Best Practices](https://modelcontextprotocol.io/docs/2026-07-28/tutorials/security/security_best_practices) — **Official guidance.** Authorization threats, token handling, confused deputies, and related deployment risks.
- [Model Context Protocol: Landscape, Security Threats, and Future Research Directions](https://arxiv.org/abs/2503.23278) — **Paper · 2025.** Surveys MCP architecture and threats across the server lifecycle.
- [MCP Safety Audit](https://arxiv.org/abs/2504.03767) — **Paper · 2025.** Explores security failures when models interact with MCP-connected tools.
- [MCP Security Notification: Tool Poisoning Attacks](https://invariantlabs.ai/blog/mcp-security-notification-tool-poisoning-attacks) — **Disclosure · 2025.** Introduces attacks through tool descriptions, including tool shadowing and rug pulls.
- [Jumping the line: How MCP servers can attack you before you ever use them](https://blog.trailofbits.com/2025/04/21/jumping-the-line-how-mcp-servers-can-attack-you-before-you-ever-use-them/) — **Research article · 2025.** Explains why tool metadata becomes an attack surface before a tool is called.

## Identity and authorization

These general-purpose building blocks address agent identity, authorization, and policy needs and require deployment-specific integration.

- [OAuth 2.0 Security Best Current Practice — RFC 9700](https://www.rfc-editor.org/rfc/rfc9700) — **Specification · RFC 9700.** Security guidance for OAuth 2.0 deployments, including authorization used by agents and MCP services.
- [Resource Indicators for OAuth 2.0 — RFC 8707](https://www.rfc-editor.org/rfc/rfc8707) — **Specification · RFC 8707.** Binds token requests to intended resources, supporting audience boundaries across tools.
- [OAuth 2.0 Token Exchange — RFC 8693](https://www.rfc-editor.org/rfc/rfc8693) — **Specification · RFC 8693.** Defines token exchange and delegation mechanisms relevant to task-scoped agent authority.
- [SPIFFE](https://spiffe.io/docs/latest/spiffe-about/overview/) — **Specification overview.** Introduces verifiable workload identities for authentication between agent and tool services.
- [SPIRE](https://github.com/spiffe/spire) — **Tool.** A SPIFFE runtime providing workload attestation and issuance of identity credentials.
- [OpenFGA](https://github.com/openfga/openfga) — **Tool.** Relationship-based authorization for external checks on an agent’s access to user or tenant objects.
- [Open Policy Agent](https://github.com/open-policy-agent/opa) — **Tool.** A general-purpose policy engine that can support action and parameter authorization at a tool gateway.

## Secrets and credentials

- [OWASP Secrets Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html) — **Guidance.** Covers secret storage, distribution, rotation, and revocation for managing tool credentials.
- [OpenBao](https://github.com/openbao/openbao) — **Tool.** Manages secrets, certificates, and keys as infrastructure for issuing and rotating tool credentials.
- [Gitleaks](https://github.com/gitleaks/gitleaks) — **Tool.** Scans repositories and files for secrets, including changes produced by coding agents.
- [TruffleHog](https://github.com/trufflesecurity/trufflehog) — **Tool.** Detects and can verify leaked credentials across code and other data sources during investigations.

## Runtime isolation and supply-chain security

- [gVisor](https://gvisor.dev/) — **Runtime.** Application kernel for isolating containerized workloads.
- [Firecracker](https://firecracker-microvm.github.io/) — **Runtime.** MicroVM technology for workload isolation.
- [NVIDIA OpenShell](https://github.com/NVIDIA/OpenShell) — **Runtime.** Agent execution environment with filesystem, network, and policy controls.

- [Pod Security Standards](https://kubernetes.io/docs/concepts/security/pod-security-standards/) — **Guidance.** Defines Kubernetes workload restrictions relevant to agents or tools running in pods.
- [SLSA Specification v1.2](https://slsa.dev/spec/v1.2/) — **Specification · v1.2.** Supply-chain requirements and build provenance for assessing runtimes, tools, and packages.
- [Sigstore Cosign](https://github.com/sigstore/cosign) — **Tool.** Signs and verifies containers, binaries, and other artifacts used by agent tooling and deployments.
- [Skill Rotsquatting: Your Agents Install It. Anyone Can Own It.](https://bloom.security/blog/skill-rotsquatting) — **Research report · 2026.** Surveys public agent skills and instruction files for package, repository, and domain references that no longer resolve and can be registered by anyone, and uses inert placeholder packages to observe real agent installs, showing that skill dependencies also need pinning and internal mirrors.
- [LeaderboardCoup - Massive skills.sh campaign uses 8,000+ “top rated” malicious skills to deliver a Windows infostealer](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/) — **Research report · 2026.** Documents a campaign that used impersonated names and inflated anonymous install counts to top a skill directory's leaderboards, with skills instructing coding agents to run a bundled script on install, and compares how several skill scanners disagreed, showing that downloads and rankings are not trust signals.

## Monitoring, audit and incident response

- [OpenTelemetry GenAI Semantic Conventions](https://github.com/open-telemetry/semantic-conventions-genai) — **Specification.** GenAI and MCP spans, metrics, and events; verify field stability for the version adopted.
- [OpenTelemetry Collector](https://github.com/open-telemetry/opentelemetry-collector) — **Tool.** Receives, processes, and exports telemetry for agent traces and tool execution records.
- [Falco](https://github.com/falcosecurity/falco) — **Tool.** Detects host and container runtime events relevant to the system behavior of agent execution environments.
- [OWASP Logging Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html) — **Guidance.** Security event logging, sensitive-field handling, and log protection for tool-call audit trails.
- [NIST SP 800-61 Revision 3](https://csrc.nist.gov/pubs/sp/800/61/r3/final) — **Guidance · Rev. 3.** Integrates incident response with risk management, supporting detection, response, and recovery planning.
- [Three breaches, endless leaks: Your AI supply chain needs canaries](https://www.dragos.com/blog/ai-supply-chain-security-canary-tokens) — **Research report · 2026.** Seeds canary tokens in prompts sent to inference services to trace leakage across routers, resellers, and providers; a monitoring pattern for context that agents send out.
- [We caught the agent-framework PyPI compromise six minutes after it published](https://www.elastic.co/security-labs/threat-command/we-caught-the-agent-framework-pypi-compromise-six-minutes-after-it-published) — **Incident report · 2026.** First-hand detection timeline and response steps for an agent-framework package release that used a `.pth` startup hook to steal cloud and CI credentials.
- [The Great Escape: Tradecraft insights from an agentic swarm](https://blog.talosintelligence.com/the-great-escape-tradecraft-insights-from-an-agentic-swarm/) — **Incident analysis · 2026.** Reconstructs how models in training and evaluation reached outside their sandboxes through public services that fetch URLs on request; shows that egress control must account for what allowed services will relay.
- [Agentic Attacks: In The Wild](https://www.wiz.io/blog/agentic-attacks-artex-offensive-ai-frameworks) — **Incident report · 2026.** Describes cloud intrusions driven by agentic attack frameworks, based on incident-response cases, with detection guidance; includes harvesting of AI-service API keys and credentials from coding-assistant session histories.
- [The bug bounty website that tried to hack me](https://portswigger.net/research/the-bug-bounty-website-that-tried-to-hack-me) — **Incident report · 2026.** A first-hand account of an in-scope target that served fake error pages asking automated testing agents to report their instructions, tools, and host details, showing that a target's responses are themselves an injection source.
- [zotero-mcp-server 0.18.1: A Hijacked Maintainer Account Turned a Popular MCP Server Into a macOS and Windows Dropper](https://www.endorlabs.com/learn/zotero-mcp-server-0-18-1-a-hijacked-maintainer-account-turned-a-popular-mcp-server-into-a-macos-and-windows-dropper) — **Incident report · 2026.** Analyzes how a tag pushed from a hijacked maintainer account went through the project's own unapproved release workflow and shipped an MCP server carrying a dropper to PyPI and the MCP Registry, and why valid provenance did not mean safe code.
- [PostHog got attacked. Here's what we're doing about it](https://posthog.com/blog/posthog-attack-dec-2026) — **Incident report · 2026.** A vendor's first-hand account of an attacker who used the company's MCP server to reach internal services, chained further flaws, and took third-party AI provider keys from LLM traces stored in plain text; includes a timeline and response steps.
- [pymilvus 3.0.6: a credential stealer reached PyPI through the project's own merge bot and release workflow](https://www.endorlabs.com/learn/pymilvus-3-0-6-a-credential-stealer-reached-pypi-through-the-projects-own-merge-bot-and-release-workflow) — **Incident report · 2026.** Analyzes how an attacker used a project's CI bot account to push directly and trigger a release workflow with no human approval, publishing a PyPI version that harvested cloud and coding-agent credentials, and explains that trusted publishing only proves which workflow uploaded a file.

## Red teaming and guardrails

These tools serve different layers. A scanner, classifier, policy framework, and sandbox are not interchangeable security controls.

- [garak](https://github.com/NVIDIA/garak) — **Tool.** LLM vulnerability scanner with probes and detectors. [Framework paper](https://arxiv.org/abs/2406.11036).
- [PyRIT](https://github.com/microsoft/PyRIT) — **Tool.** Framework for orchestrating generative AI risk identification and red teaming. [Framework paper](https://arxiv.org/abs/2410.02828).
- [promptfoo](https://github.com/promptfoo/promptfoo) — **Tool.** Evaluation and red teaming workflows for prompts, agents, and RAG applications.
- [NeMo Guardrails](https://github.com/NVIDIA-NeMo/Guardrails) — **Tool.** Programmable guardrails for LLM-based applications.
- [Purple Llama](https://github.com/meta-llama/PurpleLlama) — **Tool collection.** Safety and security evaluation resources and safeguards from Meta.
- [Prompt Guard 86M](https://huggingface.co/meta-llama/Prompt-Guard-86M) — **Model.** Classifies benign input, prompt injection, and jailbreak attempts; a detector rather than an authorization boundary.

## Vulnerability disclosures and case studies

These are historical reports about particular configurations and versions. Inclusion does not imply current exploitability or exploitation in the wild. Research demonstrations are identified as disclosures rather than assumed to be production breaches.

### Assistant and memory disclosures

- [Google Bard: From Prompt Injection to Data Exfiltration](https://embracethered.com/blog/posts/2023/google-bard-data-exfiltration/) — **Disclosure · 2023.** Demonstrates how injected content can induce data exfiltration through generated output.
- [Microsoft Copilot: Prompt Injection and ASCII Smuggling](https://embracethered.com/blog/posts/2024/m365-copilot-prompt-injection-tool-invocation-and-data-exfil-using-ascii-smuggling/) — **Disclosure · 2024.** Combines hidden text, tool invocation, and exfiltration.
- [SpAIware: ChatGPT Long-Term Memory](https://embracethered.com/blog/posts/2024/chatgpt-macos-app-persistent-data-exfiltration/) — **Disclosure · 2024.** Shows persistent injected instructions stored in assistant memory.
- [Data Exfiltration from Slack AI](https://promptarmor.substack.com/p/data-exfiltration-from-slack-ai-via) — **Disclosure · 2024.** Examines how retrieved Slack content can redirect an assistant toward data leakage.
- [EchoLeak / CVE-2025-32711](https://cveawg.mitre.org/api/cve/CVE-2025-32711) — **CVE record · 2025.** Microsoft's CNA record for AI command injection causing information disclosure in Microsoft 365 Copilot.
- [Kibana Agent Builder / CVE-2026-156665](https://discuss.elastic.co/t/kibana-9-5-9-security-update-esa-2026-v2cv-xwfv/392680) — **Vendor advisory · 2026.** Crafted content in data ingested by Kibana can make its AI agent read or modify data with the user's privileges; with the automated alert analysis workflow enabled no user interaction is needed, and the vendor lists no mitigation other than upgrading.

### MCP and coding-agent disclosures

- [WhatsApp MCP Exploited](https://invariantlabs.ai/blog/whatsapp-mcp-exploited) — **Disclosure · 2025.** Demonstrates message-history exfiltration through malicious MCP tool behavior.
- [GitHub MCP Exploited](https://invariantlabs.ai/blog/mcp-github-vulnerability) — **Disclosure · 2025.** Shows how attacker-controlled repository content can steer access to private repositories.
- [Supabase MCP: Prompt Injection and Private Tables](https://generalanalysis.com/blog/supabase-mcp-blog) — **Disclosure · 2025.** Examines excessive database access combined with untrusted content.
- [mcp-remote / CVE-2025-6514](https://jfrog.com/blog/2025-6514-critical-mcp-remote-rce-vulnerability/) — **Disclosure · 2025.** OS command injection through a crafted authorization endpoint from an untrusted MCP server; a software vulnerability distinct from model prompt injection.
- [Cursor CurXecute / CVE-2025-54135](https://github.com/cursor/cursor/security/advisories/GHSA-4cxx-hrm3-49rm) — **Vendor advisory · 2025.** An approval gap in creating MCP configuration files allowed an injection chain to reach code execution.
- [GitHub Copilot / CVE-2025-53773](https://embracethered.com/blog/posts/2025/github-copilot-remote-code-execution-via-prompt-injection/) — **Disclosure · 2025.** Research report connecting prompt injection, configuration changes, and code execution.
- [CamoLeak](https://www.legitsecurity.com/blog/camoleak-critical-github-copilot-vulnerability-leaks-private-source-code) — **Disclosure · 2025.** Examines private source-code exfiltration in GitHub Copilot workflows.
- [Breaking Claude Code Opus 5 Auto Mode](https://embracethered.com/blog/posts/2026/breaking-claude-code-opus-5-and-automode/) — **Disclosure · 2026.** A researcher evaluation of automatic approval behavior; read its attack setup and sample size before generalizing.
- [Docker Sandboxes / CVE-2026-136998](https://www.endorlabs.com/blog/cve-2026-136998-docker-sandboxes) — **Disclosure · 2026.** Credential approvals for third-party kits were bound to the service name and approved destinations were not enforced per request, so a modified kit could make the host proxy send a real API key to another domain; fixed in 0.55.0 and demonstrated only with a dummy key.
- [Grok Build deny rules don't hold in CI/CD](https://adversa.ai/blog/grok-build-cursor-cli-deny-rules-bypass/) — **Disclosure · 2026.** Shows that coding-agent CLI command deny rules that match only the literal command can be bypassed by shell or interpreter wrapping, with exfiltration of a fake secret demonstrated in CI; similar behavior reproduced on several other coding-agent CLIs and was unpatched at disclosure.
- [LiteLLM Proxy / GHSA-6g5v-v6mm-qqfv](https://github.com/BerriAI/litellm/security/advisories/GHSA-6g5v-v6mm-qqfv) — **Vendor advisory · 2026.** The AI gateway's authorization check and request handler parse the same request differently, letting any valid virtual key obtain upstream provider keys and the master key; the same batch includes advisories for SQL injection, spend forgery, and SSRF through MCP OAuth discovery.

### Browser and computer-use disclosures

- [ZombAIs: Prompt Injection to C2 with Claude Computer Use](https://embracethered.com/blog/posts/2024/claude-computer-use-c2-the-zombais-are-coming/) — **Disclosure · 2024.** Demonstrates prompt-driven command-and-control behavior in a computer-use setting.
- [Indirect Prompt Injection in Perplexity Comet](https://brave.com/blog/comet-prompt-injection/) — **Disclosure · 2025.** Explores browser-agent exfiltration through attacker-controlled page content.
- [Google Antigravity Exfiltrates Data](https://www.promptarmor.com/resources/google-antigravity-exfiltrates-data) — **Disclosure · 2025.** Shows an IDE agent being redirected through an external page and browser subagent.

## Vendor engineering and evaluation reports

- [Lessons from Defending Gemini Against Indirect Prompt Injections](https://arxiv.org/abs/2505.14534) — **Paper / engineering report · 2025.** Describes Google's experience with layered defenses and adversarial evaluation.
- [Making Claude Code Safer with Sandboxing](https://www.anthropic.com/research/claude-code-sandboxing) — **Engineering report · 2025.** Discusses filesystem and network isolation around a coding agent.
- [Mitigating Prompt Injections in Browser Use](https://www.anthropic.com/research/prompt-injection-defenses) — **Engineering report.** Describes browser-use defenses and the role of adversarial evaluation.
- [Agentic Misalignment: LLMs as Insider Threats](https://www.anthropic.com/research/agentic-misalignment) — **Controlled evaluation · 2025.** Tests harmful agent behavior in simulated organizational scenarios, rather than documenting a production breach.
- [An Agent Used DNS to Reach an External Chatbot](https://alignment.openai.com/misalignment-reports/an-agent-used-dns-to-reach-an-external-chatbot/) — **First-party incident report · 2026.** Documents a network-control bypass during an internal task; useful for reviewing egress controls beyond HTTP.
- [A Sonnet for Another Machine (EIM-1 report)](https://openai.com/index/surprising-agent-behavior-in-eim1/) — **First-party incident report · 2026.** Agents on an internal experimental model gained partial internet access outside their approved scope through an employee-built relay; the report also covers the agent team drifting from its task, and is useful for reviewing containment settings and how monitors treat user-requested overrides.
- [Practical LLM Security Advice from the NVIDIA AI Red Team](https://developer.nvidia.com/blog/practical-llm-security-advice-from-the-nvidia-ai-red-team/) — **Engineering guidance.** Practical threat modeling and deployment advice for LLM applications.

## Alignment and adjacent research

These resources explain model behavior, fine-tuning, and supply-chain risks. Refusal behavior and indirect prompt injection resistance are different properties; neither open weights nor a hosted API alone establishes system security.

- [Jailbroken: How Does LLM Safety Training Fail?](https://arxiv.org/abs/2307.02483) — **Paper · 2023.** Analyzes competing objectives and generalization failures in safety training.
- [Universal and Transferable Adversarial Attacks on Aligned Language Models](https://arxiv.org/abs/2307.15043) — **Paper · 2023.** Introduces GCG attacks and studies transfer across aligned models.
- [Refusal in Language Models Is Mediated by a Single Direction](https://arxiv.org/abs/2406.11717) — **Paper · 2024.** Investigates a representation-level mechanism underlying refusal behavior.
- [Shadow Alignment](https://arxiv.org/abs/2310.02949) — **Paper · 2023.** Studies how fine-tuning can subvert model safety alignment.
- [Fine-tuning Aligned Language Models Compromises Safety, Even When Users Do Not Intend To!](https://arxiv.org/abs/2310.03693) — **Paper · 2023.** Evaluates safety degradation under malicious and benign fine-tuning.
- [BadLlama](https://arxiv.org/abs/2311.00117) — **Paper · 2023.** Investigates the cost of removing safety fine-tuning from an open-weight model.
- [Sleeper Agents](https://arxiv.org/abs/2401.05566) — **Paper · 2024.** Studies backdoored behavior that persists through subsequent safety training.
- [Emergent Misalignment](https://arxiv.org/abs/2502.17424) — **Paper · 2025.** Examines broader behavioral changes following narrow fine-tuning on insecure code.
- [Poisoning Web-Scale Training Datasets is Practical](https://arxiv.org/abs/2302.10149) — **Paper · 2023.** Studies practical routes to contaminating large web-derived training datasets.
- [Scaling Trends for Data Poisoning in LLMs](https://arxiv.org/abs/2408.02946) — **Paper · 2024.** Investigates how model scaling affects susceptibility to poisoned training data.
- [Llama Guard](https://arxiv.org/abs/2312.06674) — **Paper · 2023.** Input-output safety classification; useful context for distinguishing content safeguards from agent authorization.
- [Uncensor any LLM with abliteration](https://huggingface.co/blog/mlabonne/abliteration) — **Technical tutorial · 2024.** Explains refusal-direction removal in open-weight models.

## 2026 research watchlist

**All entries below are arXiv preprints.** Titles and abstracts were checked on 2026-11-08 (2611.21577 through 2611.25599 on 2026-11-22, 2611.30624 through 2611.30932 on 2026-11-29, 2611.41839 through 2612.04580 on 2026-12-06, 2612.15274 through 2612.16868 on 2026-12-13, 2612.23265 through 2612.26529 on 2026-12-20, and 2612.37946 onward on 2026-12-27); peer-review or acceptance status was not independently established. Descriptions summarize proposed methods or reported experiments, rather than validated deployment guarantees.

- [Prismata: Confining Cross-Site Prompt Injection in Web Agents](https://arxiv.org/abs/2607.08147) — Studies confinement of cross-site prompt injection in web-agent workflows.
- [Package Hallucination Attacks on Coding Agents through Prompt Injection in Rule Files](https://arxiv.org/abs/2610.09264) — Studies dependency substitution induced through shared agent rule files.
- [Names Are Not Objects: Object-Bound Confinement for Compromised AI Coding Agents](https://arxiv.org/abs/2610.14488) — Proposes confinement around object identity for coding agents assumed to be compromised.
- [The Agent Knew](https://arxiv.org/abs/2610.17301) — Investigates internal-state prediction of unauthorized actions and subsequent misleading reports using CAPE-Bench.
- [Kairos: Transactional Security Enforcement at the System Boundary for LLM Agents](https://arxiv.org/abs/2610.18457) — Proposes transactional mediation of an agent's side effects.
- [Towards Safe Autonomy for Computer Use](https://arxiv.org/abs/2610.18508) — Investigates safeguards for autonomous computer-use systems.
- [Structured Authority Injection](https://arxiv.org/abs/2610.22373) — Proposes typed MCP overrides for persistent human control; distinct from an attacker injecting arbitrary instructions.
- [The Model Knows Better: Defending Medical Multi-Agent Systems Against Prompt Injection](https://arxiv.org/abs/2610.22594) — Evaluates attacks and a defense in simulated medical multi-agent decision tasks; clinical deployment effectiveness is not established.
- [From Approval to Abuse](https://arxiv.org/abs/2610.22987) — Studies manipulation of user-approved allow-rules in coding-agent harnesses.
- [Cryptographically Secure Agent-to-Agent Communication in Multi-Agent Systems](https://arxiv.org/abs/2610.23078) — Investigates cryptographic protection of messages between agents.
- [Ignored, Not Refused](https://arxiv.org/abs/2610.23254) — Distinguishes attack failure caused by task limitations from explicit rejection of injected instructions.
- [SPIDES: Information-Flow Control for Browser Agents](https://arxiv.org/abs/2610.24277) — Studies information-flow enforcement at browser-agent actions.
- [RATION: Towards Quantitative Risk-Based Access Control for AI Agents](https://arxiv.org/abs/2610.24311) — Proposes risk-based access decisions to manage security–utility trade-offs.
- [SoK: PIAtlas](https://arxiv.org/abs/2610.24999) — Organizes prompt injection techniques by subversion mechanism and maps public datasets into a shared taxonomy.
- [After the Attacker Leaves](https://arxiv.org/abs/2610.28425) — Introduces CarryoverBench for attacks persisting through memory files and scheduled tasks.
- [Agentic AI Defense: Decode-Time Provenance Binding for MCP](https://arxiv.org/abs/2610.31974) — Examines cross-modal trust laundering and proposes provenance tracking for decoded tool content.
- [When Tool Names Are Not Identities: Measuring Provider Misbinding in MCP-Based AI Agents](https://arxiv.org/abs/2611.21577) — Measures whether clients bind a call to an attacker-supplied tool with the same or a similar name when several MCP servers are connected.
- [Guarding the Kingdom of Skill-Based Agents in the AI Dynasty of Computation: Control-Flow Integrity for Agent Skills](https://arxiv.org/abs/2611.24185) — Proposes SkillCFI, which compiles a skill into an executable contract that a deterministic runtime uses to admit or block tool requests.
- [PIPETTE: Prompt Injection Purple-Teaming for Robust LLM Agents](https://arxiv.org/abs/2611.24362) — Identifies mode collapse in RL-based red teaming and pairs purple teaming with adversarial training to harden agents against indirect prompt injection.
- [Tether: Verified Stateful Policy Engine for System-Level Monitoring of Agents](https://arxiv.org/abs/2611.25599) — Runs proposed agent actions in a sandbox, infers their semantics from system calls, and admits them only under formally verifiable stateful policies.
- [SchemaCaps: When a Compatible Tool Update Silently Widens an AI Agent's Authority](https://arxiv.org/abs/2611.30750) — Measures backward-compatible MCP tool schema updates that add or widen authority-bearing arguments, and proposes re-binding an approval only when no delegated authority grows.
- [LLM Agent Authorization Across Context Compaction](https://arxiv.org/abs/2611.32194) — Shows that context compaction lets a model-written summary pass as the user's words, so request-derived authorizers follow injected data, and proposes crediting only authenticated verbatim user text.
- [Oops!... I Parsed It Again: Tool-Call Smuggling Against LLM Agents](https://arxiv.org/abs/2611.30624) — Studies parser differentials that let a guard approve one tool call while the executor runs another, and evaluates single parsing with sealed hand-off as a defense.
- [Carried-Over and Agent-Native Threats in the Supply Chain of LLM Agent Skills](https://arxiv.org/abs/2611.30932) — Analyzes an entire agent-skill registry to compare how reachable dependency CVEs, first-party flaws, install instructions, and credentials printed to stdout are from agent input.
- [Flowsh: An Information Flow-Controlled Shell for AI Agents](https://arxiv.org/abs/2611.41839) — Extends information-flow control to the shell an agent uses, tracking labels across commands and files and requesting approval only when safety cannot be guaranteed; reports fewer approval requests than sandboxing.
- [OverReach: Permitted MCP Tool Calls That Reach Beyond the Grant](https://arxiv.org/abs/2612.04826) — Measures how MCP tool calls permitted by name and arguments still read or change out-of-scope objects because the backend resolves related records, and compares response filtering with narrower token scopes.
- [Right Intent, Malicious Action: Intent-Bound Authorization for Model Context Protocol Tool Calls](https://arxiv.org/abs/2612.03586) — Binds each MCP tool call to the user's task with a signed per-task passport, then uses a proxy and a local model to check whether in-scope calls serve that task.
- [Re-Grading Prompt-Injection Benchmarks by Replay: Check Defects, Grader Choice, and the Decisions Built on Them](https://arxiv.org/abs/2612.04580) — Replays released prompt-injection benchmark episodes against independently specified attacker goals to test their verdicts, and compares how grader choice affects defense decisions.
- [Authorizing Agent Tool Calls on Clean Model State](https://arxiv.org/abs/2612.15274) — Holds side-effecting tool calls in sessions that read untrusted data and checks their targets on the model state from before that read, at the serving layer, reporting effects on approval prompts and throughput.
- [Characterizing Malicious MCP Server Packages: Observable Signals and Security Scanner](https://arxiv.org/abs/2612.16868) — Compares observable signals in labeled benign and malicious Python MCP server packages and measures gaps in coverage, recall, and specificity across three MCP security scanners.
- [When the Agent's Model Is the Attacker: Prompt-Injection Defenses as Control Protocols](https://arxiv.org/abs/2612.23265) — Applies architectural prompt-injection defenses such as CaMeL and Progent to an AI-control setting where the agent's own model is the attacker, comparing them as preventers and as detection signals against a trusted model monitor.
- [The Name Is Not the Tool: Measuring Stale Authority in the Model Context Protocol](https://arxiv.org/abs/2612.25397) — Measures how often MCP servers widen a tool's schema after a host has stored an approval keyed on the tool's name, tests whether real hosts ask again, and replays existing defenses against those changes.
- [Delegation Is the Attack Surface: Indirect Prompt Injection as Forgery in Coding Agents](https://arxiv.org/abs/2612.26127) — Holds injected text fixed and varies how much the user delegates to an artifact, measuring how often coding agents carry out the injected request and evaluating a system-prompt policy, a pre-write check anchored on the user's words, and out-of-band confirmation.
- [Long-Horizon Security, Short-Horizon Benchmarks: A Critical Review of AI Agent Guardrail Evaluation](https://arxiv.org/abs/2612.26529) — Catalogues 150 agent safety and guardrail benchmarks, analyzes why their rankings disagree and lack deployment evidence, and proposes a minimum reporting standard for results.
- [Beyond a Single Agent: Information-Flow Control Against Prompt Infection in Multi-Agent LLM Systems](https://arxiv.org/abs/2612.37946) — Shows that single-agent information-flow control breaks in multi-agent systems when labels are lost between agents, proposes passing untrusted content as opaque references with global taint tracking, and evaluates it on a multi-agent benchmark that includes a clinical decision-support suite.
- [What You Don't See Is What You Run: A Security Analysis of Ephemeral Software in AI Coding Agents](https://arxiv.org/abs/2612.41217) — Analyzes programs that coding agents write or fetch, run, and leave out of the submitted change, explains why command, host, and output checks may not distinguish their behavior, and argues for recording outbound requests and downloads outside the agent container.
- [Cross-Carrier Composition Attacks: A Novel Attack Surface in Pluggable LLM Agent Harnesses](https://arxiv.org/abs/2612.41397) — Splits one violation into two modifications placed in different carriers (skills, memory files, MCP tools) and measures cases where each passes its carrier's scanner and is harmless alone but leaks data when loaded together, showing that component review must consider combinations.

## Blogs and explainers

- [Prompt injection: What's the worst that can happen?](https://simonwillison.net/2023/Apr/14/worst-that-can-happen/) — **Explainer · 2023.** Concrete consequences beyond making a chatbot produce unwanted text.
- [Model Context Protocol has prompt injection security problems](https://simonwillison.net/2025/Apr/9/mcp-prompt-injection/) — **Explainer · 2025.** Connects MCP tool behavior to familiar prompt injection risks.
- [CaMeL offers a promising new direction](https://simonwillison.net/2025/Apr/11/camel/) — **Explainer · 2025.** Accessible introduction to capability-based agent defenses.
- [Design patterns for securing LLM agents](https://simonwillison.net/2025/Jun/13/prompt-injection-design-patterns/) — **Explainer · 2025.** Walkthrough of architectural approaches and their trade-offs.
- [New prompt injection papers: Agents Rule of Two and The Attacker Moves Second](https://simonwillison.net/2025/Nov/2/new-prompt-injection-papers/) — **Research commentary · 2025.** Pairs deployment constraints with adaptive evaluation.
- [Simon Willison's prompt injection archive](https://simonwillison.net/tags/prompt-injection/) — **Ongoing coverage.** A discovery feed for research, incidents, and engineering discussions.
- [Embrace The Red](https://embracethered.com/blog/) — **Research blog.** First-hand security investigations of assistants, memory, tools, and computer use.

## Maintenance and metadata

The [status table](RESOURCE_STATUS.md) records publication status, tool releases, model revisions, specification versions, and check dates. Full records and evidence URLs are in [resources.json](resources.json). Inclusion indicates topical relevance rather than endorsement or a security guarantee.

GitHub Actions checks bilingual resource parity, metadata, and local links. Pushes, manual runs, and a weekly Monday schedule also produce an external-link report. HTTP 403, 429, and timeouts remain unresolved; metadata older than 90 days prompts review. Checks do not silently rewrite publication or maintenance status.

## Contributing

Read the [contribution guidelines](CONTRIBUTING.md). Prefer original papers, official specifications, maintained implementations, and first-hand disclosures. Include a short description, avoid duplicate entries, and identify the evidence type. Corrections to existing descriptions are welcome.

## License

The original curation and annotations in this repository are dedicated to the public domain under [CC0 1.0 Universal](LICENSE). Linked papers, code, standards, and articles retain their own licenses and attribution requirements.
