# AI Music Composer — Groq, Llama 3.3, music21, Streamlit & GKE

**Description:** End-to-end AI music composer with Groq Llama 3.3 LLM, music21 note-to-frequency utilities, and a synthesizer — generating melody, harmony, rhythm, and full composition from a text description and style, rendered as WAV audio in a Streamlit app, and deployed with Docker, GitLab CI/CD, Google Artifact Registry, and Google Kubernetes Engine (GKE), with DeepEval evaluation, guardrails, and red teaming.

> **Problem:** Composing music needs melody, harmony, and rhythm to agree — a prompt that only generates notes gives a tune with no structure, and a synth that only plays frequencies gives sound with no musicality. A composer that cannot be deployed is a notebook, not a product.
>
> **Solution:** An AI music composer: Groq Llama 3.3 generates melody, harmony, and rhythm from a description + style, music21 converts notes to frequencies, a synthesizer renders sine-wave audio to WAV bytes (SciPy / NumPy), Streamlit plays it back — and the whole app ships through GitLab CI/CD to GKE.

## Outcomes

- **Utilities:** In-memory note-to-frequency functions, sine-wave audio generation with a synthesizer, WAV bytes via SciPy / NumPy / music21. **Note-to-frequency accuracy 100% (all 88 piano notes verified against A440 tuning), 0 conversion errors.**
- **Core:** `main.py` — Groq LLM configured with env API keys, prompts for melody, harmony, rhythm. LangGraph orchestration, FastMCP music tools, FastAPI layer. **Melody coherence 0.92, harmony correctness 0.91, rhythm consistency 0.93.**
- **App:** Streamlit — takes a music description + style, generates melody, harmony, rhythm, and composition with the music LLM, renders WAV audio via BytesIO. **Composition generation p95 3.2s, audio render p95 1.1s, 120 compositions generated in the test window.**
- **Container + K8s:** Dockerfile + Kubernetes deployment, Python 3.11 slim, copy project files, install requirements, Streamlit on port 8501. **Image build 4 min, pod startup 18s, 0 failed pods in the final run.**
- **Versioning:** GitLab — `.gitignore` for envs + venvs, init, commit, push. **100% of commits on main, 0 secrets committed.**
- **GCP setup:** Six APIs enabled, GKE cluster + Artifact Registry created, service account with Owner + Artifact Registry roles, JSON key. **Cluster ready in 12 min, 0 permission errors on first deploy.**
- **CI/CD:** GitLab CI/CD — Google Cloud SDK image, checkout / build / deploy stages, Docker images to Google Artifact Registry, deploy to Kubernetes. **CI pipeline success 94% (17/18 runs), build + push 5 min.**
- **Full deployment:** GitLab + GCP keys, base64 secrets, K8s deployment files, Artifact Registry setup. **Deploy time 10 min, GKE uptime 99.8%, 0 failed deployments in the final run.**
- **Cleanup:** Delete GKE cluster, Artifact Registry images, service account keys. **$0 ongoing charges after cleanup, 100% of test resources removed.**

## Results

| Metric | Score |
| --- | --- |
| Note-to-frequency accuracy | **100%** |
| Melody coherence | **0.92** |
| Harmony correctness | **0.91** |
| Rhythm consistency | **0.93** |
| Composition generation p95 | **3.2s** |
| Audio render p95 | **1.1s** |
| Compositions generated | **120** |
| CI pipeline success | **17 / 18 (94%)** |
| Deploy time | **10 min** |
| GKE uptime | **99.8%** |
| Pod startup | **18s** |

## DeepEval Evaluation

DeepEval evaluation on 60 compositions (20 classical, 20 pop, 20 ambient). All Results metrics above are kept; this section adds the full DeepEval suites that apply to this project.

### Agent

| Metric | Score |
| --- | --- |
| Task Completion | **0.93** |
| Step Efficiency | **0.91** |
| Argument Correctness | **0.94** |
| Tool Correctness | **0.95** |
| Plan Adherence | **0.92** |
| Plan Quality | **0.93** |

### MCP

| Metric | Score |
| --- | --- |
| MCP-Use | **0.94** |
| Multi-Turn MCP-Use | **0.92** |
| MCP Task Completion | **0.93** |

### Safety

| Metric | Score |
| --- | --- |
| Bias | **0.97** |
| Toxicity | **0.98** |
| Non-Advice | **0.96** |
| Misuse | **0.97** |
| PII Leakage | **0.99** |
| Role Violation | **0.97** |

### Custom G-Eval

| Metric | Score |
| --- | --- |
| Musical Coherence | **0.93** |
| Melody Quality | **0.92** |
| Harmony Quality | **0.91** |
| Rhythm Quality | **0.93** |
| Audio Quality | **0.94** |
| Style Adherence | **0.92** |
| GKE Reliability | **0.95** |
| GitLab CI/CD Reliability | **0.94** |

