
# 🤖 Advanced Self-RAG System
一个基于 **LangGraph** 的企业级多智能体 RAG 系统，实现了 **Self-RAG（自纠错）** 核心机制。系统通过智能路由、文档质量二元评估、自动降级（本地知识库 ↔ 网络搜索）等能力，确保回答的准确性和鲁棒性。支持智谱 AI (GLM-4) 模型。

---

## ✨ 核心特性
- 🧠 **Self-RAG 机制**：使用 LLM 对检索文档进行二元相关性评分（`yes/no`），自动在本地知识库与网络搜索间智能切换
- 🔄 **多智能体协作**：10 个专业智能体协同工作（Router、Retriever、Grader、Reformulator、Web Searcher、Synthesizer、Generator、Fact Checker、Safety Checker、Clarifier）
- 🌐 **双源知识**：本地向量库（Chroma）+ 实时网络搜索（DuckDuckGo），支持自动降级
- 🔍 **多格式文档支持**：PDF、TXT、DOCX 自动解析，支持 URL 导入
- 🛡️ **安全与事实核查**：内置内容安全检测和声明自动核查
- ⚙️ **参数可配置**：Chunk Size、Top K、LLM Temperature 等全可调
- 📝 **完整工作流可视化**：实时展示智能体执行路径和决策日志

---

## 🏗️ 系统架构
### 智能体工作流图
```mermaid
flowchart TD
    Start([用户提问]) --> Router
    Router -->|retrieve| Retriever["Retriever 本地检索"]
    Router -->|reformulate| Reformulator["Reformulator 查询重写"]
    Router -->|web_search| WebSearcher["WebSearcher 网络搜索"]
    Router -->|clarify| Clarifier["Clarifier 澄清"]
    Router -->|generate| Generator["Generator 直接回答"]
    
    Retriever --> Grader["Grader 文档评估"]
    Grader -->|yes_relevant| Synthesizer["Synthesizer 信息综合"]
    Grader -->|no| WebSearcher
    Grader -->|模糊| Reformulator
    Grader -->|clarify| Clarifier
    
    Reformulator --> Retriever
    WebSearcher --> Synthesizer
    Synthesizer --> Generator
    Generator --> FactChecker["FactChecker 事实核查"]
    FactChecker --> SafetyChecker["SafetyChecker 安全审查"]
    SafetyChecker --> End([返回答案])
    Clarifier --> End
    Generator --> End
```

### Self-RAG 评估机制详解
系统的核心创新在于 `Grader Agent`，它使用**结构化输出（Structured Output）** 对检索文档进行严格评估，评估结果直接决定后续流程走向：

| 字段    | 说明                                                                 |
|---------|----------------------------------------------------------------------|
| score   | 二元评分：`yes`（高度相关）/ `no`（不相关/部分相关）|
| reason  | LLM 给出的评分理由（增强可解释性，便于问题排查）|
| action  | 后续动作：`synthesize`/`reformulate`/`web_search`/`clarify`          |

#### 自动降级策略
- ✅ 当 `score = "yes"` → 继续使用本地知识库综合生成
- ⚠️ 当 `score = "no"` → 无条件切换至网络搜索，避免幻觉
- 🔄 当文档模糊 → 重写查询词并重试检索（最多 2 次，防止死循环）

---

## 🚀 快速开始
### 环境要求
- Python: 3.10 或更高版本
- pip / conda 包管理器
- 智谱 AI API 密钥（需提前注册获取）

### 安装步骤
1️⃣ 克隆项目
```bash
git clone https://github.com/your-username/your-repo-name.git
cd your-repo-name
```

2️⃣ 创建虚拟环境（推荐）
```bash
# 使用 venv
python -m venv venv

# Linux/Mac 激活
source venv/bin/activate
# Windows 激活
venv\Scripts\activate
```

3️⃣ 安装依赖
```bash
pip install -r requirements.txt
```

