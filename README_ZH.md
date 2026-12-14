# Xbench FP Filter

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Python](https://img.shields.io/badge/Python-3.x-blue.svg)](https://www.python.org/)
[![Xbench](https://img.shields.io/badge/Xbench-QA%20workflow-blueviolet.svg)](https://www.xbench.net/)

[English](README.md) | 中文

如果还不知道 Xbench 报告里哪些问题是误报，用这个工具让模型逐条初筛，再由审校人员确认。已经有标好误报的对照表，可以直接用[误报清理工具](https://github.com/freanocank/xbench-fp-remover)。

## 第一次筛查

1. 在 Windows 上双击 `run.bat`，保留启动窗口。首次运行可能需要联网安装环境。
2. 在「参数设置」填入 API Key、Base URL 和模型，点「应用并测试连接」。设置在本次会话内生效。请先确认项目允许将报告文本发给所选服务。
3. 在「误报筛查」上传 `.xls` 或 `.xlsx` 报告，点「开始筛查」。同名的两种格式请先改名，以免导出时重名。
4. 抽查误报和保留项，再下载过滤后的报告、分析总表或全部结果 ZIP。导出统一使用 `.xlsx`，原文件不变。

需要图文说明时，下载 [PM 使用指南](docs/PM使用指南_Xbench误报筛查.html)，用浏览器打开 HTML 文件。

手动启动时，若根目录没有 `config.py`，先复制一份 `config_template.py` 并改名为 `config.py`。然后在项目环境中运行以下命令。

```sh
python -m pip install -r requirements.txt
python -m streamlit run ui/app.py
```

常见问题见[使用说明](使用说明.txt)。

<details>
<summary>格式兼容和 2026 年 10 月更新记录</summary>

- 修正带内嵌主题 ZIP 的 `.xls` 格式识别：先按文件头识别 OLE 工作簿，再检查 ZIP 内是否存在 Excel 工作簿，避免误报 `File contains no valid workbook part`。
- 兼容 Xbench 导出的 Excel 97–2003 `.xls` 和 `.xlsx` 报告；旧版报告自动转换后筛查，结果统一导出为 `.xlsx`，保留报告文本、红字及常用表格格式。
- 同名 `.xls` / `.xlsx` 报告会提示重命名，避免生成重名的结果文件。启动时会自动检查并安装旧版 Excel 读取依赖。
- Windows 启动脚本统一为 UTF-8（无 BOM）与 CRLF，在输出中文前执行 `chcp 65001`，同时设置 Python 的 UTF-8 输出。
- 界面与 Langlobal 翻译工作台统一配色、字体和品牌图标；新增处理步骤、结果筛选、搜索及单文件下载。
- 处理中锁定上传、重复启动和清空；清空会同时重置文件与结果。文件失败单独提示，后续文件继续处理。
- 「参数设置」改为明确应用后生效，测试连接限时 15 秒且不自动重试；设置在当前会话有效，重启后恢复默认值。

终端中的黄色 pip `Scripts ... not on PATH` 是路径提示，与中文乱码无关。本工具通过 `python -m pip`、`python -m streamlit` 调用，无需额外把该目录加入 PATH。

---

</details>

## 目录结构

```
fp-filter/
├── ui/                  前端模块
│   ├── app.py           Streamlit 页面路由、组件渲染、进度轮询
│   └── backend.py       UI 与后端适配层：RunConfig、ProcessingTask、导出函数、模型管理
├── run.bat / setup.bat  Windows 一键启动 / 环境初始化（下载嵌入版 Python）
├── config.py / config_template.py  运行时配置及脱敏模板
├── requirements.txt     Python 依赖
│
├── core/                核心 LLM 模块
│   ├── xbench.py        Xbench Excel 解析 + 行过滤
│   └── llm_review.py    LLM 复核：prompt、async 调用、重试、结果解析
│
├── rag/                 向量检索层 ⚠️ 待完善（实验阶段，功能不完整）
│   ├── store.py         案例库（SQLite + FAISS + bge-m3 embedding）
│   ├── search.py        向量检索 + 决策路由
│   └── engine.py        RAGEngine：完整 RAG 流水线统一入口
│
├── scripts/             批量测试与评估
│   ├── run_test.py      RAG 批量测试入口
│   └── data_calculator.py  评估指标计算（精确率、召回率、F1、F2）
│
└── data/
    ├── database/        SQLite 案例库 + FAISS 索引
    ├── raw_data/        解析后的 JSON 缓存
    ├── custom_models.json   用户自定义模型列表（UI 写入）
    ├── report/          历史测试报告
    └── 已导入/           待导入的案例数据
```

**当前 UI 流程：** 解析 → LLM 独立判断，不走向量检索。
**RAG 后端** 代码框架已搭建但仍在完善中，尚未接入 UI 主流程。

---

## 配置

`config.py` 为运行时默认值，Streamlit UI 启动后通过「参数设置」页覆盖（`ui_backend.apply_config`）。

| 参数 | 说明 |
|---|---|
| `LLM_API_KEY` | API 密钥 |
| `LLM_API_BASE` | API Base URL（兼容 OpenAI 格式） |
| `LLM_MODEL` | 模型 ID |
| `LLM_TEMPERATURE` | 采样温度，建议 0.3 |
| `LLM_MAX_TOKENS` | 单次最大输出 token |
| `THRESHOLD_HIGH/LOW` | 向量检索决策阈值（仅 RAG 模式） |
| `SIM_WARN_THRESHOLD` | 向 LLM 提示低相似度参考的阈值 |

---

## RAG 后端接入

```python
from rag.engine import RAGEngine

engine = RAGEngine(
    db_path="data/database/cases.db",
    faiss_path="data/database/cases.faiss",
    llm_api_key="sk-xxx",
    llm_api_base="https://api.xxx/v1",
    llm_model="gemini-3.1-flash-lite",
)

result = engine.judge(
    error_type="术语违规",
    error_description="开封府 | Kaifeng Prefecture | Kaifeng",
    source_text="来人，把此人押回开封府。",
    target_text="Guards, haul him off to Kaifeng.",
)
```

当前 `ui_backend.process_file` 传入 `search_results=[]`，改为实际检索结果即可接回。

---

## 决策路由（RAG 模式）

| 路径 | 触发条件 | 处理 |
|---|---|---|
| `direct_pass` | sim ≥ 0.99 且命中误报案例 | 直接判误报，跳过 LLM |
| `llm_review` | sim ≥ 0.60 | LLM 结合检索案例二次判断 |
| `llm_independent` | sim < 0.60 或无匹配 | LLM 仅依据规则独立判断 |

---

## License

MIT
