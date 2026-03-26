# Document Outline Templates

Use these as starting points. User may add, remove, or reorder sections.
Mark sections likely to involve technical decisions with `[DECISION]`.

---

## ERD / Technical Design Document

```markdown
# {Document Title}

> Owner: {team/person}
> Status: Draft
> Last Updated: {date}

---

## 一、问题与目标
### 1.1 要解决什么问题
### 1.2 目标（交付物和成功标准）
### 1.3 非目标（明确不做什么）

## 二、整体思路 / 架构 [DECISION]
### 2.1 核心挑战
### 2.2 方案概览（架构图）
### 2.3 为什么选这个方向（备选方案对比）

## 三 ~ N、详细设计
### X.1 模块/子系统 A [DECISION]
### X.2 模块/子系统 B [DECISION]
（每个模块包含：设计细节、数据结构/接口、流程图）

## N+1、输出格式 / 接口定义
（JSON Schema / API 定义 / 数据结构）

## N+2、与上下游的对接
（数据流、依赖关系、集成方式）

## N+3、落地计划
| 阶段 | 时间 | 交付物 | 依赖 |

## N+4、风险与缓解
| 风险 | 影响 | 缓解措施 |

## N+5、待确认事项
| # | 问题 | 影响范围 | 优先级 |

## 附录
A. 备选方案详情（落选的技术选型）
B. 决策日志
C. 参考资料
```

---

## One Pager

```markdown
# {Title} — One Pager

> Owner: {team/person}
> Status: Draft
> Last Updated: {date}

## 问题
（1-2 段描述当前痛点）

## 提案
（核心方案，1 页以内，含架构图）

## 关键决策 [DECISION]
| 决策点 | 选择 | 理由 |

## 影响面
- 涉及团队/系统
- 预期收益
- 潜在风险

## 时间线
| 里程碑 | 时间 | 交付物 |
```

---

## RFC (Request for Comments)

```markdown
# RFC: {Title}

> Author: {person}
> Status: Draft / Under Review / Accepted / Rejected
> Created: {date}

## 动机
（为什么需要这个变更）

## 提案 [DECISION]
### 设计概览
### 详细设计

## 备选方案 [DECISION]
### 方案 A
### 方案 B
### 为什么选择当前提案

## 迁移计划
（如何从现状迁移到新方案）

## 影响
- 性能影响
- 兼容性
- 安全性

## 待讨论
（希望 reviewer 重点关注的问题）
```

---

## Planning Document

```markdown
# {Title} — {Year} 规划

> Owner: {team/person}
> Last Updated: {date}

## 背景
（当前现状和挑战）

## 目标
### O1: {目标一}
- KR1.1: {量化指标}
- KR1.2: {量化指标}

### O2: {目标二}
- KR2.1: ...

## 详细计划

### O1 详细方案
#### Q1-Q2 计划
#### Q3-Q4 计划

### O2 详细方案
...

## 里程碑
| 时间 | 里程碑 | 关键交付物 | 负责人 |

## 资源需求
（人力、基础设施、预算）

## 风险
| 风险 | 概率 | 影响 | 缓解 |

## 待确认事项
| # | 问题 | 影响 | 优先级 |
```
