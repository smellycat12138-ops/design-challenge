# 设计大闯关

一个面向设计学习者的互动答题网页，包含设计知识图片判断题和面试单选、多选题，并按篇章独立记录进度与积分。

## 在线体验

[打开设计大闯关](https://design-challenge.pages.dev/)

篇章直达链接：

- [面试篇](https://design-challenge.pages.dev/?chapter=interview)
- [设计知识篇](https://design-challenge.pages.dev/?chapter=design-knowledge)

备用地址：[GitHub Pages](https://smellycat12138-ops.github.io/design-challenge/)

## 本地运行

项目是纯静态网页，无需安装依赖。克隆仓库后直接打开 `index.html`，或在项目目录启动任意静态文件服务器即可。

## 题库维护

- 页面和题库配置位于 `index.html`。
- 图片题素材位于 `assets/questions/`。
- 品牌资源位于 `assets/brand/`。
- 题图使用带内容哈希的 WebP 文件，以获得更小体积和长期浏览器缓存。
- 新增或调整题目时，请参考 [`assets/questions/README.md`](assets/questions/README.md)，重新生成 WebP 后再更新 `index.html` 中的图片路径。

## 计分规则

- 每题 10 分，答错不扣分。
- 单选题选择任一可接受答案即得分。
- 多选题必须与正确答案集合完全一致才得分。
