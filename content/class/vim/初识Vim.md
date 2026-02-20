---
title: "初识 Vim - 四大模式"
date: 2025-02-20T20:00:00+08:00
draft: false
description: "了解 Vim 的四种基本模式：Normal、Insert、Command 和 Visual 模式"
tags: ["vim", "基础", "模式"]
categories: ["Vim", "基础教程"]
weight: 1
---

## Vim 模式
主要的四种模式：
- Normal 模式，默认进入的模式，也是最常用的模式
- Insert 模式，插入模式，像正常的文本编辑器一样输入
- Command 模式，命令模式，在底部输入命令
- Visual 模式，可视模式，对文本进行选择

## 四种模式
### Normal 模式，基本移动
- `hjkl` 上下左右
- `gg` 跳到第一行（类似与 `home` 键）
- `G` 跳转到最后一行（类似于 `end` 键）
- `<Ctrl-u> / <Ctrl-b>` 往上翻半页/一页（类似于 `PageUp` 键）
- `Ctrl-d> / <Ctrl-f>` 往下翻半页/一页（类似于 `PageDown` 键）
- `{lineno}gg` 跳转到第 `lineno` 行
- `zz / zt / zb` 光标行设置为屏幕居中/屏幕第一行/屏幕最后一行

### Insert 模式，进入
Normal 模式下通过特定命令进入 Insert 模式
- `i` 代表 "insert"，当前光标之前开始输入
- `a` 代表 "append"，当前光标之后开始输入
- `o` 下方插入新的一行，然后开始输入
- `s` 删除当前光标的字符，然后开始输入
- `I` 在本行的开头开始输入
- `A` 在本行的末尾开始输入
- `O` 上方插入新的一行，然后开始输入
- `S` 删除当前行，然后开始输入
> Tips：大写字母和小写字母的操作存在一定的关联性，可以一起记忆

### Command 模式，进入
Normal 模式下按 `:` 进入 Command 模式
- `:w` 保存当前文件
- `:q` 退出
- `:q!` 放弃当前更改，然后退出
- `:wq` 保存当前更改，然后退出
- `:h {command}` 显示关于命令的帮助
`<Esc>` 回到 Normal 模式

### Visual 模式，进入
- Normal 模式下，按 `v` 进入可视模式
- 进入可视模式之后，可以通过 `hjkl` 来移动选择文本
- 可视模式下 `x / y` 剪贴复制，回到 Normal 模式下按 `p` 粘贴，其中可视模式下，`x` 和 `d` 的效果一致
- Normal 模式下，按 `V` 进入行可视模式，这时候，一次可以选中一整行，其余操作一致
`<Esc>` 回到 Normal 模式
