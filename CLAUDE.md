# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 项目约定

- 本项目所有代码注释、文档、提交信息、变量命名统一使用**中文**。

## 项目概述

基于 LangChain 的 RAG 烹饪问答助手（"智厨 ChefBrain"）。对中文菜谱 Markdown 语料进行混合检索（FAISS 向量检索 + BM25 关键词检索，经 RRF 融合），再通过 OpenAI 兼容接口的 LLM 生成回答。

## 常用命令

```bash
uv sync                 # 安装依赖（读取 pyproject.toml，创建 .venv）
uv run python main.py   # 运行交互式聊天机器人（REPL 循环）
```

- Python 3.12+（`.python-version`）；使用 `uv` 管理。项目中暂无测试与 lint 配置。
- 需要在项目根目录 `.env` 中配置 `XINGUAI_API_KEY` 与 `XINGUAI_BASE_URL`（OpenAI 兼容接口，例如 Qwen/DeepSeek）。缺少密钥时程序会拒绝启动。
- `vector_index/` 是自动生成的缓存——修改嵌入模型或数据后删除它即可强制重建索引。

## 架构

`main.py`（`RecipeRAGSystem`）编排 `rag_modules/` 中的四模块流水线，四个模块均通过 `rag_modules/__init__.py` 统一导出：

1. **`data_preparation.py` — `DataPreparationModule`**：加载 Markdown 文件、派生元数据、文本分块。
2. **`index_construction.py` — `IndexConstructionModule`**：FAISS 向量索引的构建/保存/加载（`BAAI/bge-small-zh-v1.5`，CPU）。
3. **`retrieval_optimization.py` — `RetrievalOptimizationModule`**：混合检索与元数据过滤。
4. **`generation_integration.py` — `GenerationIntegrationModule`**：LLM 初始化、查询路由/重写、回答生成。

`config.py` 存放 `RAGConfig` 数据类与 `DEFAULT_CONFIG` 单例（路径、模型名、`top_k`、temperature、max_tokens）。

### 父子文档模型（核心概念）

文档采用两级结构：

- **父文档** = 一份完整菜谱文件，元数据含 `parent_id`（文件相对路径的 MD5）、`doc_type="parent"`。
- **子块** = 按 Markdown 标题（`#`/`##`/`###`）用 `MarkdownHeaderTextSplitter` 切分的章节，每个子块带有 `chunk_id`、`parent_id`、`doc_type="child"`，并继承父文档元数据。

检索/搜索针对**子块**进行；随后 `DataPreparationModule.get_parent_documents()` 将命中的子块映射回完整父菜谱（去重，并按命中次数排序）。`main.py` 在每次回答前都会调用它，确保 LLM 看到的是完整菜谱而非片段。

### 元数据派生（全部在 `data_preparation.py`）

- `category`：目录名 → 中文标签，经 `CATEGORY_MAPPING` 映射（如 `meat_dish`→`荤菜`）。不在映射表中的目录（如 `semi-finished`、`template`）默认归为 `其他`。
- `dish_name`：Markdown 文件名（不含扩展名）。
- `difficulty`：由正文中的 `★` 字符解析（`★`→`非常简单` … `★★★★★`→`非常困难`）。

`CATEGORY_LABELS` / `DIFFICULTY_LABELS` 是过滤关键词的唯一来源——`main.py._extract_filters_from_query()` 会扫描用户问题以命中这些标签，进而驱动元数据过滤检索。

### 查询流程（`RecipeRAGSystem.ask_question`）

1. `query_router()` —— LLM 将问题分为 `list` / `detail` / `general` 三类。
2. `query_rewrite()` —— 仅对 `detail`/`general` 重写；`list` 查询原样保留。
3. `_extract_filters_from_query()` —— 从原始问题中提取分类/难度；若有过滤条件则调用 `metadata_filtered_search()`，否则调用 `hybrid_search()`。
4. `get_parent_documents()` —— 将子块还原为完整菜谱。
5. 按路由分支生成回答：`list`→`generate_list_answer`，`detail`→`generate_step_by_step_answer`，其余→`generate_basic_answer`（每个都有对应的流式 `_stream` 版本）。

### 检索细节

- `RetrievalOptimizationModule.hybrid_search()` 同时运行向量检索与 BM25 检索，并用 **RRF**（`_rrf_rerank`，`k=60`）融合，以 `hash(page_content)` 作为文档唯一标识。
- `metadata_filtered_search()` 先经混合检索取 `top_k*3` 候选，再在 Python 中后置过滤（不使用 FAISS 的元数据过滤）。