# explain-artifact · 从一个问题写出一堂小课

把“帮我讲懂这个”写成一份能单独读的 Markdown 讲稿，再按需要做成 HTML。讲稿里会写清楚每幅图、每个按钮要帮读者看出什么。只想先审内容，读到讲稿就够了。

## 如果只让读者动一个滑块

> 两个振动叠在一起，一个每秒两次，一个每秒五次。把第二个振动调强，频谱上那根线会往右走，还是往上长？

这个问题可以用来开一堂频谱入门课。先让读者猜一次，再把同一段信号的波形和频谱摆在一起。滑块只改第二个振动的振幅。左边的曲线变了形，右边的线长高了，位置还在 5 Hz。

我喜欢在这里停一下。刚才我们知道是哪两个振动，才把它们加在一起。现在只给一段陌生的波形，又怎么找出里面的节奏？这就有了讲下一步的理由。

[完整的教学案例](references/examples.md)还写了另一种选择。读者已经懂频谱、只想知道该取多长的观测窗口时，直接比较两次计算的结果，入门动画就可以省掉。上面的滑块是案例中的设计，仓库自带的可运行示例见下文。

## 看一份讲稿怎样变成页面

[示例讲稿](examples/lesson.md)讨论修改讲稿和修改网页的区别。[对应的 HTML](examples/lesson.html)保留了正文和配图。把本仓库下载到本地，用浏览器打开 `examples/lesson.html`，也可以在仓库根目录用 Python 3 重建它。

```bash
python3 examples/build.py
```

这个小脚本只处理示例里的几种写法。离线阅读时保留与 `examples/` 同级的 `references/` 目录，页面从那里读取 SVG。重建示例不需要调用模型。

## 交给 Agent

保留本仓库的目录结构，按宿主约定安装为 `explain-artifact`。可以直接给出读者已经会什么，以及读完后想自己判断什么。

```text
用 $explain-artifact 讲一下，为什么恒星会穿过看起来很稳定的旋臂。
我知道恒星会绕星系中心运动。希望读完能判断一颗标记的恒星
会不会一直留在同一条旋臂里。先给我讲稿和配图思路。
```

[执行入口](SKILL.md) · [教学设计](references/lesson-design.md) · [了解读者](references/learner-diagnosis.md) · [HTML 核验](references/html-delivery.md) · [更多 Skill](https://github.com/yyihuan/agent-skills)

<details>
<summary>展开看讲稿、插图和网页在什么时候修改</summary>

内容有问题时改回讲稿。只有布局和控件出了问题，才留在页面里修。页面能正常打开之后，读者能否自己作出预测，还要听读者的回答。

![先写讲稿并审查教学逻辑，需要网页时才制作呈现，核验发现内容问题就回到讲稿](docs/diagrams/lesson-design.svg)

结构图可配合 [document-diagrams](https://github.com/yyihuan/document-diagrams-skill) 制作。[可选的通俗化改写](references/plain-language-rewrite.md)要求保留原稿、复核事实和限定条件。这里没有测试外部 Gemini 服务或比较模型的写作质量。

`v0.1.0` 是发布时整理的旧版快照，标签日期不代表首次写作日期。`v0.2.0` 增补了参考资料与示例。

</details>

No license is granted beyond applicable default rights for original material at this stage. External software and linked sources retain their own licenses; dependencies are not vendored.
