<p align="center"><img src="assets/profile-banner.svg" alt="Build. Challenge. Verify. — AI engineering with inspectable evidence" width="100%"></p>

# Vinsy Moyya

**AI/ML engineer · Agent evaluation · Scientific machine learning**

I build tools that check an AI system’s work. In [Document Groundwork](https://github.com/vinsymoyya/document-groundwork-rag), that means finding the exact quotation behind an answer. In [RecommissionBench](https://github.com/vinsymoyya/recommission-bench), it means running an agent’s repair against incidents it hasn’t seen.

I work on LLM evaluation at **Handshake AI** and hold **Platinum** recognition in the Handshake AI Fellowship. I’m based in India and open to AI/ML engineering roles and research collaborations.

[Portfolio](https://vinsy-moyya.vinsyoffice.chatgpt.site) · [LinkedIn](https://www.linkedin.com/in/vinsy-m-77677323a/) · [Kaggle](https://www.kaggle.com/vinsymoyya) · [ORCID](https://orcid.org/0009-0003-0042-3556)

## Featured projects

**[RecommissionBench](https://github.com/vinsymoyya/recommission-bench) · Engineering benchmarks for coding agents**

I test whether an agent’s code still works when the inputs change. In the v2 pilot, Qwen3 8B passed the public spacecraft telemetry example but handled only **6 of 24** held-out cases correctly. I published the [results and failure analysis](https://github.com/vinsymoyya/recommission-bench/blob/main/v2/RESULTS.md) alongside a [Kaggle practice task](https://www.kaggle.com/benchmarks/tasks/vinsymoyya/recommissionbench-v2-repairs/1).

**[Evidence Loop](https://github.com/vinsymoyya/evidence-loop-ple) · [Physical-Engineering’s Last Exam](https://www.kaggle.com/competitions/physical-engineerings-last-exam)**

I built this Kaggle competition agent to read project files, spreadsheet rows and drawing annotations. It uses GPT-OSS 120B to produce engineering deliverables. It inspects the generated files and reports what it could check, including geometry constraints in building models.

**[Document Groundwork](https://github.com/vinsymoyya/document-groundwork-rag) · Local PDF question answering**

I paired TF-IDF retrieval with a local model served by Ollama. The server verifies each quotation against its source page and declines to answer when it can’t verify the evidence. [See the interface](https://github.com/vinsymoyya/document-groundwork-rag/blob/main/demo.png) or inspect the [five recorded smoke tests](https://github.com/vinsymoyya/document-groundwork-rag/blob/main/evaluation.json).

## Kaggle competitions

| Competition | What I worked on |
| --- | --- |
| [Name That LLM](https://www.kaggle.com/competitions/name-that-llm) | Identifying which model wrote a response by combining predictions across related answers. |
| [Generalist Gaming Agent](https://www.kaggle.com/competitions/generalist-gaming-agent) | Predicting when to act from a sequence of game frames. |
| [NeurIPS Smart Buildings](https://www.kaggle.com/competitions/neurips-2026-smart-buildings) | Adapting HVAC control to occupancy and seasonal changes. |
| [Google Verifiable Quantum Circuit Compilation](https://www.kaggle.com/competitions/google-verifiable-quantum-circuit-compilation) | Testing circuit transformations for correctness and resource cost. |
| [Santa 2026](https://www.kaggle.com/competitions/santa-2026) · [Squares in Squares](https://www.kaggle.com/competitions/squares-in-squares) | Adapting community solutions and independently checking instruction sequences and geometric packings. |
| [QuanLLM](https://www.kaggle.com/competitions/meaworm-tech-quanllm-prompt-attack-detection-dec-2026) | Classifying ten types of prompt attacks. My submission scored **0.8587 macro F1** on the final private leaderboard. |

## Merged open-source contributions

- [Pydantic Settings](https://github.com/pydantic/pydantic-settings/pull/1158) now refreshes the cached Google Cloud project when an earlier settings source changes.
- [LlamaIndex LiteParse](https://github.com/run-llama/liteparse/pull/586) can start parsing workers when the parent Node.js process runs code from standard input.
- [Quantinuum’s pytket–Qiskit adapter](https://github.com/Quantinuum/pytket-qiskit/pull/559) preserves evolution time and qubit ordering when converting Pauli evolution gates.
- [ZenML](https://github.com/zenml-io/zenml/pull/5401) shows deployment progress and tells developers where to find logs after a timeout.
- [AWS SAM CLI](https://github.com/aws/aws-sam-cli/pull/9413) backs off and retries when AWS X-Ray throttles requests.

<details>
<summary>Browse my upstream pull requests by organization</summary>

| Ecosystem | Organizations |
| --- | --- |
| Cloud & developer tools | [AWS](https://github.com/search?type=pullrequests&q=is%3Apr%20author%3Avinsymoyya%20org%3Aaws) · [Pydantic](https://github.com/search?type=pullrequests&q=is%3Apr%20author%3Avinsymoyya%20org%3Apydantic) · [Quix](https://github.com/search?type=pullrequests&q=is%3Apr%20author%3Avinsymoyya%20org%3Aquixio) · [Google](https://github.com/search?type=pullrequests&q=is%3Apr%20author%3Avinsymoyya%20org%3Agoogle) · [Tines](https://github.com/search?type=pullrequests&q=is%3Apr%20author%3Avinsymoyya%20org%3Atines) |
| AI systems & infrastructure | [LlamaIndex / run-llama](https://github.com/search?type=pullrequests&q=is%3Apr%20author%3Avinsymoyya%20org%3Arun-llama) · [ElevenLabs](https://github.com/search?type=pullrequests&q=is%3Apr%20author%3Avinsymoyya%20org%3Aelevenlabs) · [Qdrant](https://github.com/search?type=pullrequests&q=is%3Apr%20author%3Avinsymoyya%20org%3Aqdrant) · [SurrealDB](https://github.com/search?type=pullrequests&q=is%3Apr%20author%3Avinsymoyya%20org%3Asurrealdb) · [V7 Labs](https://github.com/search?type=pullrequests&q=is%3Apr%20author%3Avinsymoyya%20org%3Av7labs) · [BentoML](https://github.com/search?type=pullrequests&q=is%3Apr%20author%3Avinsymoyya%20org%3Abentoml) · [Baseten](https://github.com/search?type=pullrequests&q=is%3Apr%20author%3Avinsymoyya%20org%3Abasetenlabs) · [ZenML](https://github.com/search?type=pullrequests&q=is%3Apr%20author%3Avinsymoyya%20org%3Azenml-io) · [Doubleword](https://github.com/search?type=pullrequests&q=is%3Apr%20author%3Avinsymoyya%20org%3Adoublewordai) |
| Scientific & quantum software | [Quantinuum](https://github.com/search?type=pullrequests&q=is%3Apr%20author%3Avinsymoyya%20org%3AQuantinuum) |
| Evaluation & observability | [Evidently AI](https://github.com/search?type=pullrequests&q=is%3Apr%20author%3Avinsymoyya%20org%3Aevidentlyai) · [Cleanlab](https://github.com/search?type=pullrequests&q=is%3Apr%20author%3Avinsymoyya%20org%3Acleanlab) · [Braintrust](https://github.com/search?type=pullrequests&q=is%3Apr%20author%3Avinsymoyya%20org%3Abraintrustdata) |

[All upstream pull requests](https://github.com/search?type=pullrequests&q=author%3Avinsymoyya%20is%3Apr%20-user%3Avinsymoyya)

</details>

## Scientific ML and inverse problems

- **[K-Sentinel](https://github.com/vinsymoyya/k-sentinel)** tests how often independent Fourier measurements expose errors in MRI reconstructions. The [exploratory M4Raw study](https://github.com/vinsymoyya/k-sentinel/blob/main/research/real-acquisition/REPORT.md) covers 180 acquisitions from 100 volunteers. Fine-tuning did not improve on the frozen CNN in the primary experiment.
- **[Inverse Witness](https://github.com/vinsymoyya/inverse-witness)** finds different sources that fit the same measurements and selects the next sensor to reduce uncertainty. Its [hardware study](https://github.com/vinsymoyya/inverse-witness/blob/codex/research-release/paper/ACQUISITION_STUDY.md) documents where a model failed to transfer between recordings.
- **[PA Recon Lab](https://github.com/vinsymoyya/pa-recon-lab)** compares PyTorch reconstruction models under detector noise and dropout. A separate [two-device study](https://github.com/vinsymoyya/pa-recon-lab/blob/main/docs/ACQUISITION_FAILURES.md) examines acquisition geometry and calibration on a physical phantom.

## Skills and experience

I design terminal tasks and graders, including work on **Terminal-Bench 2 and 3**. I use Python, PyTorch, NumPy, pandas and scikit-learn for experiments, and FastAPI, Docker, AWS and GCP for deployment. My agent workflows use LangChain, CrewAI, retrieval-augmented generation and n8n.

I’ve taught agentic AI at Datavalley, worked on machine learning at Dyne and built Java and Spring Boot applications through TalentNet (Wipro). My toolkit also includes SQL and TypeScript. Outside ML, I built [Exam Arena](https://github.com/vinsymoyya/exam-arena), a browser app for timed practice across 20 Indian exam tracks.

<details>
<summary>AI evaluation platforms</summary>

| | | | |
| --- | --- | --- | --- |
| **Toptal** | **Handshake AI** | **Alignerr** | **Crossing Hurdles** |
| **Deccan Experts** | **AfterQuery Experts** | **Turing** | **Mercor** |

</details>
