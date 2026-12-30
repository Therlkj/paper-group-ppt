# 学术汇报 PPT · paper-group-ppt

用于制作和修改可编辑 PowerPoint，也可按已有页面准备试讲。支持单篇精读、多篇文献比较、专题综述和研究进展汇报。

## 使用示例

**单篇精读**

> 请用 `$paper-group-ppt` 根据这篇论文制作 15 分钟的中文组会 PPT。听众第一次接触这个领域，用原文案例讲清方法，解释哪项证据支持哪项贡献。

**多篇比较**

> 用 `$paper-group-ppt` 对比这三篇研究的主要假设、方法和证据。标出不能直接比较的结果，说明各自的局限。

**研究进展**

> 用 `$paper-group-ppt` 把本月的研究记录做成 8 分钟进展汇报，讲清上次的问题、这次的尝试、失败结果和下一步计划。

**局部改稿或试讲**

> 用 `$paper-group-ppt` 改第 4 页和对应备注，说明为什么选这个例子、结果说明什么，以及它如何引出下一页。保留原文件名。

> 用 `$paper-group-ppt` 面向初学者逐页讲解，遇到图表先教我怎么看。只讲解，不改文件。

## 默认设置

新建时采用 16∶9，正文与逐页演讲备注默认英文。指定中文时，标题用宋体，正文用楷体。页数和讲稿长短根据内容和汇报时间调整。修改已有文件时沿用原稿语言和风格。详见 [SKILL.md](SKILL.md)。

## 安装

使用 Git 安装到默认技能目录。已有同名目录时，先检查本地版本。

```sh
git clone https://github.com/Therlkj/paper-group-ppt.git ~/.codex/skills/paper-group-ppt
```

也可以下载 ZIP，解压后将包含 `SKILL.md` 和 `agents/openai.yaml` 的 `paper-group-ppt` 目录放在 `~/.codex/skills/` 下。已配置 `CODEX_HOME` 时放到该目录的 `skills/` 下。重新打开 Codex 后，用 `$paper-group-ppt` 调用。

本技能提供制作流程和界面配置。导出和检查 PPTX 需要本地有可用的制作、渲染工具与相应字体。
