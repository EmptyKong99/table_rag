# TabFact → TableRAG 可用数据集

本文档说明：如何获取官方 **TabFact** 数据、放到固定目录，并生成上级项目 `table_rag` 可直接运行的 **tabfact 任务** jsonl。

> TableRAG 默认任务即 TabFact 风格：对表格陈述做 **Yes/No** 事实验证（`statement` + `label` 0/1）。

---

## 目录结构（完成后应类似）

TabFact 相关文件**集中在本目录**。

```
table_rag/
├── TabFact_transform/                     # ← 本目录：下载 + 转换
│   ├── README.md
│   ├── requirements.txt
│   ├── data/Table-Fact-Checking/          # 官方仓库 clone 到这里
│   │   ├── tokenized_data/
│   │   │   └── test_examples.json         # 必需：划分与标注
│   │   └── data/all_csv/                  # 必需：约 1.6 万张 Wikipedia 表
│   │       └── *.csv
│   ├── scripts/tabfact_to_jsonl.py
│   └── output/
│       └── test.jsonl                     # 转换产物（运行后生成）
└── data/tabfact/
    └── test.jsonl                         # 复制到这里供 run.py 使用
```

---

## 步骤 1：下载 TabFact 官方仓库

### 1.1 克隆到固定路径

在 `TabFact_transform` 目录下执行：

```bash
cd /data5/chenxi/DSAA5013-project/table_rag/TabFact_transform

git clone https://github.com/wenhuchen/Table-Fact-Checking.git data/Table-Fact-Checking
cd data/Table-Fact-Checking
```

### 1.2 拉取 CSV 表文件（Git LFS，重要）

仓库中 Wikipedia 表格在 `data/all_csv/`，通常由 **Git LFS** 管理。若该目录为空或只有指针文件，需执行：

```bash
# 在 data/Table-Fact-Checking 目录内
git lfs install
git lfs pull
```

若无 `git-lfs`，可先安装（Ubuntu 示例）：

```bash
sudo apt-get install git-lfs
```

### 1.3 校验

```bash
cd /data5/chenxi/DSAA5013-project/table_rag/TabFact_transform

test -f data/Table-Fact-Checking/tokenized_data/test_examples.json && echo "annotations OK"
ls data/Table-Fact-Checking/data/all_csv | wc -l   # 应约为 16573
```

| 路径 | 是否必需 | 用途 |
|------|----------|------|
| `tokenized_data/test_examples.json` | **必需** | test 集陈述与标签 |
| `data/all_csv/*.csv` | **必需** | 表格内容 → `table_text` |
| `tokenized_data/train_examples.json` | 可选 | 仅当转换 train 时需要 |
| `tokenized_data/val_examples.json` | 可选 | 仅当转换 val 时需要 |
| `preprocessed_data_program/` | 不需要 | LPA 模型用，TableRAG 不用 |

官方说明：<https://tabfact.github.io/> · 仓库：<https://github.com/wenhuchen/Table-Fact-Checking>

---

## 步骤 2：安装转换依赖

```bash
cd /data5/chenxi/DSAA5013-project/table_rag/TabFact_transform
pip install -r requirements.txt
```

仅需 `tqdm`（脚本使用 Python 标准库读写 CSV/json）。

TableRAG 运行还需上级目录 conda 环境 `tablerag` 与 `OPENAI_API_KEY`，见 `../LOCAL_CHANGES.md`。

---

## 步骤 3：生成可用 jsonl

在 `TabFact_transform` 目录执行。

### 3.1 全量 test 集（推荐，正式评测）

```bash
python scripts/tabfact_to_jsonl.py \
  --tabfact_dir data/Table-Fact-Checking \
  --split test \
  --output output/test.jsonl \
  --max_examples -1
```

成功时约写出 **12,779** 条陈述（与官方 test 集规模一致；若 CSV 缺失会有 skip 提示）。

### 3.2 截断导出（可选，一般不必）

仅需快速验证转换脚本时，可加 `--max_examples 100` 写出子集；**正式跑 TableRAG 请用 3.1 全量 `test.jsonl`**，与 Bird 一样在 `run.py` 里用 `--stop_at` 控制条数。

### 3.3 脚本说明

1. 读取 `tokenized_data/{split}_examples.json`（每张表多条 statement + label + caption）
2. 按 `table_id` 在 `data/all_csv/` 查找对应 `.csv`，转为 `table_text`（首行为表头）
3. 写出 TableRAG **tabfact** 格式 jsonl

