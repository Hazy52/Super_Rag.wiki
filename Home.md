Welcome to the Super_Rag wiki!

# Super_Rag 项目 Wiki

> 基于 Docling、E5 和 DeepSeek 的多格式文档检索问答工具。
>
> 文档更新日期：2026-11-05  
> 项目仓库：https://github.com/Hazy52/Super_Rag

## 1. 项目简介

Super_Rag 是一个基于检索增强生成（Retrieval-Augmented Generation，RAG）的文档问答项目。

程序读取本地知识库，将文档解析并切分成文本块，通过 E5 嵌入模型建立向量索引。收到问题后，先检索相关片段，再将问题和证据交给 DeepSeek，最终生成带有来源引用的中英文 Markdown 报告。

项目目前采用命令行运行方式，也支持通过文件选择窗口导入 Markdown 问题清单。

### 主要功能

- 读取 TXT、CSV、PDF、Word、PowerPoint、Excel、Markdown、HTML 和常见图片。
- 对 PDF、图片执行 OCR 和文档结构识别。
- 根据文档类型选择合适的读取与切分方式。
- 保留文件名、行号、记录 ID、页码、幻灯片编号和工作表名称等来源信息。
- 使用本地 E5 模型进行向量化和语义检索。
- 批量处理问题，生成中英文回答。
- 检查回答格式及引用编号。
- 支持只检查问题、只检查解析结果和只检索三种验证模式。

当前系统提示词仍以 Harbourline 项目为背景。用于其他业务场景时，应调整 `main.py` 中的 `SYSTEM_PROMPT`。

---

## 2. 系统架构

```mermaid
flowchart TD
    A["知识库文件"] --> B["ingestion.prepare_chunks"]
    B --> C["TXT / CSV：原有读取与切分"]
    B --> D["其他支持格式：Docling 解析与切分"]
    C --> E["统一文本块与来源信息"]
    D --> E
    E --> F["检查 ID 和 token 长度"]
    F --> G["E5 向量化"]
    G --> H["内存向量索引"]
    I["Markdown 问题清单"] --> J["逐题语义检索"]
    H --> J
    J --> K["问题与检索证据"]
    K --> L["DeepSeek 生成双语回答"]
    L --> M["格式及引用检查"]
    M --> N["中英文 Markdown 报告"]
```

每个问题批次只建立一次知识库索引，批次内的所有问题共用该索引。

当前索引保存在运行内存中。程序结束后，索引不会持久保存；下一次运行会重新读取资料并建立索引。

---

## 3. 项目目录

```text
Super_Rag/
├── main.py              # 运行入口、问题处理、检索、回答生成及报告导出
├── ingestion.py         # 统一文档读取、解析、切分和来源管理
├── rag_backend.py       # E5 模型加载、向量化和内存索引
├── requirements.txt     # 依赖版本
├── README_zh.md         # 中文使用说明
├── README_en.md         # 英文使用说明
├── .env                 # 当前提交的是空密钥配置
├── .gitignore           # 本地文件忽略规则
├── Knowledge Base/      # 原始知识库资料
├── models/              # 运行时下载的模型缓存，不上传
├── work/                # 本地检查结果和临时文件，不上传
└── .venv/               # 本地 Python 虚拟环境，不上传
```

生成的 `rag_report_*.md` 报告默认保存在项目根目录，也已加入 Git 忽略规则。

### 核心模块职责

| 模块 | 主要职责 |
|---|---|
| `main.py` | 解析参数和问题、组织执行流程、检索证据、调用 DeepSeek、导出报告 |
| `ingestion.py` | 扫描文件、选择处理方式、读取与切分、统一来源信息、检查文本块 |
| `rag_backend.py` | 加载 tokenizer 和 E5，将文本块向量化并建立索引 |

阅读代码时，建议按以下顺序理解执行过程：

```text
main.main()
  → rag_backend.build_index()
  → ingestion.prepare_chunks()
  → 按文件类型读取与切分
  → E5 向量化并建立索引
  → main.run_batch()
```

---

## 4. 支持的文档格式

| 格式 | 当前处理方式 | 来源定位 |
|---|---|---|
| TXT | 原有文本读取与递归切分 | 原文件行号 |
| CSV | 原有逐条记录读取与切分 | 记录编号或业务 ID |
| PDF | Docling，支持 OCR 和表格结构识别 | 可用页码、标题和文档元素 |
| DOCX | Docling | 标题和文档元素 |
| PPTX | Docling | 可用幻灯片编号和文档元素 |
| XLSX | Docling | 工作表名称和文档元素 |
| Markdown | Docling | 标题和文档元素 |
| HTML / HTM | Docling | 标题和文档元素 |
| PNG、JPG、JPEG、TIF、TIFF、BMP、WebP | Docling 与 OCR | 可用页码和文档元素 |

