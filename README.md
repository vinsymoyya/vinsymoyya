<p align="center"><img src="assets/profile-banner.svg" alt="Build. Challenge. Verify. — AI engineering with inspectable evidence" width="100%"></p>

# Vinsy Moyya

**AI/ML Engineer · LLM Evaluation & Terminal Benchmarking · Agentic AI · Scientific ML**

I build AI workflows, investigate model failures, and contribute fixes to the tools behind them. My work connects hands-on engineering with reproducible evaluation: clear assumptions, useful edge cases, and evidence another person can inspect.

[Portfolio](https://vinsy-moyya.vinsyoffice.chatgpt.site) · [LinkedIn](https://www.linkedin.com/in/vinsy-m-77677323a/) · [Kaggle](https://www.kaggle.com/vinsymoyya) · [ORCID](https://orcid.org/0009-0003-0042-3556)

## What I work on

- **LLM evaluation & benchmarking:** model accuracy, reasoning, difficult cases, and structured feedback. My experience includes Terminal-Bench 2 and 3 tasks.
- **Agentic AI:** agent orchestration, retrieval-augmented generation, and practical automation with LangChain, CrewAI, and n8n.
- **Open-source engineering:** reproducible bug reports, scoped fixes, and regression checks across AI systems, SDKs, data tools, and cloud infrastructure.
- **Scientific ML:** reconstruction, inverse problems, measurement uncertainty, and the limits of model generalization.

## AI evaluation platforms

My work at **Handshake AI** focuses on AI evaluation and LLM benchmarking. I hold **Platinum-tier recognition in the Handshake AI Fellowship**.

I'm active across the following AI evaluation platforms:

| | | | |
| --- | --- | --- | --- |
| **Toptal** | **Handshake AI** | **Alignerr** | **Crossing Hurdles** |
| **Deccan Experts** | **AfterQuery Experts** | **Turing** | **Mercor** |

My evaluation focus is on making model behavior easier to assess: explicit criteria, reproducible tasks, reasoning checks, and actionable failure analysis.

## Open-source contributions

I contribute across the following organizations and ecosystems. Each name links to my authored upstream pull requests.

| Ecosystem | Organizations |
| --- | --- |
| Cloud & developer tools | [AWS](https://github.com/pulls?q=is%3Apr%20author%3Avinsymoyya%20org%3Aaws) · [Pydantic](https://github.com/pulls?q=is%3Apr%20author%3Avinsymoyya%20org%3Apydantic) · [Quix](https://github.com/pulls?q=is%3Apr%20author%3Avinsymoyya%20org%3Aquixio) · [Google](https://github.com/pulls?q=is%3Apr%20author%3Avinsymoyya%20org%3Agoogle) · [Tines](https://github.com/pulls?q=is%3Apr%20author%3Avinsymoyya%20org%3Atines) |
| AI systems & infrastructure | [LlamaIndex / run-llama](https://github.com/pulls?q=is%3Apr%20author%3Avinsymoyya%20org%3Arun-llama) · [ElevenLabs](https://github.com/pulls?q=is%3Apr%20author%3Avinsymoyya%20org%3Aelevenlabs) · [Qdrant](https://github.com/pulls?q=is%3Apr%20author%3Avinsymoyya%20org%3Aqdrant) · [SurrealDB](https://github.com/pulls?q=is%3Apr%20author%3Avinsymoyya%20org%3Asurrealdb) · [V7 Labs](https://github.com/pulls?q=is%3Apr%20author%3Avinsymoyya%20org%3Av7labs) · [BentoML](https://github.com/pulls?q=is%3Apr%20author%3Avinsymoyya%20org%3Abentoml) · [Baseten](https://github.com/pulls?q=is%3Apr%20author%3Avinsymoyya%20org%3Abasetenlabs) · [ZenML](https://github.com/pulls?q=is%3Apr%20author%3Avinsymoyya%20org%3Azenml-io) · [Doubleword](https://github.com/pulls?q=is%3Apr%20author%3Avinsymoyya%20org%3Adoublewordai) |
| Scientific & quantum software | [Quantinuum](https://github.com/pulls?q=is%3Apr%20author%3Avinsymoyya%20org%3AQuantinuum) |
| Evaluation & observability | [Evidently AI](https://github.com/pulls?q=is%3Apr%20author%3Avinsymoyya%20org%3Aevidentlyai) · [Cleanlab](https://github.com/pulls?q=is%3Apr%20author%3Avinsymoyya%20org%3Acleanlab) · [Braintrust](https://github.com/pulls?q=is%3Apr%20author%3Avinsymoyya%20org%3Abraintrustdata) |

### Selected engineering contributions

| Area | Example |
| --- | --- |
| Cloud tooling | [AWS Lambda Builders](https://github.com/aws/aws-lambda-builders/pull/954): validate uv exports while preserving lock options. |
| Agent workflows | [LlamaIndex / llama-agents](https://github.com/run-llama/llama-agents/pull/863): bind waiter timeouts to the registration that created them. |
| SDK behavior | [ElevenLabs Python](https://github.com/elevenlabs/elevenlabs-python/pull/927): respect custom HTTP client timeouts. |
| Data handling | [Pydantic / aioaws](https://github.com/pydantic/aioaws/pull/64): escape object keys in S3 multi-object deletion XML. |
| Evaluation | [Braintrust / AutoEvals](https://github.com/braintrustdata/autoevals/pull/267): preserve explicit `None` overrides in partial scorers. |
| Go APIs | [Tines Go SDK](https://github.com/tines/go-sdk/pull/35): yield records before fetching the next page. |

[Explore all upstream pull requests](https://github.com/pulls?q=is%3Apr%20author%3Avinsymoyya%20-user%3Avinsymoyya)

## Research projects

### [K-Sentinel](https://github.com/vinsymoyya/k-sentinel)
**When can an MRI reconstruction fit its measurements and still contain an unsupported structure?**

An open benchmark of reconstruction errors and independent Fourier audits, with synthetic controls, open CNN weights, reproducible experiments, and an exploratory real-MRI extension. The work documents failure cases and the limits of audit sensitivity.

[Real-acquisition report](https://github.com/vinsymoyya/k-sentinel/blob/main/research/real-acquisition/REPORT.md) · [Validation catalogue](https://github.com/vinsymoyya/k-sentinel/blob/main/VALIDATION.md) · [Run the experiments](https://github.com/vinsymoyya/k-sentinel#try-the-synthetic-benchmark-on-a-cpu)

### [Inverse Witness](https://github.com/vinsymoyya/inverse-witness)
**What do the measurements leave ambiguous, and which measurement should come next?**

A toolkit for bounded linear inverse problems: conflicting admissible source fields, checked bounds on a requested quantity, and measurement selection. An independent checker uses exact rational arithmetic. The measured-acquisition study retains model-transfer failures alongside the certificates.

[Methods](https://github.com/vinsymoyya/inverse-witness/blob/codex/research-release/paper/METHODS.md) · [Acquisition study](https://github.com/vinsymoyya/inverse-witness/blob/codex/research-release/paper/ACQUISITION_STUDY.md) · [Try the toolkit](https://github.com/vinsymoyya/inverse-witness#run-the-example)

### [PA Recon Lab](https://github.com/vinsymoyya/pa-recon-lab)
**How does reconstruction behave when acquisition conditions change?**

A PyTorch toolkit for photoacoustic reconstruction, acquisition stress tests, and uncertainty experiments. Includes a synthetic GPU pilot, public checkpoints, reproducible evaluation, and measured-phantom acquisition diagnostics that expose geometry and calibration mismatches.

[Acquisition failure study](https://github.com/vinsymoyya/pa-recon-lab/blob/main/docs/ACQUISITION_FAILURES.md) · [Pilot report](https://github.com/vinsymoyya/pa-recon-lab/blob/main/paper/PILOT_REPORT.md) · [Run the toolkit](https://github.com/vinsymoyya/pa-recon-lab#quickstart)

*These are exploratory research projects with unreviewed reports. Their results do not establish clinical validity or generalization across devices and acquisitions.*

## Engineering toolkit

| Focus | Tools |
| --- | --- |
| ML & evaluation | Python · PyTorch · NumPy · pandas · scikit-learn |
| AI workflows | LangChain · CrewAI · RAG · FastAPI · n8n |
| Software & infrastructure | SQL · Docker · AWS · GCP · Java · Spring Boot · TypeScript |

My background includes AI evaluation at Handshake AI, agentic AI training at Datavalley, ML research at Dyne, and Java full-stack development through TalentNet (Wipro).

**Based in India · Open to AI/ML engineering, LLM evaluation, and research collaborations.**

[Let's connect on LinkedIn](https://www.linkedin.com/in/vinsy-m-77677323a/) · [Explore my portfolio](https://vinsy-moyya.vinsyoffice.chatgpt.site)
