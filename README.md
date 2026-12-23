## Hi, I'm Ted 👋

I build backend services and AI agents. I work on multi-agent scheduling, tool calling, retrieval, and evaluation.

[**Ted 的技术博客**](https://ted0924.github.io/tech-blog/) · [Agent 开发面试指南](https://ted0924.github.io/tech-blog/#/guide) · [Email](mailto:1257446007@qq.com)

### Projects and writing

**[Deep Research](https://github.com/Ted0924/deep-research-evalscope)** · Python, AgentScope, asyncio, EvalScope

I built the supervisor–worker scheduler, isolated each worker’s search history and budget, and made concurrent requests for the same page share a single summary. In an offline replay of 848 query groups, this cut simulated summarization calls from 9,657 to 5,996 **(37.9%)**.

[Why can two workers both show `completed` when one timed out?](https://ted0924.github.io/tech-blog/#/deep-research) Follow one request from task assignment to the final report.

**[Agentic RAG for university admissions](https://ted0924.github.io/tech-blog/#/question/148)** · Qwen, BM25, BGE, MySQL

I let the model select evidence IDs and fetch admission ranks from the source table with SQL. On 4,220 queries using abbreviated major names, hybrid retrieval and reranking raised **Hit@1 from 74.43% to 97.37%** over BM25 alone.

**[Agent 开发面试指南](https://ted0924.github.io/tech-blog/#/guide)** · [Source](https://github.com/Ted0924/tech-blog)

用中文整理了 **18 个专题、180 道面试题**，每题附回答和追问。可以从两个实验读起，看看[工具调用缺失时如何恢复](https://ted0924.github.io/tech-blog/#/question/148)，以及[压缩检索上下文会漏掉哪些证据](https://ted0924.github.io/tech-blog/#/question/178)。

### Open source

| Pull request | What I changed | Status |
| --- | --- | --- |
| [modelscope/evalscope #2412](https://github.com/modelscope/evalscope/pull/2412) | Kept MCP tool schemas in sync with their handlers when multiple tools share a name. | Merged |
| [datajuicer/data-juicer #1391](https://github.com/datajuicer/data-juicer/pull/1391) | Fixed token accounting across multiple usage blocks, including missing totals and explicit zeros. | Open |

### Tools I use

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![Pytest](https://img.shields.io/badge/Pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)