旧格式 `.ppt`、`.doc`、`.xls` 需要先另存为 `.pptx`、`.docx`、`.xlsx`。

项目已移除原有的 PDF 读取器和 `--pdf-parser` 参数。所有 PDF 均使用 Docling。

---

## 5. 统一读取与切分

所有资料都通过以下函数进入处理流程：

```python
prepare_chunks(knowledge_base, tokenizer, options)
```

该函数负责扫描文件、分配处理方式、汇总文本块，以及执行最终校验。

### 5.1 TXT

TXT 使用原有读取逻辑：

- 按 UTF-8 / UTF-8 BOM 编码读取。
- 保留全文中的字符位置。
- 切分后计算每个文本块对应的原始行号。
- 不混合不同文件的内容。

### 5.2 CSV

CSV 保留原有业务处理规则：

- 识别表头前以 `#` 开头的单列说明行。
- 将说明作为上下文保留。
- 每条记录转换为“字段名：值”。
- 检查记录列数是否与表头一致。
- 优先保留 `risk_id`、`response_id` 或 `id`。
- 检查重复资料 ID。
- 不将不同记录拼接成同一个原始文档。

例如：

```csv
risk_id,description,score
R06,设备交付延迟,12
```

会整理为：

```text
risk_id: R06
description: 设备交付延迟
score: 12
```

记录编号继续保存在来源元数据中。

### 5.3 Docling

PDF、Office、图片、Markdown 和 HTML 使用 Docling：

1. `DocumentConverter` 将文件转换为结构化文档。
2. OCR 提取扫描件或图片中的文字。
3. 文档结构保留标题、正文、列表和表格等元素。
4. `HybridChunker` 根据结构和 token 预算生成文本块。
5. 为文本块附加来源位置与文档元素引用。

表格使用 Markdown 形式表示；长表格跨块切分时重复表头，以保留字段含义。

### 5.4 切分参数

| 项目 | 当前设置 |
|---|---|
| TXT / CSV 初始块大小 | 最多 800 字符 |
| TXT / CSV 目标重叠 | 最多 120 字符 |
| 超长 TXT / CSV 二次切分 | 480-token 预算，目标重叠 60 tokens |
| Docling 切分预算 | 480 tokens |
| Docling 相邻小块自动合并 | 关闭，`merge_peers=False` |
| 表格跨块重复表头 | 开启 |
| 最终嵌入输入上限 | 512 tokens，包含前缀和特殊 token |

字符数和 token 数并不相同，因此程序会检查最终输入长度。仍然超长的文本块会明确报错，不会静默截断。

### 5.5 统一输出

两种处理路径最终都返回：

```python
{
    "text": "用于检索的正文",
    "metadata": {
        "source": "资料文件名",
        "file_type": "文件类型",
        "document_id": "资料标识",
        "chunk_id": "文本块标识",
        "token_count": 100
    }
}
```

实际元数据还会根据格式包含行号、记录 ID、页码、幻灯片、工作表或标题等信息。

---

## 6. 向量检索与回答生成

### 6.1 E5 向量化

当前使用：

```text
intfloat/multilingual-e5-small
```

E5 在本地 CPU 上运行。程序为资料和问题使用不同前缀：

```text
资料：passage: 文本内容
问题：query: 问题内容
```

向量会进行归一化，资料编码的批大小为 16。

### 6.2 内存索引

索引使用 LangChain 的：

```text
InMemoryVectorStore
```

其中保存文本、向量和来源信息。`models/` 保存的是模型缓存，不是持久化知识库索引。

### 6.3 检索

每道问题默认返回 3 个相关文本块，可通过 `--top-k` 调整。

当前使用语义向量检索，尚未加入关键词与向量混合检索，也没有独立的 reranker 重排模型。

### 6.4 DeepSeek 生成

当前代码配置如下：

| 配置 | 当前值 |
|---|---|
| 模型名 | `deepseek-flash` |
| API 地址 | `https://api.deepseek.com` |
| 输出 token 上限 | 4000 |
| 请求超时 | 60 秒 |
| 客户端自动重试 | 0 |
| 应用层格式重试 | 最多额外请求一次 |

上述内容是代码配置，不代表服务端模型名称和可用性永远不变。

程序只向 DeepSeek 发送当前问题和本次检索出的片段，不会直接发送整个知识库。

系统提示词要求模型：

- 基于提供的证据回答。
- 使用指定的证据编号。
- 保留不确定性并说明证据冲突。
- 证据不足时使用 `NOT FOUND`。
- 同时返回中文和英文结果。

这些是回答约束，不能代替人工事实核验。

---

## 7. 安装与配置

### 7.1 环境

