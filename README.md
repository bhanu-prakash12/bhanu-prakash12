# Hi, I'm Bhanu Prakash Gopularam 👋

I build, evaluate, and ship applied ML and LLM systems. I focus on reproducible experiments, honest metrics, error analysis, and clear limitations.

## 🚀 Try my work

| Project | What it is |
|---|---|
| [AI Engineering Projects](https://huggingface.co/spaces/bhanuprakashg/ai-food) | Five demos in one app: student dropout risk (LightGBM + SHAP), a RAG study assistant, LoRA medical Q&A (base vs. tuned), fraud-model drift monitoring, and Food Lens (CLIP + USDA + SmolVLM) |
| [Banking77 Intent Classifier](https://huggingface.co/spaces/bhanuprakashg/banking77-intent-classifier) | Live demo of a fine-tuned DistilBERT that classifies banking messages into 77 intents, with a confidence threshold |
| [Banking77 DistilBERT model](https://huggingface.co/bhanuprakashg/distilbert-base-uncased-banking77-intent) | The model behind the demo: 91.85% test accuracy, error analysis, and comparison with published models |
| [GAIA Agent](https://huggingface.co/spaces/bhanuprakashg/Final_Assignment_Template) | A LangGraph ReAct agent with Gemini and tools, built for the Hugging Face Agents Course |

## 🧪 Applied ML & LLM engineering projects

Six independent projects with source code, setup instructions, results, and project-specific limitations:

| Project | What it explores | Selected result |
|---|---|---|
| [Banking Intent: Encoder vs. LLM](https://github.com/bhanu-prakash12/banking-intent-encoder-vs-llm-benchmark) | DistilBERT vs. LoRA-tuned and zero-shot LLMs for 77-class intent classification | DistilBERT: 91.61% accuracy across 3 seeds at 3.6 ms p50; Llama 1B + LoRA: 93.05% at 17.5 ms p50 (1 seed) |
| [Out-of-Scope Intent Guard](https://github.com/bhanu-prakash12/intent-classifier-out-of-scope-guard) | Detecting off-topic inputs and abstaining instead of making an intent prediction | kNN guard: 0.9979 AUROC; abstained on 99.3% of off-topic messages |
| [ML Model Drift Monitoring Service](https://github.com/bhanu-prakash12/ml-model-drift-monitoring-service) | A FastAPI service with drift detectors and Prometheus metrics | 0 false alarms across 15 clean-traffic checks; detected an out-of-scope flood with 5 of 6 detectors |
| [LLM Agent Policy Guard & Audit Log](https://github.com/bhanu-prakash12/llm-agent-policy-guard-and-audit-log) | Enforcing action policies and recording tamper-evident audit events | Attack success fell from 20.6% without the guard to 0% with it across 63 runs |
| [Local LLM Serving Benchmark](https://github.com/bhanu-prakash12/local-llm-serving-benchmark-apple-silicon) | Comparing MLX, Ollama, and Hugging Face serving on Apple Silicon | 1k-token prompt decode: MLX 184.5, Ollama 102.5 (136.2 on re-check), and Hugging Face 45.2 tokens/s |
| [LLM App Regression Testing Toolkit](https://github.com/bhanu-prakash12/llm-app-regression-testing-toolkit) | Evaluating prompts and models with a regression gate for CI | Detected a pass-rate drop from 93.3% to 0% and failed the comparison gate |

Results are experiment-specific and have limitations, including single-seed comparisons and untested platforms. Each repository's README documents its methodology and caveats.

## 🧰 What I work on
- Language-model fine-tuning (including LoRA) and evaluation
- Model monitoring and drift detection
- RAG, graph-based workflows, and LangGraph
- Agentic AI systems, observability, and evaluation

## 🎓 Certifications
- **Hugging Face Agents Course**: Certificate of Excellence (2026-11-11). Final project: [GAIA Agent](https://huggingface.co/spaces/bhanuprakashg/Final_Assignment_Template), a LangGraph ReAct agent with Gemini and tools.

## 📚 Learning in public
I share notebooks and projects on fine-tuning, transformers, agents, and ML fundamentals in my repositories.

## 🔗 Find me
- 🤗 [Hugging Face](https://huggingface.co/bhanuprakashg)
- 💼 [LinkedIn](https://www.linkedin.com/in/gbhanuprakash)
