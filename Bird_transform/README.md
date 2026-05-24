# BIRD Mini-Dev → TableRAG 可用数据集

本文档说明：如何下载 **BIRD Mini-Dev（MINIDEV）**、放到固定目录，并生成上级项目 `table_rag` 可直接运行的 **bird 任务** jsonl。

> TableRAG 论文中的官方 BirdQA（308 条）下载不可用；本流程从 MINIDEV 中筛出**单表 SQL** 样本（约 **86 条**），任务类型与代码一致：`question` + 字符串 `label`。

---

## 目录结构（完成后应类似）

BIRD 相关文件**集中在本目录**；不要在项目根另建 `external/` 或其它路径存放 MINIDEV。

```
table_rag/
├── Bird_transform/                        # ← 本目录：下载 + 转换
│   ├── README.md
│   ├── requirements.txt
│   ├── data/BIRD/MINIDEV/                 # 原始 MINIDEV（zip 解压到此）
│   │   ├── mini_dev_sqlite.json
│   │   └── dev_databases/{db_id}/*.sqlite
│   ├── scripts/bird_single_to_jsonl.py
│   └── output/minidev_single_full.jsonl   # 转换产物
└── data/bird/minidev_single_full.jsonl    # 复制到上级 data/bird/ 后跑 TableRAG
```

---

## 步骤 1：下载 MINIDEV

### 1.1 下载地址（任选其一）

| 来源 | 链接 |
|------|------|
| 官方 OSS（推荐） | https://bird-bench.oss-cn-beijing.aliyuncs.com/minidev.zip |
| Google Drive | https://drive.google.com/file/d/13VLWIwpw5E3d5DUkMvzw7hvHE67a4XkG/view |
| GitHub 说明 | https://github.com/bird-bench/mini_dev |

解压后应得到 `mini_dev_sqlite.json` 与 `dev_databases/` 目录（可能在子文件夹 `mini_dev/` 或 `mini_dev_data/` 内，以实际 zip 结构为准）。

### 1.2 放置路径

将**必需文件**放到：

```text
/data5/chenxi/DSAA5013-project/table_rag/Bird_transform/data/BIRD/MINIDEV/
```

即：

```text
Bird_transform/data/BIRD/MINIDEV/mini_dev_sqlite.json
Bird_transform/data/BIRD/MINIDEV/dev_databases/{db_id}/{db_id}.sqlite
```

### 1.3 校验

```bash
cd /data5/chenxi/DSAA5013-project/table_rag/Bird_transform

test -f data/BIRD/MINIDEV/mini_dev_sqlite.json && echo "json OK"
ls data/BIRD/MINIDEV/dev_databases | wc -l   # 应为 11
```

**不需要**（转换脚本不依赖）：`dev_tables.json`、`mini_dev_*_gold.sql`、MySQL/PostgreSQL 版 json。

---

## 步骤 2：安装转换依赖

```bash
cd /data5/chenxi/DSAA5013-project/table_rag/Bird_transform
pip install -r requirements.txt
```

依赖：`pandas`、`sqlglot`、`tqdm`。

TableRAG 运行还需上级目录的 conda 环境 `tablerag` 与 `OPENAI_API_KEY`，见 `../LOCAL_CHANGES.md`。

---

## 步骤 3：生成可用 jsonl

在 `Bird_transform` 目录执行：

```bash
python scripts/bird_single_to_jsonl.py \
  --bird_dir data/BIRD/MINIDEV \
  --split mini_dev_sqlite \
  --output output/minidev_single_full.jsonl \
  --max_examples -1 \
  --max_rows 0
```

### 脚本做什么

1. 读取 `mini_dev_sqlite.json`（500 条）
2. 用 **sqlglot** 解析每条 gold `SQL`，**只保留恰好引用 1 张表**的样本
3. 从对应 SQLite 导出该表全文为 `table_text`（`--max_rows 0` = 不截断）
4. 在同一库上执行 gold SQL，得到字符串 `label`
5. 写出 TableRAG **bird** 格式 jsonl

成功时终端类似：

```text
Wrote 86 examples -> output/minidev_single_full.jsonl
Skipped 414 items: {'not_single_table': 414}
```

