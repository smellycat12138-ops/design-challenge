# 设计大闯关题库配置说明

当前题库按篇章独立组织：

- `design-knowledge`：设计知识篇，使用 `image-compare` 二选一图片题。
- `interview`：面试篇，使用 `single-choice` 单选题和 `multiple-choice` 多选题。

每个篇章独立计算进度和积分，每题 10 分，答错不扣分。

## image-compare 二选一图片题

每题放两张图片到本文件夹。

推荐图片尺寸：

- 比例：1.38:1
- 推荐导出：1040 x 754 px，或 1560 x 1130 px
- 最低不建议小于：520 x 377 px

命名规则：

- 正确图：`question-001_Y.png`
- 错误图：`question-001_N.png`

对应 `index.html` 配置：

```js
{
  type: "image-compare",
  id: "001",
  images: [
    "assets/questions/question-001_Y.png",
    "assets/questions/question-001_N.png"
  ],
  explanation: "这里写答题后的讲解。"
}
```

正确答案通过文件名末尾的 `_Y` 判断，图片在数组中的顺序可以调整。

## single-choice 单选题

学生只能选择一个答案。`correctAnswers` 可以填写一个或多个选项 ID：填写多个时，选择其中任意一个都算正确，适合“根据实际情况选择 A 或 C”这类题。

```js
{
  type: "single-choice",
  id: "interview-001",
  prompt: "这里写题干",
  options: [
    { id: "a", label: "选项 A" },
    { id: "b", label: "选项 B" },
    { id: "c", label: "选项 C" }
  ],
  correctAnswers: ["a", "c"],
  explanation: "这里写答题后的原因或讲解。"
}
```

上例中选择 A 或 C 都得 10 分。

## multiple-choice 多选题

学生可以选择多个答案。提交答案时，所选集合必须与 `correctAnswers` 完全一致才得 10 分；多选、少选和错选均不得分，不设部分分。

```js
{
  type: "multiple-choice",
  id: "interview-002",
  prompt: "这里写题干",
  options: [
    { id: "a", label: "选项 A" },
    { id: "b", label: "选项 B" },
    { id: "c", label: "选项 C" }
  ],
  correctAnswers: ["a", "b"],
  explanation: "这里写答题后的原因或讲解。"
}
```

## 新增题目检查清单

- `id` 在当前篇章内保持唯一。
- `type` 使用已支持的英文标识。
- 每个 `correctAnswers` 值都能在 `options.id` 中找到。
- 单选题至少有一个可接受答案，多选题至少有两个正确答案。
- 题干、选项和讲解均填写完整。
- 新题加入对应篇章的 `questions` 数组，不要混入另一个篇章。
