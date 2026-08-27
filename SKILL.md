---
name: question-generator
version: 1.0.0
agent_created: true
slug: question-generator
displayName: AI 出题官 · Question Generator
summary: 按方向/难度生成带答案要点的训练与考试题
description: Use this skill to generate high-quality assessment questions with answer keys, difficulty levels, and coverage maps for HR, product management, and customer service topics. Trigger when the user asks to create questions, make a quiz, build an exam, or produce training items.
tags: [question-generation, hr, product, customer-service, education]
license: MIT
homepage: https://github.com/Chen-Clark/question-generator
---

## 一句话上手
按「方向 + 题型 + 难度」批量产出带考点、答案要点和解析的题，覆盖 HR / 产品 / 客服三大方向，可直接用于训练或考试。

## 触发场景
- 用户说「出 10 道产品经理面试题 / 给客服做套培训题 / 生成 HR 胜任力考题」
- 用户给材料要求「基于这份文档出题」
- 关键词：出题、quiz、考试、训练题、assessment、题库

## 题型库
- 单选 / 多选：四选项 + 正确答案 + 解析
- 简答：评分要点（3–5 条）
- 情景题：给场景 + 期望处理步骤
- 案例分析：材料 + 多问 + 综合评分维度

## 难度分级
- L1 基础：概念记忆、流程复述
- L2 应用：给定情境选/用方法
- L3 综合：跨知识点分析、权衡决策
- L4 高阶：非常规、开放、需判断取舍

## 方向适配
- HR：招聘筛选、胜任力模型、面试设计、员工关系
- 产品：需求分析、SKU/库存/定价、PRD、数据指标
- 客服：SOP、投诉处理、话术、QA、情绪管理

## 标准输出结构（每题）
```markdown
### Qn（难度 Lx / 题型）
题干：...
选项/A. ... B. ...
考点：...
答案要点：...
解析：为什么对、常见错在哪
```

## 工作流
1. 确认方向、题型分布、难度比例、题量
2. 先列「考点覆盖表」，避免偏题
3. 逐题生成，保证答案可验证（非主观瞎编）
4. 汇总成表，标注哪些需人工复核

## 注意事项
- 答案必须可证伪/可核对，开放式题给评分维度而非唯一解
- 不泄露真实企业机密数据，用脱敏示例
- 难度标签真实：别把 L1 标成 L3

## 排错
- 用户没给方向：先问「考谁、考什么、怎么用」
- 材料涉密：基于脱敏要点出题，不引用原文
