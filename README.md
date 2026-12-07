# 100-Days-Code · 百日编程计划

> 八条"按天推进"的编程自学路线统一收纳：**Python、Rust、MoonBit、Java、C、C++、C#、Go**。
> 每条路线自带阶段划分与每日一篇的正文，可以直接从 Day01 顺着走。

## 目录导航

| 目录 | 内容 | 篇数 | 性质 | 状态 |
|---|---|---:|---|---|
| [`00-学习计划/`](./00-学习计划/) | 多语言并行的排程与里程碑 | 1 | 个人计划 | 在用 |
| [`python-100-days/`](./python-100-days/) | 骆昊《Python - 100天从新手到大师》本地整理版 | 121 | 第三方开源课程 | 完整 |
| [`rust-100-days/`](./rust-100-days/) | 零基础 → 系统编程（对齐开源操作系统训练营） | 103 | 本仓库原创 | Day01–100 |
| [`moonbit-100-days/`](./moonbit-100-days/) | 每日教程 + 主题示例库双入口 | 13 | 本仓库原创 | Day01–05，进行中 |
| [`java-100-days/`](./java-100-days/) | JavaSE → SpringBoot → 分布式 → 项目实战 | 101 | 改编自 B 站路线文案 | Day01–100 |
| [`c-100-days/`](./c-100-days/) | 语法 → 指针内存 → 数据结构 → 算法 → 系统底层 | 101 | 本仓库原创 | Day01–100 |
| [`cpp-100-days/`](./cpp-100-days/) | 基础 → OOP → STL → 现代 C++ → 并发 | 101 | 本仓库原创 | Day01–100 |
| [`csharp-100-days/`](./csharp-100-days/) | 基础 → .NET → 异步 → 数据访问与 Web | 101 | 本仓库原创 | Day01–100 |
| [`go-100-days/`](./go-100-days/) | 基础 → 并发 → 标准库 → 网络与微服务 | 101 | 本仓库原创 | Day01–100 |

统计口径：`篇数` 为该目录下 `.md` 文件总数（含目录 README）。

## 目录结构

```
100-days-code/
├─ README.md                 # 本文件：总索引
├─ LICENSE                   # MIT（仅覆盖原创部分）
├─ .gitignore
├─ 00-学习计划/
│   └─ Python与Rust并行学习计划.md
├─ python-100-days/          # 第三方课程，结构沿用原作者
│   ├─ README.md
│   ├─ 01-Python语言基础/ … 09-项目实战/
│   ├─ 99-附加资料/番外篇/    # 非主线文章（原「番外篇」）
│   └─ res/                  # 课程配图
├─ rust-100-days/
│   ├─ README.md / 更新日志.md / 训练营对齐学习计划.md
│   └─ 01-Rust语言基础/ … 06-生态方向与综合/
├─ moonbit-100-days/
│   ├─ README.md
│   ├─ 100days/              # Day01–05 + 路线表
│   └─ by-example/           # hello/variables/types/functions/control
├─ java-100-days/            # 01-JavaSE基础 … 08-项目实战
├─ c-100-days/               # 01-C语言基础 … 08-综合项目
├─ cpp-100-days/             # 01-C++基础 … 08-综合项目
├─ csharp-100-days/          # 01-C#基础 … 08-综合项目
└─ go-100-days/              # 01-Go基础 … 08-综合项目
```

## 怎么选路线

- **零基础、想先建立编程手感**：先走 `python-100-days/` 的前 40 天，再切入任一静态类型语言。
- **想打系统底层功底**：`c-100-days/` → `rust-100-days/`（后者对齐 rCore 训练营，第 5 阶段进入 no_std 与操作系统）。
- **想做后端/求职**：`java-100-days/` 或 `go-100-days/`；`csharp-100-days/` 偏 .NET 生态。
- **想补 C++ 工程能力**：`cpp-100-days/` 的 04–07 阶段（STL / 现代 C++ / 并发与设计模式）。
- **想尝鲜新语言**：`moonbit-100-days/`，两条入口任选（按天走 or 按主题查）。
- 同时推进两门语言时，先看 `00-学习计划/Python与Rust并行学习计划.md` 里的时间块和冲突点清单。

## 使用方式

```bash
git clone https://github.com/Duckweed-yhb/100-days-code.git
cd 100-days-code/python-100-days   # 或 rust-100-days / java-100-days ...
```

建议节奏：工作日 1–1.5 小时/天，周末复盘 + 做小项目。每天读完一篇就动手敲，别只看。
大篇章（如 Python Day31/34-35/45）一篇不止一天，按两天拆。

## 仓库约定

1. **一门语言一个目录**，命名 `<语言>-100-days`。
2. 目录内部统一用「两位数字-中文阶段名」：`01-基础/`、`02-进阶/` …… `08-综合项目/`。
3. 主线之外的附加内容（旧课件、番外文章、活动资料）放该语言的 `99-附加资料/`，不混进编号阶段。
4. 跨语言的学习计划、排程、复盘放 `00-学习计划/`。
5. 大体积二进制（`.key`、`.pptx`、字体、编译产物）不入库，已在 `.gitignore` 中忽略。

## 版权与许可

- **原创部分**（根目录内容、`00-学习计划/`、`rust-100-days/`、`moonbit-100-days/`、`c-100-days/`、`cpp-100-days/`、`csharp-100-days/`、`go-100-days/`）以 **MIT** 发布，见 [`LICENSE`](./LICENSE)。
- **`python-100-days/`** 版权归原作者 **骆昊（jackfrued）** 所有，仅作个人学习整理；本仓库的 MIT 许可不覆盖该部分。
- **`java-100-days/`** 改编自第三方 B 站 Java 学习路线文案，视频与观点归原作者所有，详见 [`java-100-days/README.md`](./java-100-days/README.md)。

## 维护记录

- **2026-12-07 · 结构整理**
  - 删除 `python-100-days/公开课/`（Keynote、PPT、PDF 与 Java 编译产物，约 26 MB）与 Jupyter `.ipynb_checkpoints`；
  - 「番外篇」归档至 `python-100-days/99-附加资料/`，并修正正文中的相对链接；
  - 新增 `00-学习计划/`，收纳跨语言的并行学习计划；
  - 补齐 `moonbit-100-days/README.md`（此前缺顶层说明）；
  - 重写本 README，删除已不存在的 `OddsPulse` 条目；
  - 补全 `.gitignore`，覆盖 Java/Kotlin、C/C++、C#/.NET、Go、MoonBit 的构建产物与课件文件；
  - 用 `git filter-repo` 从提交历史中剔除上述大文件。