项目已在 Windows、Python 3.10.11 和 CPU 环境中运行验证。

以下命令在项目目录的 PowerShell 中执行：

```powershell
python -m venv .venv

.\.venv\Scripts\python.exe -m pip install torch==2.6.0 --index-url https://download.pytorch.org/whl/cpu

.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

已有可正常工作的虚拟环境时，无需重新创建。

主要固定依赖包括 Docling 2.146.0、docling-core 2.106.0 和 torch 2.6.0；完整版本以 `requirements.txt` 为准。

### 7.2 API 密钥

生成回答需要设置 `DEEPSEEK_API_KEY`。

可以在当前 PowerShell 会话中设置环境变量：

```powershell
$env:DEEPSEEK_API_KEY = "<在本机替换为自己的密钥>"
```

也可以由项目根目录的 `.env` 提供。

**当前仓库中的 `.env` 已被 Git 跟踪，提交的是空值。若在本地填写真实密钥，不要将该改动提交或推送。** 使用环境变量可以让仓库中的 `.env` 继续保持为空。

只检查问题、检查解析结果和只检索均不需要 DeepSeek 密钥。

### 7.3 模型下载

首次运行可能需要联网下载：

- E5 嵌入模型及 tokenizer。
- Docling 版面与表格识别模型。
- RapidOCR 模型。

E5 缓存位于项目 `models/` 下。Docling 和 Hugging Face 缓存默认也放在项目模型目录中，但会尊重已有环境变量配置。RapidOCR 还可能在其安装目录保存权重。

模型下载完成后，解析与向量检索可以在本机运行；生成回答仍需要访问 DeepSeek。

---

## 8. 资料与问题准备

### 8.1 知识库

将原始资料放入：

```text
Knowledge Base/
```

程序会扫描支持格式的文件及子文件夹。

不要将问题清单、生成报告或模型回答放入知识库，以免它们被当成原始证据。

新增、修改或删除资料后，重新运行程序即可重建索引。运行期间不要修改资料。

### 8.2 问题清单

在知识库之外创建 `Questions.md`：

```markdown
# RAG Questions

## Q001
项目目前有哪些主要风险？

## Q002
合同交付计划中有哪些事项已经延期？

## Q003
哪些资料对项目预算的描述存在冲突？
```

格式要求：

- 每道问题使用 `## Q001` 形式的二级标题。
- 编号唯一，数值大于零。
- 标题下的问题正文不能为空，可以跨行。
- 可以有一个一级标题。
- 不要加入其他层级标题或额外说明。

程序也可以接收符合该格式的 Opal 输出文件；Opal 不是运行项目的必要依赖。

---

## 9. 运行方式

### 检查问题格式

```powershell
.\.venv\Scripts\python.exe main.py Questions.md --check
```

只检查问题文件，不加载知识库、不调用模型。

### 检查解析与切分结果

```powershell
.\.venv\Scripts\python.exe main.py --inspect-ingestion work/chunks.json
```

导出文本块及来源信息，便于核对表格、OCR 和切分结果。

此模式需要 tokenizer，复杂格式还需要对应解析模型，但不会建立向量索引或调用 DeepSeek。

输出文件必须位于知识库之外，且不能已存在。

### 只检索

```powershell
.\.venv\Scripts\python.exe main.py Questions.md --retrieve-only --top-k 5
```

建立索引并检索证据，导出来源信息，不生成回答或问题译文。

### 生成双语报告

```powershell
.\.venv\Scripts\python.exe main.py Questions.md
```

或者通过文件选择窗口运行：

```powershell
.\.venv\Scripts\python.exe main.py --choose
```

### 指定知识库和输出目录

```powershell
.\.venv\Scripts\python.exe main.py Questions.md --knowledge-base "Knowledge Base" --output-dir "Reports" --top-k 5
```

### OCR 选项

```powershell
# 强制整页 OCR
.\.venv\Scripts\python.exe main.py Questions.md --force-full-page-ocr

# 关闭 OCR
.\.venv\Scripts\python.exe main.py Questions.md --no-ocr
```

这两个选项不能同时使用。

---

## 10. 报告与引用

每次运行生成两份 UTF-8 Markdown 报告：

```text
rag_report_<时间戳>_zh.md
rag_report_<时间戳>_en.md
```

报告包含问题、回答、处理状态和来源位置。生成模型接收的证据包含原文，但最终报告中的来源清单不附完整检索原文。

证据编号示例：

```text
[Q001-E01]
```

表示第一个问题的第一条检索证据。

程序检查引用编号是否属于本题提供的证据，但不会自动证明每句话都得到证据支持，也不会自动验证中英文事实完全一致。

