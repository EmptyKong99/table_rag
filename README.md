# TableRAG: Reproduction for DSAA5013Q Group 5

This is a reproduction of [TableRAG: Million-Token Table Understanding with Language Models](https://arxiv.org/abs/2410.04797) (NeurIPS 2024), modified from the [official Google Research implementation](https://github.com/google-research/google-research/tree/master/table_rag).

## Team

- **Cheng GU** — Experiment reproduction (Table 4: WTQ SOTA, Table 5: Retrieval ablation)
- **Chenxi HAO** — Dataset pipeline construction (TabFact, BIRD Mini-Dev)
- **Xiaoyang WU** — Additional experiments
- **Yuzhe JIN** — Additional experiments

DSAA5013Q, The Hong Kong University of Science and Technology (Guangzhou), Spring 2026.

## Changes from Original

| File | Change |
|------|--------|
| `agent/model.py` | Added DeepSeek V3 provider (OpenAI-compatible API) |
| `agent/retriever.py` | Added class-level embedder cache (fixes O(N) model reloads) |
| `agent/retriever.py` | LangChain 1.x import compatibility |
| `utils/load_data.py` | Fixed `stop_at=-1` slicing bug |
| `requirements-api.txt` | API-only dependencies (no vLLM) |
| `TabFact_transform/` | TabFact → JSONL conversion pipeline |
| `Bird_transform/` | BIRD Mini-Dev → JSONL conversion pipeline |
| `data/wtq/test.jsonl` | WikiTableQuestions converted (11 MB) |
| `LOCAL_CHANGES.md` | Full documentation of all modifications |

## Setup

```bash
conda create --name tablerag python=3.10 -y
conda activate tablerag
pip install -r requirements-api.txt
pip install sentence-transformers datasets
```

## Data Preparation

### WTQ (for Table 4)
Already included: `data/wtq/test.jsonl`

### TabFact (for Table 2 baseline)
```bash
# See TabFact_transform/README.md
cd TabFact_transform
git clone https://github.com/wenhuchen/Table-Fact-Checking.git data/Table-Fact-Checking
cd data/Table-Fact-Checking && git lfs pull && cd ../..
python scripts/tabfact_to_jsonl.py --tabfact_dir data/Table-Fact-Checking --split test --output output/test.jsonl
cp output/test.jsonl ../data/tabfact/
```

### BIRD Mini-Dev (for Table 5)
```bash
# See Bird_transform/README.md
# Download BIRD Mini-Dev data, then:
cd Bird_transform
python scripts/bird_single_to_jsonl.py --bird_dir data/BIRD/MINIDEV --split mini_dev_sqlite --output output/minidev_single_full.jsonl
cp output/minidev_single_full.jsonl ../data/bird/
```

## Running Experiments

Set your API key first:
```bash
export OPENAI_API_KEY="sk-your-deepseek-key"
export HF_ENDPOINT=https://hf-mirror.com  # if in China
```

### Table 4: WTQ SOTA Comparison
```bash
python run.py \
  --dataset_path data/wtq/test.jsonl \
  --agent_type TableRAG --model_name deepseek-chat \
  --retrieve_mode embed \
  --embed_model_name sentence-transformers/all-MiniLM-L6-v2 \
  --top_k 5 --max_encode_cell 1000 --stop_at 500 --sc 1 \
  --log_dir output/tab4_wtq
python evaluate.py output/tab4_wtq
```

### Table 5: Retrieval Ablation (BM25 / Embed / Hybrid)
```bash
# BM25
python run.py --dataset_path data/bird/minidev_single_full.jsonl \
  --agent_type TableRAG --model_name deepseek-chat \
  --retrieve_mode bm25 --top_k 5 --max_encode_cell 1000 --stop_at -1 --sc 3 \
  --log_dir output/tab5_bm25

# Embed
python run.py --dataset_path data/bird/minidev_single_full.jsonl \
  --agent_type TableRAG --model_name deepseek-chat \
  --retrieve_mode embed \
  --embed_model_name sentence-transformers/all-MiniLM-L6-v2 \
  --top_k 5 --max_encode_cell 1000 --stop_at -1 --sc 3 \
  --log_dir output/tab5_embed

# Hybrid
python run.py --dataset_path data/bird/minidev_single_full.jsonl \
  --agent_type TableRAG --model_name deepseek-chat \
  --retrieve_mode hybrid \
  --embed_model_name sentence-transformers/all-MiniLM-L6-v2 \
  --top_k 5 --max_encode_cell 1000 --stop_at -1 --sc 3 \
  --log_dir output/tab5_hybrid

# Evaluate all
for d in tab5_bm25 tab5_embed tab5_hybrid; do
  python evaluate.py output/$d
done
```

## Results

| Experiment | Dataset | Method | Accuracy |
|-----------|---------|--------|:-------:|
| Table 4 | WTQ (500) | TableRAG (Ours) | **55.2%** |
| Table 4 | WTQ (4344) | TableRAG (Paper) | 57.0% |
| Table 5 | BIRD (86) | BM25 | 44.2% |
| Table 5 | BIRD (86) | Embed (384-d) | 46.5% |
| Table 5 | BIRD (86) | Hybrid | **47.7%** |

Full experiment reports: see `report/` directory.

## Notes

- The original paper uses GPT-3.5 + OpenAI text-embedding-3-large (3072-d). We use DeepSeek V3 + HuggingFace all-MiniLM-L6-v2 (384-d) as a low-cost alternative (total cost ~10 RMB).
- The embedder cache fix in `retriever.py` reduces runtime from ~8 hours to ~1 hour for 500 tables.
- BIRD Mini-Dev data (1.4 GB) must be regenerated from the Bird_transform pipeline; it is not included in the repository.
- See `LOCAL_CHANGES.md` for detailed documentation of all modifications.