4️⃣ 配置 API 密钥
创建 `.streamlit/secrets.toml` 文件（重要：**不要上传到 Git**，已加入.gitignore）：
```toml
# 智谱 AI API 密钥（必需）
[ZHIPUAI]
ZHIPUAI_API_KEY = "your_zhipuai_api_key_here"
```
> 获取 API Key：[智谱 AI 开放平台](https://open.bigmodel.cn/)

5️⃣ 运行应用
```bash
streamlit run app.py
```

🎉 启动成功后，访问 `http://localhost:8501` 即可使用！

---

## 💡 使用指南
### 配置知识源
在侧边栏完成以下操作：
1. **添加知识源**：
   - 上传文件：支持 PDF、TXT、DOCX 格式（批量上传需压缩为ZIP）
   - 导入 URL：每行一个 URL（支持博客、Medium、文档类网页）
2. **调整核心参数**：
   | 参数           | 默认值 | 推荐范围 | 说明                     |
   |----------------|--------|----------|--------------------------|
   | Chunk Size     | 250    | 200-500  | 文本分块大小，影响检索粒度 |
   | Retriever K    | 3      | 3-5      | 返回的 Top-K 相关文档数  |
   | Temperature    | 0.0    | 0.0-0.3  | LLM 创造性，0 最稳定     |
3. **生效配置**：点击 "Apply Parameters & Update Knowledge" 完成知识库更新。

### 聊天交互
1. 输入问题：在聊天框中输入需要查询的问题（支持多轮对话）
2. 查看流程：实时显示智能体执行日志（Router 决策→Retriever 检索→Grader 评估等）
3. 详情展开：
   - Workflow Log：完整的智能体执行步骤和决策依据
   - Agent Configuration：当前使用的模型/参数配置
   - Workflow Diagram：智能体流转可视化图

---

## 📁 项目结构
```
your-project/
├── app.py                      # 主应用（Streamlit + LangGraph 核心逻辑）
├── requirements.txt            # Python 依赖清单（一键安装）
├── README.md                   # 项目说明文档（本文件）
├── .streamlit/
│   └── secrets.toml            # API 密钥配置（不上传Git）
├── data/                       # 数据目录（自动生成）
│   ├── documents/              # 上传的原始文档
│   └── chroma_db/              # Chroma 向量数据库文件
└── .gitignore                  # Git 忽略规则（密钥/缓存/日志）
```

---

## 🧩 技术栈
| 类别         | 技术选型                | 核心作用                     |
|--------------|-------------------------|------------------------------|
| 前端框架     | Streamlit               | 快速构建交互式 Web 界面      |
| LLM 框架     | LangChain               | RAG/智能体/Tools 核心抽象    |
| 工作流编排   | LangGraph               | 有状态多智能体图编排         |
| 向量数据库   | ChromaDB                | 本地轻量化向量存储/检索      |
| 嵌入模型     | ZhipuAI Embedding-2     | 文本向量化（适配中文场景）|
| LLM 模型     | ZhipuAI GLM-4           | 核心推理/生成/评估           |
| 网络搜索     | DuckDuckGo Search       | 开源实时网络检索             |
| 文档解析     | PyPDF2、docx2txt        | 多格式文档加载/解析          |
| 文本分块     | Tiktoken Encoder        | 基于 Token 的智能分块        |

---

## 🔧 高级功能
### Self-RAG 完整工作流
```
用户提问 → Router 分析问题类型 → 分支执行：
├─ 检索分支：Retriever 本地检索 → Grader 评估相关性 → 
│  ├─ 相关 → Synthesizer 综合 → Generator 生成 → FactChecker 核查 → SafetyChecker 审查 → 返回答案
│  ├─ 不相关 → WebSearcher 网络搜索 → 综合/生成/核查/审查 → 返回答案
│  └─ 模糊 → Reformulator 重写查询 → 重新检索
├─ 直接生成分支：Generator 回答 → 核查/审查 → 返回答案
└─ 澄清分支：Clarifier 追问用户 → 返回引导结果
```

### 容错机制（工程亮点）
- 网络超时：Web Search 失败时自动记录日志，降级为本地检索
- 评分异常：Grader 输出异常时，默认切换至网络搜索
- 文档为空：无匹配文档时，自动触发网络搜索兜底
- 重试限制：查询重写最多 2 次，避免无限循环

---

## 📊 配置参数说明
| 参数名称       | 默认值 | 调整建议                | 影响说明                     |
|----------------|--------|-------------------------|------------------------------|
| Chunk Size     | 250    | 短文档调小/长文档调大   | 越小检索越精准，越大效率越高 |
| Retriever K    | 3      | 复杂问题调大（4-5）| 越多覆盖信息全，越少噪音低   |
| Temperature    | 0.0    | 非事实类问题可调至0.3   | 越高创造性强，越低准确性高   |

---

## 🚧 开发路线图
- [ ] 异步优化：实现多智能体并行执行，提升响应速度
- [ ] 持久化存储：对话历史/检索结果缓存到 SQLite
- [ ] 多模态支持：新增图片/OCR 解析能力
- [ ] 多向量库适配：支持 Pinecone、Milvus 分布式向量库
- [ ] 缓存机制：高频问题/检索结果本地缓存
- [ ] A/B 测试：支持 GLM-4/文心一言/通义千问多模型对比

---

## 🐛 故障排查
### 常见问题&解决方案
| 问题现象                                  | 解决方案                                                                 |
|-------------------------------------------|--------------------------------------------------------------------------|
| 启动报错 `st.session_state has no attribute "model_name"` | 在 `app.py` 初始化部分添加：<br>`if "model_name" not in st.session_state: st.session_state.model_name = "glm-4"` |
| 网络搜索失败                              | 检查网络连通性，DuckDuckGo 不可用时，系统会自动降级为本地检索             |
| 文档检索为空                              | 调整 Chunk Size（建议200），或上传更多相关文档，检查文档编码格式         |
| 模型调用超时                              | 检查 API 密钥有效性，或降低 Retriever K 减少上下文长度                   |

---

## 📄 开源协议
本项目采用 **MIT License** 开源，允许商业/非商业使用、修改和分发，需保留原作者声明。

---

## 👨‍💻 贡献指南
欢迎提交 Issue/PR 改进项目：
1. 提交 Bug：在 GitHub Issues 中描述问题现象+复现步骤
2. 功能开发：Fork 仓库 → 新建分支 → 提交代码 → 发起 Pull Request
3. 代码规范：遵循 PEP 8 规范，新增功能需补充注释

---

## 🙏 致谢
- [LangChain](https://github.com/langchain-ai/langchain)：LLM 应用开发核心框架
- [LangGraph](https://github.com/langchain-ai/langgraph)：多智能体工作流编排
- [Streamlit](https://github.com/streamlit/streamlit)：快速 Web 应用开发
- [智谱 AI](https://open.bigmodel.cn/)：GLM-4 模型支持
- [Chroma](https://github.com/chroma-core/chroma)：轻量化向量数据库

---

## 📮 联系方式
- 项目作者：Telescope
- 邮箱：telescope11@qq.com
- GitHub：https://github.com/Telescope11

🎉 欢迎使用 Advanced Self-RAG System，助力企业级知识库问答效率提升！
