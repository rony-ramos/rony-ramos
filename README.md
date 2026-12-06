# Rony Ramos

**Information Systems Engineering @ USIL · Lima, Peru**

I engineer AI, data and optimization systems end to end, from model evaluation to cloud deployment.
Interests: data-centric AI, evaluation and reliability of AI systems, document intelligence, parallel computing, cryptanalysis, mathematical optimization.

---

## Featured work

### Applied AI & document intelligence

**[Invoice_Agent](https://github.com/rony-ramos/Invoice_Agent)** · [live demo](https://ca-invoice-agent-web-dev.calmrock-a2652613.northcentralus.azurecontainerapps.io) · [models & dataset (gated)](https://huggingface.co/prxhh)

Extracts structured data from handwritten Spanish invoices without trusting a VLM blindly: RapidOCR with deterministic routing to a fine-tuned TrOCR, a Foundry VLM for structuring, cross-checks against local reads, and strict Decimal / JSON Schema validation.

- Synthetic evaluation: handwritten CER 0.2846 → 0.0033 on a held-out 1,000-sample split of a 5,000-invoice synthetic dataset; 0 silent errors on a 24-invoice synthetic head-to-head benchmark. These are not production accuracy figures; real-world evaluation is pending.
- 708 offline tests; deployed on Azure Container Apps with Bicep, managed identity and no shared keys.

### Data engineering & automation

**[Observatory_yt_discovery](https://github.com/rony-ramos/Observatory_yt_discovery)**

Traceable discovery of YouTube videos for higher-education research without consuming search-API quota: yt-dlp queries planned from a versioned keyword dictionary, metadata enrichment, and filters by institution, source country, date and minimum comments.

- Every run writes a manifest, raw results and rejection reasons; an experiment suite compares five keyword-dictionary profiles.

### Software architecture & backend systems

**[SistemaHospitalarioInventario](https://github.com/rony-ramos/SistemaHospitalarioInventario)**

Layered Java EE backend (servlets, services, DAO, beans) for hospital purchase orders and supply intake, with MySQL seeded through Docker Compose and Mockito tests.

### Mathematical optimization & parallel computing

**[minizinc-fscip-integration](https://github.com/rony-ramos/minizinc-fscip-integration)** + [minizinc-fscip-dojocrypt](https://github.com/rony-ramos/minizinc-fscip-dojocrypt)

FiberSCIP runs as an external orchestrator, not a library, so MiniZinc cannot call it natively. This layer adds a solver config, a wrapper that maps MiniZinc flags to FiberSCIP, and a normalizer that turns its logs into FlatZinc solutions. The companion repo installs SCIP 10.0.0 and MiniZinc 2.9.4 rootless, with no sudo, in 7 idempotent phases.

**[SistemaOptimizacionRodrik_DSS](https://github.com/rony-ramos/SistemaOptimizacionRodrik_DSS)**

Desktop decision-support app that drives a LINGO mixed-integer model over SQL Server for fleet routing and truck assignment under a budget constraint.

- Tightened the Big-M coefficient (10,000 → 400) and set a 0.1% MIP-gap tolerance to shorten solve times.

### Cryptanalysis & scientific computing

**[Crypto-TII/claasp](https://github.com/Crypto-TII/claasp)**: TII's library for automated analysis of symmetric primitives.

- Two merged pull requests: IDEA block cipher with an IDEA_MODMUL component and vectorized evaluation ([#375](https://github.com/Crypto-TII/claasp/pull/375)), and standardized MiniZinc variable and constraint handling ([#402](https://github.com/Crypto-TII/claasp/pull/402)).

**Also:** [Vision-MVP](https://github.com/rony-ramos/Vision-MVP), a multi-process computer-vision prototype for tray-placement inspection and operator ergonomics monitoring, with SQLite persistence and a Streamlit dashboard.

## Stack

**AI/ML** PyTorch · Hugging Face Transformers · TrOCR · RapidOCR · OpenCV · MediaPipe · YOLO-World  
**Backend & data** Python · FastAPI · Gradio · Java (Servlets, Maven) · SQL Server · MySQL · SQLite  
**Optimization** MiniZinc · SCIP / FiberSCIP · LINGO · CLAASP  
**Cloud & infra** Azure Container Apps · Bicep · Docker · Cloudflare Turnstile

[LinkedIn](https://www.linkedin.com/in/rony-ramos-arevalo-247668244/) · [Hugging Face](https://huggingface.co/prxhh)
