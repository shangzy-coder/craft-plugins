# Docs 目录结构

基于 Diataxis 框架的文档目录结构。

## 目录说明

```
docs/
├── tutorials/          # 教程 - 引导新手学习
│   └── getting-started.md
├── guides/             # 指南 - 解决具体问题
│   └── how-to-*.md
├── reference/          # 参考 - 技术细节查询
│   ├── api/
│   │   └── openapi.yaml
│   └── configuration.md
└── explanations/       # 解释 - 深入理解概念
    └── architecture.md
```

## 四种文档类型

| 类型 | 目的 | 受众 | 特点 |
|------|------|------|------|
| Tutorials | 学习导向 | 新手 | 手把手教学，有明确的学习目标 |
| Guides | 任务导向 | 中级用户 | 解决具体问题，假设已有基础知识 |
| Reference | 信息导向 | 所有用户 | 准确、完整、可快速查找 |
| Explanations | 理解导向 | 高级用户 | 解释为什么，讨论设计决策 |
