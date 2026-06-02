# Knowledge Hub Content Templates

当生成知识总结文档时，请严格根据所属分类（Algorithm, Pitfall, Practice）选择以下对应的 Markdown 模板进行填充。

## 1. 算法与深度分析 (Algorithm)
**分类路径**: `docs/Knowledge.Hub/algorithms/`
**文件命名**: `algorithm-{name}-YYYYMMDD.md` (例如: `algorithm-nfp-clipping-20231012.md`)

```markdown
# 算法分析: {算法/功能名称}

## 1. 场景描述
> 简述该算法在项目中的应用场景、要解决的核心问题以及输入输出。

## 2. 核心逻辑与复杂度
- **时间复杂度**: O(?)
- **空间复杂度**: O(?)
- **逻辑步骤**:
  1. ...
  2. ...

## 3. 边界条件与异常处理
- **边界场景 A**: 处理方式...
- **异常场景 B**: 容错机制...

## 4. 核心代码片段
\`\`\`{语言}
// 关键实现代码，带注释
\`\`\`
```

## 2. 常见陷阱与避坑 (Pitfall)
**分类路径**: `docs/Knowledge.Hub/pitfalls/`
**文件命名**: `pitfall-{name}-YYYYMMDD.md` (例如: `pitfall-clipper-tolerance-20231012.md`)

```markdown
# 避坑指南: {陷阱/Bug名称}

## 1. 错误现象 (Symptoms)
> 详细描述 Bug 发生时的现象、报错信息或异常行为。

## 2. 根本原因分析 (Root Cause)
> 深入剖析为什么会发生这个问题？是第三方库的坑、环境差异还是设计缺陷？
> 可选：附上简单的复盘推导图

## 3. 解决方案 (Solution)
> 描述最终是如何解决该问题的。

## 4. 修复代码对比 (Diff)
\`\`\`diff
- // 错误的代码
+ // 正确的代码
\`\`\`

## 5. 经验教训 (Takeaways)
> 我们从这个坑里学到了什么？未来如何避免？
```

## 3. 最佳实践与架构 (Practice)
**分类路径**: `docs/Knowledge.Hub/practices/`
**文件命名**: `practice-{name}-YYYYMMDD.md` (例如: `practice-git-commit-style-20231012.md`)

```markdown
# 最佳实践: {实践/规范名称}

## 1. 规范概述
> 一句话总结该最佳实践的核心思想。

## 2. 为什么需要它 (Why)
> 对比采用该实践前后的差异，说明带来的具体好处（如性能提升、可读性增强等）。

## 3. 具体实施指南 (How)
- **规则 1**: ...
- **规则 2**: ...

## 4. 示例 (Examples)
### ✅ 推荐做法 (Do)
\`\`\`{语言}
// 好的代码示范
\`\`\`

### ❌ 错误做法 (Don't)
\`\`\`{语言}
// 坏的代码示范
\`\`\`
```