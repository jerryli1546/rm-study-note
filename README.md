# RM 学习笔记

RM 学习过程中整理的基础知识笔记，覆盖 **C / C++ / CMake / Linux（Ubuntu）**。内容以“能看懂、能运行、能查错”为目标，代码示例尽量保持可编译，文末附有原文勘误。

## 📚 笔记目录

| 笔记 | 主要内容 | 篇幅 |
| :--- | :--- | ---: |
| [C 语言基础](<C.md>) | 常量与变量、运算符、流程控制、数组、函数、OJ 练习、排序查找、指针 | 1498 行 |
| [C++ 基础](<C++.md>) | 基础语法、数据类型、输入输出、面向对象、命名空间、文件操作 | 744 行 |
| [CMake](<cmake.md>) | Windows + MinGW 实战、target、库、构建类型、Presets、VS Code、常见报错 | 949 行 |
| [Linux（Ubuntu）](<linux(Ubuntu).md>) | 常用命令、Vim、权限与用户组、apt、systemctl、软链接、远程管理 | 379 行 |

## 🧭 建议阅读顺序

```text
C 语言基础 → C++ 基础 → CMake → Linux（Ubuntu）
```

- **C**：打牢语法、指针和算法基础。
- **C++**：在 C 之上理解面向对象、命名空间和文件操作。
- **CMake**：把零散代码组织成可构建的工程。
- **Linux**：熟悉开发、部署和远程调试环境。

## ✨ 笔记特点

- 每个文件都有目录，GitHub 上可直接跳转。
- 代码块按可运行示例整理，关键输出附在代码后。
- 保留“原文勘误”表，标出原始笔记中的笔误和易混淆点。
- CMake 示例在 Windows + MinGW-w64 + Ninja 环境下实际验证。

## 🚀 本地查看

```bash
git clone https://github.com/jerryli1546/rm-study-note.git
cd rm-study-note
```

用支持 Markdown 的编辑器打开即可，例如 VS Code（`Ctrl+Shift+V` 预览）。

---

> 笔记仅供学习交流；若发现错误，欢迎提 Issue 指正。
