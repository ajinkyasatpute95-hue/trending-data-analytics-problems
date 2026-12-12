# Python for AI/ML: 2026 Learning Roadmap

A step-by-step path through the Python tools and algorithms that matter most for AI and ML work right now. Each stage has what to learn, one mini-project, and a "done when" checklist. Several mini-projects reuse the [problem sets](../problems) in this repo, so you practise on real data.

**Pace:** about 2 weeks per stage at 6–8 hours a week. Stages 1–3 are the foundation; after that you can jump around.

**Note:** written in December 2026, based on the state of the ecosystem in mid-2026. Library APIs move fast, so check the official docs linked in each stage.

---

## Stage 1 · Modern Python setup

**Learn**
- [uv](https://docs.astral.sh/uv/): projects, virtual environments, dependencies and lock files
- [Ruff](https://docs.astral.sh/ruff/): linting and formatting
- Type hints, `dataclasses`, and Pydantic v2 models
- Python 3.13/3.14 features: the free-threaded (no-GIL) build and the experimental JIT
- `pytest` basics

**Mini-project: "ML project template"**
Create a reusable project skeleton with `uv init`, a `src/` layout, Ruff config, a Pydantic config model, a `pytest` test, and a `Makefile` or `justfile` with `lint`, `test` and `run` commands.

**Done when**
- [ ] `uv sync && uv run pytest` works on a fresh clone
- [ ] Ruff passes with no warnings
- [ ] You can explain when free-threaded Python helps (CPU-bound threads) and when it doesn't

---

## Stage 2 · Fast data handling

**Learn**
- [Polars](https://docs.pola.rs/): expressions, lazy frames, `group_by`, joins
- [DuckDB](https://duckdb.org/docs/): SQL directly on CSV and Parquet
- PyArrow and Parquet as the common format between tools

**Mini-project: "pandas vs. Polars vs. DuckDB"**
Use [Problem 04 (Europe deprivation)](../problems/04-europe-material-deprivation.md). Answer its Level 1 and Level 2 questions three times, once each in pandas, Polars and DuckDB SQL. Time each one and compare the code.

**Done when**
- [ ] Same answers from all three tools
- [ ] A short table of runtime and lines of code
- [ ] You can write a Polars lazy query and explain why it is faster

---

## Stage 3 · PyTorch fundamentals

**Learn**
- [PyTorch](https://pytorch.org/tutorials/): tensors, autograd, `nn.Module`, `DataLoader`, training loops
- `torch.compile` for speed-ups
- Mixed precision (`bf16`) and checkpointing

**Mini-project: "Tabular model two ways"**
Use [Problem 01 (employee attrition)](../problems/01-employee-attrition.md). Build a gradient-boosted baseline, then a small PyTorch MLP with embeddings for categorical columns. Compare cross-validated ROC AUC and training time with and without `torch.compile`.

**Done when**
- [ ] Training loop written by hand (no high-level trainer)
- [ ] Honest comparison: does the neural net beat gradient boosting? (often it doesn't on tables)

---

## Stage 4 · Build a transformer from scratch

**Learn**
- Tokenisation (byte-pair encoding)
- Self-attention, multi-head attention, positional encodings (RoPE)
- Layer norm, residual connections, the decoder-only architecture
- Efficient attention (PyTorch's `scaled_dot_product_attention`)

**Mini-project: "Tiny GPT"**
Train a character-level or small BPE GPT (a few million parameters) on a text corpus you choose, such as public-domain books. Generate text and plot the training loss.

**Done when**
- [ ] Attention written by hand, then swapped for `scaled_dot_product_attention` with the same output
- [ ] You can explain every line of the model

---

## Stage 5 · Fine-tuning with Hugging Face

**Learn**
- [Transformers](https://huggingface.co/docs/transformers): loading models and tokenisers
- [PEFT](https://huggingface.co/docs/peft): LoRA and QLoRA
- [TRL](https://huggingface.co/docs/trl): supervised fine-tuning, DPO, GRPO
- Quantisation basics (4-bit, 8-bit)

**Mini-project: "Domain classifier + small LLM fine-tune"**
1. Fine-tune a small encoder (e.g. DeBERTa-v3-small) for text classification. [Problem 09 (Name That LLM)](../problems/09-name-that-llm-text-analytics.md) is a good dataset; follow the competition's rules.
2. LoRA-fine-tune a small open LLM (1–3B parameters) on a few hundred instruction examples in a style you choose, such as marketing copy in a brand voice.

**Done when**
- [ ] Before/after metrics or side-by-side outputs
- [ ] You can explain what LoRA changes and why it is cheap

---

## Stage 6 · RAG, agents and structured outputs

**Learn**
- Embeddings and vector search (FAISS, Qdrant, Chroma or pgvector)
- Chunking, retrieval, re-ranking, and citing sources
- Structured outputs with Pydantic schemas
- Agents and tool use: [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) Python SDK, LangGraph or Pydantic AI
- Evals: building a small test set and scoring answers

**Mini-project: "Ask my problem sets"**
Build a RAG app over the 12 problem files in this repo. Serve it with [FastAPI](https://fastapi.tiangolo.com/) and a [Gradio](https://www.gradio.app/) or Streamlit UI. Then expose a `search_problems` tool through an MCP server so an AI assistant can call it.

**Done when**
- [ ] 20-question eval set with answer accuracy and citation accuracy scores
- [ ] Answers cite the problem file they came from
- [ ] The MCP tool works from an MCP-compatible client

---

## Stage 7 · Serving and MLOps

**Learn**
- Local and server inference: Ollama, llama.cpp, [vLLM](https://docs.vllm.ai/)
- Experiment tracking: [MLflow](https://mlflow.org/docs/latest/index.html) or Weights & Biases
- Exporting models with ONNX
- Docker basics; scaling out with Ray

**Mini-project: "Ship the attrition model"**
Package your Stage 3 model as a FastAPI service with a Pydantic request schema, track runs in MLflow, put it in Docker, and add a `/health` endpoint and a simple load test.

**Done when**
- [ ] `docker run` serves predictions
- [ ] Every model version is linked to an MLflow run

---

## Stage 8 · Pick one advanced algorithm

Implement one of these from a paper, in plain PyTorch or JAX:

| Topic | Why it matters | Starter idea |
|---|---|---|
| Mixture of Experts (MoE) | Used in many current large models | Add an MoE feed-forward layer to your Tiny GPT and compare loss per compute |
| State-space models (Mamba) | Long sequences without attention's cost | Implement a simplified selective-scan layer and compare it on long text |
| Diffusion / flow matching | Image, audio and video generation | Train a small flow-matching model on MNIST or Fashion-MNIST |
| GRPO (reinforcement learning for reasoning) | How models learn step-by-step reasoning | Use TRL's GRPO trainer on a small model with simple math problems and a reward function |
| Kolmogorov-Arnold Networks (KANs) | Learnable activations, more interpretable | Compare a KAN with an MLP on a small regression task |
| Conformal prediction | Reliable uncertainty for any model | Add prediction sets or intervals to your attrition model |
| Causal inference (DoWhy, EconML) | "Did X cause Y?" for marketing and policy | Estimate the effect of a treatment on a public dataset, with refutation tests |
| Custom GPU kernels ([Triton](https://triton-lang.org/)) | Speed beyond library defaults | Write a fused softmax or layer-norm kernel and benchmark it |

**Done when**
- [ ] A writeup using [`../templates/solution-template.md`](../templates/solution-template.md)
- [ ] Results compared against a simple baseline

---

## Tracking your progress

Copy this into an issue or your own notes and tick it off:

- [ ] Stage 1 · Modern Python setup
- [ ] Stage 2 · Fast data handling
- [ ] Stage 3 · PyTorch fundamentals
- [ ] Stage 4 · Transformer from scratch
- [ ] Stage 5 · Fine-tuning with Hugging Face
- [ ] Stage 6 · RAG, agents and structured outputs
- [ ] Stage 7 · Serving and MLOps
- [ ] Stage 8 · Advanced algorithm: ______________
