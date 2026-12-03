# Humanize

一个给 Codex 用的文字自然化插件。它会把生硬、套话密集、像翻译稿或 AI
初稿的文字改得更像真人认真写出来的，同时尽量不改事实、数字、引用和原意。

它不是 AI 检测器，也不承诺“绕过 AI 检测”。用途是编辑和改写，不是虚构作者、
隐藏抄袭或伪造个人经历。

## 能做什么

- 删掉空泛开场、机械过渡和不承担信息的“总结句”
- 把名词堆叠、空泛大词和翻译腔改成具体的主语、动词和结果
- 调整过度整齐的排比、列表和段落节奏
- 支持中英文，并跟随原文语言、语气和使用场景
- 保护名称、日期、数字、链接、引用、限定词和不确定性
- 附带一个只给修改线索的启发式扫描脚本，不输出“AI 概率”

## 使用

在 Codex 中显式调用：

```text
使用 $humanize 改写下面这段文字。保留全部事实和数字，不要加新信息：

[粘贴文本]
```

也可以直接说“帮我把这段去 AI 味”，插件会按同样的编辑原则处理。

常用模式：

```text
使用 $humanize 做轻度润色，只改最明显的问题。
使用 $humanize 做完整重写，但保留原来的段落结构和观点。
使用 $humanize 检查这段文字为什么读起来机械，先给诊断再改写。
使用 $humanize 把这段中文改得更自然，保持专业口吻，不要口水化。
```

## 安装

### 只安装 skill

这种方式最直接，适用于已经能读取
`${CODEX_HOME:-$HOME/.codex}/skills` 的 Codex 环境：

```bash
git clone https://github.com/luyu7952-beep/humanize.git
mkdir -p "${CODEX_HOME:-$HOME/.codex}/skills"
cp -R humanize/skills/humanize "${CODEX_HOME:-$HOME/.codex}/skills/"
```

重新打开 Codex 或新开一个会话，然后输入 `$humanize`。

### 作为插件

仓库根目录包含 `.codex-plugin/plugin.json` 和 `skills/`，可以作为 Codex
plugin 包使用。通过 Codex 的 Plugins 界面添加这个 Git 仓库并启用后，再调用
`$humanize`。如果你的客户端版本只支持目录型插件，请按该版本要求将整个仓库
放在其插件目录中。

## 风格扫描

脚本只用于找修改线索。它不知道作者是谁，也不能证明文本是否由 AI 生成。

```bash
python3 skills/humanize/scripts/scan_style.py draft.txt
python3 skills/humanize/scripts/scan_style.py draft.txt --json
printf '%s\n' '这是一段待检查的文字。' | \
  python3 skills/humanize/scripts/scan_style.py -
```

## 一个例子

原稿：

> 在这个瞬息万变的时代，这不仅仅是一款效率工具，更是一种全新的工作方式。
> 它能够赋能团队，打造无缝协作闭环，并释放前所未有的潜能。

改写：

> 这款工具把项目进度、负责人和待办放在同一个页面。团队不用再逐个询问进展，
> 周会也能缩短。

第二段增加了原稿没有给出的具体机制，因此实际改写时只有在源文支持这些信息时
才能这样写。这个例子故意展示插件最重要的约束：自然不等于编造。

## 结构

```text
.codex-plugin/plugin.json
skills/humanize/
├── SKILL.md
├── agents/openai.yaml
├── references/rewrite-playbook.md
└── scripts/scan_style.py
assets/humanize.svg
tests/test_scan_style.py
```

## 开发与测试

```bash
python3 -m unittest discover -s tests -v
python3 /path/to/skill-creator/scripts/quick_validate.py skills/humanize
```

## License

MIT