| 状态 | 含义 |
|---|---|
| 完成 | 生成流程完成，仍需人工审核 |
| 需复核 | 引用异常、缺失或模型结束状态需要检查 |
| 处理失败 | 网络、认证、格式或长度等问题 |
| 仅检索 | 未调用生成模型 |
| 未检索到证据 | 本次检索没有返回片段 |
| `NOT FOUND` | 模型认为本次提供的证据不足，不代表整个知识库都没有答案 |

程序记录知识库文件指纹，并在建库前后检查资料是否变化。报告保留整体版本哈希，但该哈希不是原始文件备份。

---

## 11. 验证情况与已知限制

### 历史验证记录

2026-11-05 的本地整合验证记录包括：

- 10 项测试通过，覆盖文本、CSV、Office、Markdown、HTML、OCR、检索及引用。
- 现有知识库 11 个文件解析成功。
- 共生成 315 个文本块：TXT 22 块、CSV 250 块、PDF 43 块。
- 整合前后 TXT、CSV 的正文和来源元数据保持一致。

这些结果说明当时的样例与处理流程通过检查，不代表整体问答准确率已经得到量化证明。

**当前仓库没有包含 `tests/` 测试目录。** 上述结果是本地历史验证记录，不能通过空目录测试命令复现。当前可使用问题检查、解析检查和只检索模式进行功能核对。

### 能力边界

- OCR 主要提取文字，不等于理解照片、流程图或图表含义。
- 当前没有启用图片描述模型。
- Office 内嵌图片不能保证经过 OCR；截图型 PPT 可先导出 PDF。
- Excel 公式不会由本程序重算，应先在 Excel 中计算并保存。
- 复杂合并单元格、低清扫描和手写内容需要人工检查。
- Docling 转换失败、部分成功或未产生文本块时会停止；空 TXT 或空 CSV 记录按原有逻辑处理。
- 语义检索只返回有限片段，全表求和、平均值和完整清单不保证准确。
- 当前没有持久化索引、增量更新、多用户服务、重排或父子块检索。
- 增加 `top-k` 可能扩大证据覆盖，也会增加输入长度和无关内容。
- 更好的解析不自动等于更准确的最终回答。

### 当前文案问题

报告页眉仍统一显示“800 字符 / 重叠 120 字符”，这是 TXT/CSV 的初始切分参数，不能代表 Docling 的结构化切分策略。实际处理参数应以本文第 5 节和 `ingestion.py` 为准。

---

## 12. 常见问题

| 问题 | 排查方式 |
|---|---|
| 找不到 API 密钥 | 检查当前进程环境变量或项目根目录 `.env` |
| 首次运行较慢 | 确认是否正在下载或加载模型，CPU 解析复杂 PDF 也可能耗时 |
| PDF 或图片解析失败 | 检查文件是否有效、模型是否下载完整及相关依赖是否可用 |
| 图片没有可检索内容 | 核对 OCR 是否开启，图片是否包含清晰文字；纯视觉内容需要文字说明或额外视觉模型 |
| CSV 提示列数不一致 | 检查分隔符、引号和含换行字段的格式 |
| CSV 提示重复资料 ID | 检查业务编号是否重复 |
| 文本块超过 512 tokens | 检查异常长的标题、表头或内容，调整资料后重新解析 |
| 检索结果不理想 | 先查看解析 JSON，再明确问题中的对象、时间和编号，尝试调整 `top-k` |
| 回答出现 `NOT FOUND` | 核对原文是否存在、解析是否成功、相关片段是否被召回 |
| 修改资料后回答仍引用旧信息 | 重新运行生成报告，并替换下游使用的旧报告 |
| 解析 JSON 输出文件已存在 | 使用新文件名；程序不会自动覆盖 |
| 找不到旧 PDF 切换参数 | 该参数已移除，PDF 统一使用 Docling |

---

## 13. 后续可扩展方向

以下内容尚未实现：

1. 恢复并维护仓库内的自动化测试。
2. 建立固定问题集，衡量检索召回率、引用正确率和回答准确率。
3. 增加关键词与向量混合检索，改善业务编号和专有名词匹配。
4. 增加重排模型，提高最终证据的相关性。
5. 增加持久化索引和增量更新，减少重复解析与向量化。
6. 为 CSV、Excel 增加结构化查询与计算工具。
7. 引入视觉模型，处理图片和图表的语义内容。
8. 增加解析结果预览及交互式问答界面。

---

## 14. 参考资料

- [Super_Rag 项目仓库](https://github.com/Hazy52/Super_Rag)
- [Docling 项目](https://github.com/docling-project/docling)
- [Docling 支持格式](https://docling-project.github.io/docling/usage/supported_formats/)
- [Docling 切分机制](https://docling-project.github.io/docling/concepts/chunking/)
- [Docling 视觉扩展](https://docling-project.github.io/docling/usage/enrichments/)