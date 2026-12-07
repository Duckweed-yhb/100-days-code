# MoonBit · 100 天教程路线

MoonBit 的系统学习入口，提供**两种进入方式、同一批内容**：按天推进的教程，和按主题查阅的示例库。

> 状态：**进行中**。Day01–05 已完成并通过真实 MoonBit 工具链验证；Day06–25 规划中。

## 双入口

| 入口 | 风格 | 组织方式 | 适合谁 |
|---|---|---|---|
| [100days/](./100days/README.md) | python-100-days 式每日教程 | 按天走：Day01 → Day25 顺着学，每天一篇完整文章（概念→代码→坑→练习→小结） | 从头系统学、打卡式坚持 |
| [by-example/](./by-example/README.md) | go-by-example 式极简示例页 | 按主题查：想学 match 直接打开对应示例 | 有明确目标、查字典式学习 |

两边的内容是同源的：每个 Day 的代码与讲解复用 `by-example/` 下对应示例，`100days/` 只负责"怎么学"的引导。

## 目录结构

```
moonbit-100-days/
├─ README.md              # 本文件（总入口）
├─ 100days/               # 按天教程
│   ├─ README.md          # 路线总表与进度
│   └─ Day01.md … Day05.md
└─ by-example/            # 主题示例库
    ├─ README.md          # 示例清单与运行说明
    └─ hello/ variables/ types/ functions/ control/
        └─ main.mbt + moon.mod + moon.pkg + expected.txt + note.md
```

## 进度

### 阶段 1 · 基础（Day 01–10）

| Day | 主题 | 示例 | 状态 |
|---|---|---|---|
| 01 | Hello, MoonBit! · 入口与 println | [hello](./by-example/hello/) | ✅ 已验证 |
| 02 | 变量与绑定 · let / let mut | [variables](./by-example/variables/) | ✅ 已验证 |
| 03 | 基本类型 | [types](./by-example/types/) | ✅ 已验证 |
| 04 | 函数 | [functions](./by-example/functions/) | ✅ 已验证 |
| 05 | 控制流 · if / match / while | [control](./by-example/control/) | ✅ 已验证 |
| 06 | 元组 | — | 规划中 |
| 07 | 数组 | — | 规划中 |
| 08 | 结构体 | — | 规划中 |
| 09 | 枚举与模式匹配 | — | 规划中 |
| 10 | Trait 接口 | — | 规划中 |

### 阶段 2 · 进阶（Day 11–20）· 规划中

trait-impl / generics / option / result / iter / string / json / cli / files / tests

### 阶段 3 · 实战（Day 21–25）· 规划中

plugin / base64 / date / sort / wasm

## 运行示例

```bash
cd by-example/hello
moon run main.mbt --target-dir <任意纯 ASCII 临时目录>
```

> 仓库路径中若含非 ASCII 字符，GNU assembler 可能无法处理，需要用 `--target-dir` 指向纯 ASCII 目录（例如 `C:\Users\<you>\AppData\Local\Temp\mh-examples`）。

## 约定

- `100days/DayNN.md`：当天的学习路径——目标 → 步骤 → 要点 → 练习 → 打卡。
- `by-example/<topic>/`：`main.mbt`（可独立运行）+ `moon.mod` / `moon.pkg`（包声明）+ `expected.txt`（期望输出）+ `note.md`（讲解）。
- `expected.txt` 与 `moon.pkg` 是示例工程的一部分，**不是构建产物**，需随仓库保留。

## 来源

本目录为原创内容：早期版本在 `02-职业与发展/技术栈/02-编程语言/Moonbit/` 下迭代，2026-10-15 并入本仓库统一维护。