| 参数 | 说明 |
|------|------|
| `--bird_dir` | 固定为 `data/BIRD/MINIDEV` |
| `--split` | 固定为 `mini_dev_sqlite` |
| `--max_rows 0` | 全表导出；与 gold SQL 的 `label` 一致 |
| `--max_examples -1` | 不限制条数（实际写出约 86 条单表样本） |

产物约 **1.5GB**（含超大表行），属正常现象。

### 单条样本字段

```json
{
  "question": "自然语言问题",
  "label": "42",
  "table_caption": "debit_card_specializing",
  "table_id": "debit_card_specializing-customers",
  "table_text": [["col1", "col2"], ["v1", "v2"]],
  "db_id": "debit_card_specializing",
  "SQL": "SELECT ...",
  "difficulty": "simple",
  "question_id": 0
}
```

`db_id`、`SQL` 等仅供调试；`run.py` 主要使用 `question`、`label`、`table_text`。

---

## 步骤 4：接入 TableRAG

### 4.1 复制到 `data/bird/`

路径中必须包含子串 **`bird`**，否则 `run.py` 无法识别任务。

```bash
mkdir -p /data5/chenxi/DSAA5013-project/table_rag/data/bird
cp output/minidev_single_full.jsonl \
   /data5/chenxi/DSAA5013-project/table_rag/data/bird/minidev_single_full.jsonl
```

### 4.2 建检索库

```bash
cd /data5/chenxi/DSAA5013-project/table_rag
conda activate tablerag
export OPENAI_API_KEY="你的密钥"

python build_db.py \
  --dataset_path data/bird/minidev_single_full.jsonl \
  --max_encode_cell 1000
```

索引目录：`db/bird_minidev_single_full/`。全量 86 条 + 大表时耗时与 API 费用较高，可先加 `--stop_at` 在 `run.py` 侧做冒烟。

### 4.3 运行评测

```bash
python run.py \
  --dataset_path data/bird/minidev_single_full.jsonl \
  --agent_type TableRAG \
  --model_name gpt-3.5-turbo-0125 \
  --embed_model_name text-embedding-3-large \
  --max_encode_cell 1000 \
  --top_k 5 \
  --stop_at 3 \
  --verbose \
  --log_dir output/bird_minidev_tablerag
```

可选 baseline：`--agent_type PyReAct`。评测为**字符串答案匹配**，不是 TabFact 的 Yes/No。

---

## 一键命令速查

```bash
# 0. 手动：下载 minidev.zip → 解压到 Bird_transform/data/BIRD/MINIDEV/

# 1. 转换
cd /data5/chenxi/DSAA5013-project/table_rag/Bird_transform
pip install -r requirements.txt
python scripts/bird_single_to_jsonl.py \
  --bird_dir data/BIRD/MINIDEV \
  --split mini_dev_sqlite \
  --output output/minidev_single_full.jsonl \
  --max_examples -1 \
  --max_rows 0

# 2. 接入 TableRAG
cp output/minidev_single_full.jsonl ../data/bird/minidev_single_full.jsonl
cd ..
conda activate tablerag
export OPENAI_API_KEY="你的密钥"
python build_db.py --dataset_path data/bird/minidev_single_full.jsonl --max_encode_cell 1000
python run.py --dataset_path data/bird/minidev_single_full.jsonl --agent_type TableRAG \
  --max_encode_cell 1000 --stop_at 3 --verbose --log_dir output/bird_minidev_tablerag
```

---

## 常见问题

**为什么只有 86 条？**  
MINIDEV 共 500 条，绝大多数 SQL 涉及多表 JOIN；脚本只保留单表题，与 BirdQA「单表子集」思路一致。

**`not_single_table` 很多正常吗？**  
正常，约 414 条因此被跳过。

**能否与官方 BirdQA 逐条对比？**  
不能；官方包不可用，本流程是可复现替代方案。

**冒烟想快一点？**  
可将 `--max_rows` 改为 `500` 并输出到 `output/minidev_single.jsonl`（约 13MB），但大表样本的 `label` 可能与全表 gold 不一致，**正式评测请保持 `--max_rows 0`**。

---

## 参考

- [BIRD Mini-Dev](https://github.com/bird-bench/mini_dev)
- [BIRD 论文](https://arxiv.org/abs/2305.03111)
- 上级项目本地说明：`../LOCAL_CHANGES.md`
