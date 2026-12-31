# Nate Marmaro — building deterministic security for AI agents

Complex systems can fail even when every individual component works as designed. My work starts from a parachute-rigger mindset — assume the intelligence has already failed: limit authority first, deterministic tripwires second, and verify the safeguards themselves. I wrote about this approach in [When Everything Works and You Still Die](https://oramramllc.github.io/writing/when-everything-works-and-you-still-die/), and about what happens when you grade your own safeguards in [Gates Around the Machine](https://oramramllc.github.io/writing/gates-around-the-machine/).

I build **Mellyn**, a deterministic security suite for MCP-connected AI agents. There are no LLM judges in the enforcement path — tool definitions are pinned by hash (AgBOM schema pinning), session taint is tracked monotonically once untrusted data enters context, and every decision goes into a redact-before-disk, hash-chained audit ledger for tamper-evident forensics.

## The Mellyn system

| Repository | Role |
| :--- | :--- |
| [**mellyn_security**](https://github.com/OramramLLC/mellyn_security) | Core MCP containment & runtime security suite: `stdio`/HTTP airlock proxy, AgBOM schema pinning, monotonic session taint, egress/canary scanning, and tamper-evident audit forensics. |
| [**agent-runtime-assurance-bench**](https://github.com/OramramLLC/agent-runtime-assurance-bench) | Oracle-backed, reproducible comparative benchmark (RTAB) evaluating MCP security gateways across sealed SHA-256 evidence packs and wild-MCP cohorts. |
| [**mellyn-guardrails**](https://github.com/OramramLLC/mellyn-guardrails) | OWASP AI-assisted coding & CI/CD security gate: secret scanning, anti-slopsquatting dependency verification, AI-targeted SAST, and hidden-Unicode instruction-file checks. |
| [**mellyn-redteam**](https://github.com/OramramLLC/mellyn-redteam) | Adversarial evaluation, live `--mode observe` red-team scenarios, and OWASP/MITRE ATLAS conformance harness for Mellyn Airlock. |
| [**polaris-harness**](https://github.com/OramramLLC/polaris-harness) | *(Experimental)* Coding-agent evaluation harness with 3-layer grading (functional correctness, anti-reward-hacking, and security trajectory) over Mellyn Airlock telemetry. |

Deterministic enforcement, honest limitations, reproducible benchmarks — including results that don't flatter Mellyn.

## Side projects

- [Starwhale Stereo](https://github.com/OramramLLC/starwhale-stereo) — draw melodies in the night sky ([live demo](https://oramramllc.github.io/starwhale-stereo/))

---

Portfolio and writing: [oramramllc.github.io](https://oramramllc.github.io/). I'm interested in agent security, runtime assurance, and deterministic guardrails for AI systems — the best way to reach me about this work is through GitHub.
