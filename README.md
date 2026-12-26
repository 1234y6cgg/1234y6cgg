[![1234y6 · Java Backend & AI Applications](./header.svg)](https://github.com/1234y6cgg)

我用 Java 做后端，也在做两个和「反馈」有关的项目。一个帮开发者找出 RAG 改版后答错的问题，另一个让面试练习有机会重来一次。

### [RagDiff](https://github.com/1234y6cgg/RagDiff)　·　RAG 回归评测

改完重排策略，整体召回率提高了，为什么还有问题答得更差？我把两版回答按题配对，沿着检索、重排和生成链路逐步对照。失败样本可以在看板里复核，回归规则也能在 CI 里执行。

[试用 v1.0.0](https://github.com/1234y6cgg/RagDiff/releases/tag/v1.0.0)　/　[系统架构](https://github.com/1234y6cgg/RagDiff/blob/main/docs/architecture.svg)　/　[任务恢复](https://github.com/1234y6cgg/RagDiff/blob/main/docs/queue.md)　/　[评测口径](https://github.com/1234y6cgg/RagDiff/blob/main/docs/metrics.md)

### [FaceMock](https://github.com/1234y6cgg/facemock)　·　Java 后端面试训练

从简历和项目经历出发做模拟面试。语音回答转成文字后，可以逐项看反馈、重答同一道题，再比较两次表达。薄弱点留到下一次练习。

---

**后端工程**　Java 17 · Spring Boot · MySQL · Redis · Docker

**AI 应用**　RAG · 多模型评测 · Agent · 语音转写
