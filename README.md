# Tyler Bishop

**QA Automation, SRE & Test Infrastructure Engineer** · Dallas–Fort Worth, TX  
[LinkedIn](https://www.linkedin.com/in/tyler-bishop-softwaredev) · [Clearlist (65 Releases)](https://github.com/tylerbishop991/clearlist) · [Playwright Mutation Gate](https://github.com/tylerbishop991/playwright-mutation-gate) · [Agent Guardrails Kit](https://github.com/tylerbishop991/agent-guardrails-kit)

4 years on Verizon's MTAS C#-to-Java migration (100,000+ XML differential test cycles at 99.9% accuracy) and 8 months single-handedly covering three high-volume pre-production AWS EKS and Kubernetes batch environments with zero downtime.

When not running enterprise telecom QA and pre-production SRE operations, I write **hermetic CI/CD gates, fault-injection mutation test suites, high-throughput C11 and Python replay validators, ML training and parity pipelines, and fail-closed Linux systems**.

---

## Architecture & Engineering Proof

| Domain | Systems & Architecture Built | Verified Proof |
| :--- | :--- | :--- |
| **Hermetic CI/CD & Playwright Mutation Testing** | [**`clearlist`**](https://github.com/tylerbishop991/clearlist) & [**`playwright-mutation-gate`**](https://github.com/tylerbishop991/playwright-mutation-gate) — Cross-OS GitHub Actions (`ubuntu`/`windows`), pinned Playwright Docker container, WCAG contrast / `:focus-visible` / 44px touch-target / `innerHTML` XSS fault-injection gate, full git-history secret scanning | **670 passing tests** (`97.73%` backend line coverage), **264 visual baselines**, **30 planted-defect mutants**, **65 tagged releases** |
| **Safe Deployments & Atomic Rollback** | Sandboxed PowerShell deploy/cutover engine ([`test/deploy/`](https://github.com/tylerbishop991/clearlist/tree/main/test/deploy)) enforcing smoke gates, additive-only schema migrations (rejects destructive column drops/renames), lock deferral, and byte-identical rollback | **14 automated sandbox deploy/cutover scenarios** passing in Windows CI |
| **Real-Time Linux, C11 Replay & ML Parity** | 4-daemon Ubuntu `systemd` + Caddy TLS execution platform with ACID SQLite reconciliation, kernel-immutable `ext4 chattr +i` fail-closed locks, compiled `gcc -O3` C11/OpenMP/zlib `ctypes` replay libraries, ephemeral A100-80GB PyTorch ensemble training, and `scikit-learn`/`SciPy` calibration | **723 automated tests**, **69 historical-bug selftests**, **60/60 bit-exact WebSocket replays**, **67× speedup** (`15m44s → 12s` across 30M+ records), **SHA-256 GPU-to-CPU parity (`<5e-4`)**, `0` orphaned cloud GPU pods |
| **Local GPU Inference & Fidelity Gates** | Zero-dependency Node.js CUDA 12.4 `llama.cpp` 12B GGUF runner with live `nvidia-smi` VRAM probing, automatic quantization fallback, Flash Attention, Q8 KV caching, and post-inference regression verification | Eliminated **>300s WDDM VRAM thrashing down to ~60s** on 8 GB RTX 3070 Ti; caught **8+ quantization SQL/topology regressions** pre-release |
| **Full-Stack TypeScript State Machines & Payments** | Fastify + PostgreSQL (Supabase) + Stripe Checkout/Webhooks + Zod boot validation + explicit order escrow finite state machine with automated state-transition tests | Deterministic state-machine transition coverage + signed webhook verification |
| **Maker-Checker & Mechanical AI Governance** | [**`agent-guardrails-kit`**](https://github.com/tylerbishop991/agent-guardrails-kit) — File-scoped Claude Code skills (`writer` vs `reviewer`/`critic`), mechanical `PreToolUse` policy locks, `PostToolUse` AST symbol indexing, single-writer concurrency queues, SHA hash drift detection, and bounded-budget Python review runners | Zero dependencies; deterministic fail-closed policy hooks, 64k read/tool/time caps, and cross-OS CI |

> **Private vs. Public Scope:** My live execution daemons, ML training pipelines, and payment backends stay in private repos because they hold active strategies, infrastructure configs, and unreleased product code. Rather than leave a blank GitHub profile, I open-sourced the reusable engineering spine underneath them (hermetic CI/CD, Playwright fault-injection gates, and fail-closed agent hooks) so you can inspect how I actually write tests, wire CI, and lock down systems.

---

## Core Stack

- **Testing & QA:** Playwright · pytest · unittest · Mutation Testing · Visual Regression · WCAG Accessibility · Wire-Replay Parity · Static AST Linting · Zod · XML/JSON Schema · Jira
- **CI/CD, Cloud & Linux:** GitHub Actions · Docker · Kubernetes (AWS EKS) · Linux (`Ubuntu`, `systemd`, `ext4`, `journalctl`) · Caddy TLS · Jenkins · PowerShell · Git Hooks · SonarCloud
- **Languages & Web:** Python · C11 (`OpenMP`, `zlib`, `ctypes`) · Java · Node.js · TypeScript · Bash (`SSH`) · Fastify · Express · Stripe Webhooks · Chrome Extensions (MV3)
- **Data, ML & Observability:** PostgreSQL · Oracle SQL · ClickHouse · ACID SQLite · PyTorch (`CUDA`, `bfloat16`) · scikit-learn · Pandas · SciPy · NumPy · `llama.cpp` · Splunk · Kibana · AWS CloudWatch · Wireshark
