# TableRAG 本地改动与配置说明

本文档记录相对 [Google TableRAG 原始代码](https://github.com/google-research/google-research/tree/master/table_rag) 所做的**数据集对齐、环境安装、源码修补**等工作，便于复现与交接。

> 原始 `README.md` 未改动；本文档为额外补充。

---

## 1. 背景与数据集选型

### 1.1 官方数据缺失

原仓库 README 中的 `bird_qa.tar.gz` / `arcade_qa.tar.gz` 下载链接长期不可用，仓库内**未自带**任何 jsonl 数据。

### 1.2 为何不直接用 BIRD text-to-SQL

论文中的 **BirdQA** 由 BIRD-SQL **子集转换**而来（308 条、单表、表格问答），与常见的 **BIRD text-to-SQL**（多表 SQLite + SQL 标注）任务与格式均不同，**不能**直接将 BIRD 官方包喂给本仓库。

### 1.3 数据集与文档


| 任务                       | 文档目录                                                         | 推荐产物                                  |
| ------------------------ | ------------------------------------------------------------ | ------------------------------------- |
| **TabFact**（默认任务，Yes/No） | `[TabFact_transform/README.md](TabFact_transform/README.md)` | `data/tabfact/test.jsonl`             |
| **Bird**（表格 QA，字符串答案）    | `[Bird_transform/README.md](Bird_transform/README.md)`       | `data/bird/minidev_single_full.jsonl` |


TabFact 适合先跑通流水线；Bird 见上表独立文档。

---

## 2. 项目目录约定（两套数据各归其位）

原始数据与转换工具**只放在**对应 `*_transform/` 目录；`run.py` 使用的 jsonl 复制到 `data/`（路径须含 `tabfact` / `bird`）。

```
table_rag/
├── TabFact_transform/              # TabFact：原始仓 + 转换脚本 + output/
│   ├── data/Table-Fact-Checking/   # git clone + git lfs pull（勿再放 external/）
│   ├── scripts/tabfact_to_jsonl.py
│   └── output/*.jsonl
├── Bird_transform/                 # BIRD Mini-Dev：原始数据 + 转换脚本 + output/
│   ├── data/BIRD/MINIDEV/
│   ├── scripts/bird_single_to_jsonl.py
│   └── output/*.jsonl
├── data/tabfact/                   # 供 build_db / run.py（从 TabFact_transform 复制）
│   └── test.jsonl                  # 全量 test（约 12779 条）；demo.jsonl 可选、非必需
├── data/bird/                      # 供 build_db / run.py（从 Bird_transform 复制）
│   └── minidev_single_full.jsonl
├── db/                             # build_db 生成（可删重建）
├── output/                         # run.py 实验日志（可删重建）
├── LOCAL_CHANGES.md
└── requirements-api.txt
```

### 2.1 jsonl 单条样本格式（TableRAG 要求）

```json
{
  "statement": "自然语言陈述（TabFact 为事实验证语句）",
  "label": 1,
  "table_caption": "表标题",
  "table_id": "2-1570274-4.html",
  "table_text": [
    ["col1", "col2"],
    ["v1", "v2"]
  ]
}
```

- `label`：TabFact 为 `0`（反驳）/ `1`（支持）；评测时期望模型输出 Yes/No（见 `evaluate.py`）。
- `dataset_path` 路径中须包含任务名子串，如 `**tabfact**`，否则 `run.py` / `build_db.py` 无法识别任务。

### 2.2 生成 TabFact jsonl

见 `**[TabFact_transform/README.md](TabFact_transform/README.md)**`（克隆官方仓库 → `git lfs pull` → 转换 → 复制到 `data/tabfact/`）。

---

## 3. 对上游源码的修改

### 3.1 `utils/load_data.py` — 修复 `stop_at=-1` 丢最后一行

**问题**：原实现为 `all_lines = all_lines[:stop_at]`。当 `stop_at=-1`（默认值）时，等价于 `all_lines[:-1]`，会**丢弃 jsonl 最后一行**。

**修改**（约第 26–27 行）：

```python
# 修改前
all_lines = all_lines[:stop_at]

# 修改后
if stop_at > 0:
    all_lines = all_lines[:stop_at]
```

**影响**：`run.py` 默认 `stop_at=-1` 时表示加载全部样本；修复后行为与注释一致。

---

### 3.2 `agent/retriever.py` — LangChain 新版本导入兼容

**问题**：在 LangChain 1.x + `langchain-community` 环境下，旧路径 `langchain.docstore.document` / `langchain.retrievers` 不存在，导致 `import` 失败。

**修改**（约第 22–27 行）：增加向后兼容分支：

```python
try:
    from langchain.docstore.document import Document
    from langchain.retrievers import EnsembleRetriever
except ImportError:
    from langchain_core.documents import Document
    from langchain_classic.retrievers import EnsembleRetriever
```

**说明**：若使用 LangChain 0.2.x 旧环境，仍走 `try` 分支；与 Google 原始代码在旧栈上行为一致。

---

### 3.3 TabFact / Bird 转换脚本

- TabFact：`TabFact_transform/scripts/tabfact_to_jsonl.py`
- Bird：`Bird_transform/scripts/bird_single_to_jsonl.py`

---

## 4. Conda 环境与依赖

### 4.1 环境信息


| 项目     | 值                               |
| ------ | ------------------------------- |
| 环境名    | `tablerag`                      |
| Python | 3.10                            |
| 用途     | 仅 API 调用（OpenAI 等），**不安装 vllm** |


### 4.2 创建与安装命令

```bash
conda create --name tablerag python=3.10 -y
conda activate tablerag
cd /data5/chenxi/DSAA5013-project/table_rag
pip install -r requirements-api.txt
```

### 4.3 `requirements-api.txt` 与 `requirements.txt` 差异


| 包                   | `requirements.txt` | `requirements-api.txt`                       |
| ------------------- | ------------------ | -------------------------------------------- |
| vllm                | 有                  | **无**（本地 GPU 服务不需要）                          |
| langchain-community | 无                  | **有**（`retriever.py` 依赖）                     |
| transformers        | 无                  | **有**（`model.py` 顶层 import；API 模式不装 PyTorch） |


其余条目与原始 `requirements.txt` 一致（faiss-cpu、openai、langchain-* 等）。

### 4.4 API 使用说明

```bash
export OPENAI_API_KEY="your-key"
# TableRAG 默认 embedding：text-embedding-3-large
# 默认 LLM 示例：gpt-3.5-turbo-0125（见 run.py 参数）
```

不启动 `vllm_server.sh`；`model.py` 中 vLLM 分支仅在使用 `vllm` 提供商时才会用到。

---

## 5. 推荐运行流程

前置（两套数据通用）：

```bash
conda activate tablerag
cd /data5/chenxi/DSAA5013-project/table_rag
export OPENAI_API_KEY="your-key"
```

数据准备见各目录 README：`[TabFact_transform/README.md](TabFact_transform/README.md)`、`[Bird_transform/README.md](Bird_transform/README.md)`。转换后 jsonl 需复制到 `data/tabfact/` 或 `data/bird/`（路径须含任务名）。

检索库目录规则：`db/{任务名}_{jsonl文件名}/`（如 `db/tabfact_test/`、`db/bird_minidev_single_full/`）。

---

### 5.1 TabFact（Yes/No 事实验证）

与 Bird 相同：**同一数据集** `data/tabfact/test.jsonl`（全量 test，约 12779 条），仅通过 `--stop_at` 控制跑多少条。需先在 `TabFact_transform/` 转换并 `cp output/test.jsonl ../data/tabfact/`。

```bash
# 建检索库（全量 test 一次即可；但是它的源码实现中，直接利用build_db建库会报错，但如果直接运行下边的代码，就可以在运行时建库，可能是接口参数区别导致的，我都是运行的时候直接建库，也是建了一次之后，就能后边一直使用）
python build_db.py --dataset_path data/tabfact/test.jsonl --max_encode_cell 1000

# 冒烟：前 3 条
python run.py --dataset_path data/tabfact/test.jsonl --agent_type TableRAG --stop_at 3 \
  --max_encode_cell 1000 --verbose --log_dir output/tabfact_test_tablerag

# 全量（省略 --stop_at 或 --stop_at -1）
python run.py --dataset_path data/tabfact/test.jsonl --agent_type TableRAG \
  --max_encode_cell 1000 --log_dir output/tabfact_test_tablerag_full
```

可选 baseline：将 `--agent_type` 改为 `PyReAct`。`data/tabfact/demo.jsonl`（3 条）仅作极简占位，**不推荐**再单独建库。

---

### 5.2 Bird（字符串答案表格 QA）

同一数据集 `data/bird/minidev_single_full.jsonl`（86 条单表全表），仅 `--stop_at` 不同。

```bash
# 建检索库（全量一次）
python build_db.py --dataset_path data/bird/minidev_single_full.jsonl --max_encode_cell 1000

# 冒烟：前 3 条
python run.py --dataset_path data/bird/minidev_single_full.jsonl --agent_type TableRAG --stop_at 3 \
  --max_encode_cell 1000 --verbose --log_dir output/bird_minidev_tablerag

# 全量 86 条
python run.py --dataset_path data/bird/minidev_single_full.jsonl --agent_type TableRAG \
  --max_encode_cell 1000 --log_dir output/bird_minidev_full_tablerag
```

数据生成（在 `Bird_transform/` 内执行后复制）：

```bash
cd Bird_transform
python scripts/bird_single_to_jsonl.py \
  --bird_dir data/BIRD/MINIDEV --split mini_dev_sqlite \
  --output output/minidev_single_full.jsonl --max_rows 0 --max_examples -1
cp output/minidev_single_full.jsonl ../data/bird/
```

---

## 6. 改动一览表


| 类型  | 路径                                            | 说明                               |
| --- | --------------------------------------------- | -------------------------------- |
| 新增  | `LOCAL_CHANGES.md`                            | 本文档                              |
| 新增  | `requirements-api.txt`                        | API 模式依赖                         |
| 新增  | `TabFact_transform/`                          | TabFact 原始仓 + 转换 + 文档            |
| 新增  | `TabFact_transform/data/Table-Fact-Checking/` | 官方 TabFact 克隆（自原 `external/` 迁入） |
| 新增  | `Bird_transform/`                             | MINIDEV 原始数据 + 转换 + 文档           |
| 新增  | `data/tabfact/*.jsonl`                        | 转换后供 `run.py` 使用                 |
| 新增  | `data/bird/*.jsonl`                           | 转换后供 `run.py` 使用                 |
| 删除  | `external/`                                   | 已合并进 `TabFact_transform/data/`   |
| 删除  | `scripts/tabfact_to_jsonl.py`                 | 仅保留 `TabFact_transform` 内副本      |
| 修改  | `utils/load_data.py`                          | `stop_at` 切片 bug                 |
| 修改  | `agent/retriever.py`                          | LangChain 导入兼容                   |
| 未改  | `README.md`、`run.py`、`build_db.py` 等核心逻辑      | 保持原论文代码结构                        |


---

## 7. 若需回退到更接近上游

1. 数据集：删除 `data/tabfact/`、`data/bird/`、`TabFact_transform/data/`、`Bird_transform/data/` 等，仅保留原始代码。
2. `load_data.py` / `retriever.py`：用 git diff 还原上述两处修改（若已纳入版本控制）。
3. 环境：使用原始 `requirements.txt`（含 vllm）并自建 vLLM 服务。

---

## 8. 数据集转换文档


| 数据集           | 文档                                                           |
| ------------- | ------------------------------------------------------------ |
| TabFact       | `[TabFact_transform/README.md](TabFact_transform/README.md)` |
| BIRD Mini-Dev | `[Bird_transform/README.md](Bird_transform/README.md)`       |


---

*文档生成说明：记录截至本地配置完成时的工作内容；若后续继续修改代码或数据，请同步更新本节「改动一览表」。*