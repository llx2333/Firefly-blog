---
title: mapleader
published: 2026-11-21
draft: false
description: nvim的mapleader
tags:
  - nvim
category: nvim配置
series: nvim配置
slug: mapleader
---
- nvim配置里的mapleader是一个自定义的前缀键，类似dd,db,diw里先按d再等后续动作的感觉（严格说d是操作符，这里只是类比）。\
  - 在配置中定义leader
  ```lua
  -- 把空格设置成leader
  vim.g.mapleader = " "
  ```
  - 使用leader
  ```lua
  -- 在normal模式下把空格z这个快捷键设置成撤销的功能
  vim.keymap.set("n", "<leader>z", "<Cmd>undo<CR>")
  ```
- 这套机制是怎么工作的？\
  nvim在定义映射时就会把<leader>展开替换成当时mapleader的值，不是按键时才去读取。所以mapleader必须在定义映射之前设置好，之后再改不会影响已有映射——这是最常见的坑。