| 参数 | 说明 |
|------|------|
| `--tabfact_dir` | 固定为 `data/Table-Fact-Checking` |
| `--split` | 推荐 `test`；亦可选 `val` / `train` |
| `--max_examples` | `-1` 表示该 split 全量；正整数用于截断 |
| `--output` | 输出路径（建议文件名含 `test` 便于区分） |

### 3.4 单条样本字段

```json
{
  "statement": "the only tournament that tony lema win in be the open championship",
  "label": 1,
  "table_caption": "tony lema",
  "table_id": "2-1570274-4.html",
  "table_text": [["tournament", "wins", ...], ["masters tournament", "0", ...]]
}
```

- `label`：`1` = 支持（Entailed），`0` = 反驳（Refuted）；评测时期望模型回答 **Yes/No**。
- `statement`：待验证的自然语言陈述（不是 `question` 字段）。

---

## 步骤 4：接入 TableRAG

### 4.1 复制到 `data/tabfact/`

路径中必须包含子串 **`tabfact`**，否则 `run.py` / `build_db.py` 无法识别任务。

```bash
mkdir -p /data5/chenxi/DSAA5013-project/table_rag/data/tabfact
cp /data5/chenxi/DSAA5013-project/table_rag/TabFact_transform/output/test.jsonl \
   /data5/chenxi/DSAA5013-project/table_rag/data/tabfact/test.jsonl
```

### 4.2 建检索库

```bash
cd /data5/chenxi/DSAA5013-project/table_rag
conda activate tablerag
export OPENAI_API_KEY="你的密钥"

python build_db.py \
  --dataset_path data/tabfact/test.jsonl \
  --max_encode_cell 1000
```

索引目录：`db/tabfact_test/`。全量 test 建库耗时与 embedding 费用较高，只需建库一次。

### 4.3 运行评测

与 Bird 相同：统一使用 `data/tabfact/test.jsonl`，仅 `--stop_at` 不同。

```bash
# 建库（全量 test，一次即可）
python build_db.py --dataset_path data/tabfact/test.jsonl --max_encode_cell 1000

# 冒烟：前 3 条
python run.py \
  --dataset_path data/tabfact/test.jsonl \
  --agent_type TableRAG \
  --max_encode_cell 1000 \
  --stop_at 3 \
  --verbose \
  --log_dir output/tabfact_test_tablerag

# 全量（省略 --stop_at）
python run.py \
  --dataset_path data/tabfact/test.jsonl \
  --agent_type TableRAG \
  --max_encode_cell 1000 \
  --log_dir output/tabfact_test_tablerag_full
```

可选 baseline：`--agent_type PyReAct`。

---

## 一键命令速查

```bash
# 0. 克隆 + LFS（仅需做一次）
cd /data5/chenxi/DSAA5013-project/table_rag/TabFact_transform
git clone https://github.com/wenhuchen/Table-Fact-Checking.git data/Table-Fact-Checking
cd data/Table-Fact-Checking && git lfs pull && cd ../..

# 1. 转换
pip install -r requirements.txt
python scripts/tabfact_to_jsonl.py \
  --tabfact_dir data/Table-Fact-Checking \
  --split test \
  --output output/test.jsonl \
  --max_examples -1

# 2. 接入 TableRAG
cp output/test.jsonl ../data/tabfact/test.jsonl
cd ..
conda activate tablerag
export OPENAI_API_KEY="你的密钥"
python build_db.py --dataset_path data/tabfact/test.jsonl --max_encode_cell 1000
python run.py --dataset_path data/tabfact/test.jsonl --agent_type TableRAG \
  --max_encode_cell 1000 --stop_at 3 --verbose --log_dir output/tabfact_test_tablerag
```

---

## 常见问题

**`all_csv` 为空或转换大量 Skip？**  
未执行 `git lfs pull`，CSV 未真正下载。回到步骤 1.2。

**train / val 怎么用？**  
将 `--split` 改为 `train` 或 `val`，输出文件名相应改名即可；TableRAG 论文常用 **test** 做评测。

---

## 参考

- [TabFact 官网](https://tabfact.github.io/)
- [Table-Fact-Checking 仓库](https://github.com/wenhuchen/Table-Fact-Checking)
- 上级项目本地说明：`../LOCAL_CHANGES.md`