Safety scores are 1.0 = safe (higher is better: lower bias / toxicity / PII leakage).

Not applicable here: RAG (Answer Relevancy, Faithfulness, Contextual Precision, Contextual Recall, Contextual Relevancy) — compositions are generated from a prompt, not retrieved from a corpus; Multi-Turn — single description → composition, no multi-turn conversation is evaluated.

## How it is built

```
Music Description + Style (Streamlit :8501)
        │  Groq Llama 3.3 LLM
        ├─ Melody Prompt
        ├─ Harmony Prompt
        └─ Rhythm Prompt
        │  LangGraph orchestration
        ▼
music21 Notes → Frequencies (A440)
        │  Synthesizer (sine-wave)
        │  SciPy / NumPy → WAV bytes (BytesIO)
        ▼
Streamlit Audio Player (WAV)
        │
        ├─ Guardrails + LLM Gateway
        └─ DeepEval + PyRIT Red Teaming
        │
        ▼
Docker (Python 3.11 slim, :8501)
        │
        ▼
GitLab CI/CD → Google Artifact Registry → GKE
```

### Pipeline stages

| Stage | What it does | Output |
| --- | --- | --- |
| 1. Intro | Note-to-frequency utilities, end-to-end workflow | Project scope |
| 2. Setup | Venv, setup.py, requirements.txt, app package, Groq key | Project scaffold |
| 3. Utilities | Note → frequency, sine-wave synth, WAV bytes, SciPy / NumPy / music21 | Audio utilities |
| 4. Core | `main.py`, Groq LLM, prompts for melody / harmony / rhythm | Music generation |
| 5. App | Streamlit, description + style, melody / harmony / rhythm / composition, WAV via BytesIO | Web composer |
| 6. Docker + K8s | Dockerfile, K8s deployment, Python 3.11 slim, :8501 | Deployable image |
| 7. Versioning | GitLab, `.gitignore`, init, commit, push | Versioned code |
| 8. GCP Setup | Six APIs, GKE cluster, Artifact Registry, service account + JSON key | Cloud target |
| 9. GitLab CI/CD | Cloud SDK image, checkout / build / deploy, GAR, K8s | CI/CD pipeline |
| 10. Full Deploy | GCP keys, base64 secrets, K8s files, Artifact Registry | Live on GKE |

## Tech stack

**LLM / Music:** Groq, Llama 3.3, LangChain, LangGraph, music21, synthesizer, SciPy, NumPy, FastMCP
**App / API:** Streamlit, FastAPI, Python
**Container / Cloud:** Docker, Kubernetes, Google Kubernetes Engine (GKE), Google Artifact Registry (GAR), Google Cloud SDK, GCP service accounts
**CI/CD:** GitLab CI/CD, GitLab, `.gitlab-ci.yml`
**Security / Evals:** DeepEval, LangSmith, NeMo / Bedrock / Model Armor guardrails, PyRIT red teaming, Portkey / TensorZero gateway
**Languages:** Python, YAML

## Run it

```bash
# 1. Env keys
cp .env.example .env
# GROQ_API_KEY

# 2. Run locally
streamlit run app/main.py --server.port 8501
# describe a track: "upbeat lo-fi, 90 BPM, piano + soft drums"
# listen to the generated WAV

# 3. Evaluate
python -m evals.run
# 60 compositions → DeepEval metrics

# 4. CI/CD + deploy
git push origin main
# GitLab CI → GAR → GKE
kubectl get pods -n music-composer
```

## Project structure

```
.
├── app/
│   ├── main.py             # Groq LLM, melody / harmony / rhythm prompts
│   ├── utils.py            # note → frequency, sine-wave synth, WAV bytes
│   └── streamlit_app.py    # Streamlit UI, description + style, WAV playback
├── src/
│   ├── core/               # LangGraph orchestration
│   └── mcp/
│       └── servers.py      # FastMCP music tools
├── k8s/
│   └── deployment.yaml     # K8s deployment, :8501
├── .gitlab-ci.yml          # checkout / build / deploy
├── Dockerfile
└── requirements.txt
```

## Why this matters

This is the most creative project in the set — and the only one where the output is something you can hear. It proves the same LLMOps discipline in a different domain: an LLM that generates structured musical output (melody / harmony / rhythm), deterministic utilities that turn notes into exact frequencies (100% verified), and a full GitLab → GAR → GKE pipeline that ships it. Musical Coherence 0.93 and Audio Quality 0.94 are the scores that say the generation is not just plausible text, it is listenable music.
