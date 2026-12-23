<a href="https://tenor.com/view/lofi-browsing-studying-anime-gif-17529094">
  <img align="right" src="./assets/study.gif" width="40%" alt="二次元学习场景" />
</a>

### 我是Gninja

<br clear="both" />

### 项目展示

| 项目 | 简介 |
| :--- | :--- |
| [**AfterFlow ↗**](https://github.com/Gninjaa/afterflow-agent) | 电商智能客服 Agent |
| [**RepoScope ↗**](https://github.com/Gninjaa/reposcope) | 面向 GitHub Issue、PR 与 CI 的多 Agent 研发协作工作台 |

<sub>动态图来源：[Tenor](https://tenor.com/view/lofi-browsing-studying-anime-gif-17529094)</sub>

### 开源协作记录

**[Hugging Face · Sentence Transformers](https://github.com/huggingface/sentence-transformers) · 3 个 PR 已合并**

| 方向 | 协作内容 | PR |
| :--- | :--- | :--- |
| **困难负样本挖掘** | 跳过填充项，减少 CrossEncoder 重排序时的冗余计算。在[维护者的复现实验](https://github.com/huggingface/sentence-transformers/pull/4679#issuecomment-7945386882)中，评分样本对从 416 对降至 128 对，24 个三元组的评分均保持一致。 | [#4679 ↗](https://github.com/huggingface/sentence-transformers/pull/4679) |
| **Qdrant 稀疏检索** | 为单篇文档的一维稀疏向量补齐批次维度，修复 Qdrant 构建索引时的数组越界错误，并补充回归测试。 | [#4662 ↗](https://github.com/huggingface/sentence-transformers/pull/4662) |
| **稀疏向量转换** | 在 PyTorch 稀疏张量导出为 SciPy COO 矩阵时，将 FP16 数值提升为 FP32，解决类型不兼容问题，并补充回归测试。 | [#4663 ↗](https://github.com/huggingface/sentence-transformers/pull/4663) |

**[Tenuo](https://github.com/tenuo-ai/tenuo) · 3 个 PR 已合并**

| 方向 | 协作内容 | PR |
| :--- | :--- | :--- |
| **AutoGen** | 补充研究员与审核员的双角色协作示例及测试，验证各角色的工具权限与越权拒绝。 | [#1076 ↗](https://github.com/tenuo-ai/tenuo/pull/1076) |
| **OpenAI Agents SDK** | 补充原生交接示例、范围更窄的专家授权及离线测试，验证允许调用与越权拦截。 | [#1075 ↗](https://github.com/tenuo-ai/tenuo/pull/1075) |
| **LangGraph** | 补充基于 `Send` 的并行 worker 权限示例，以及越权拒绝和并发测试。 | [#1033 ↗](https://github.com/tenuo-ai/tenuo/pull/1033) |

**待审核的 PR**

| 项目 | 提交内容 | PR |
| :--- | :--- | :--- |
| **Qdrant Client** | 在迁移前检查集合名与目标端别名是否冲突，避免重名导致数据只迁移了一部分。 | [#1822 ↗](https://github.com/qdrant/qdrant-client/pull/1822) |
