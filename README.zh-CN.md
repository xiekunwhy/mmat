# mmat 使用与发布说明

[English](README.en.md)

`mmat` 是一个 Rust 编写的全基因组比对与序列定位工具。本 fork 增加了 FastGA 1.5.1 兼容、FastGA 1.2 兼容模式、软屏蔽、PAF `cs:Z:` 输出，以及覆盖完整比对流程的确定性多线程实现。

## AI 辅助声明

本次修改由 AI 辅助完成，使用的 AI 工具和模型为：

- **Gemini 4 Carbon，最高思考等级**。
- **Kimi K3.1 Pro，max 思考等级**。

## 安装

### Linux x86-64 静态可执行文件

从本 fork 的 [Releases 页面](https://github.com/xiekunwhy/mmat/releases) 下载 `mmat-v0.3.0-x86_64-unknown-linux-gnu.tar.gz`，然后运行：

```sh
tar -xzf mmat-v0.3.0-x86_64-unknown-linux-gnu.tar.gz
./mmat --version
./mmat align --help
```

发布程序为静态链接，目标 Linux x86-64 机器无需安装 Rust、Cargo 或 C/C++ 运行库。`SHA256SUMS.txt` 提供可执行文件和压缩包的 SHA-256 校验值。

### 从源码构建

需要 Rust 1.91 或更新版本：

```sh
cargo install --path .
# 或安装上游 crate：
cargo install mmat
```

x86-64 CPU 支持时使用 AVX2 快速路径；其他支持的 CPU 使用标量实现，输出保持一致。

## 命令

- `mmat search QUERIES GENOME`：使用 e-value 进行 BLAST 风格序列搜索，支持表格、SAM 和 CRAM。
- `mmat place QUERIES GENOME`：报告每条查询的最佳位置和其他候选位置。
- `mmat align GENOME_A [GENOME_B]`：按 FastGA 1.5.1 行为比对两个基因组，或一个基因组与自身，无需持久化索引文件。
- `mmat compat FastGA ARGS...`：通过 `mmat align` 执行 FastGA 风格命令行。
- `mmat index GENOME`：为 `search` 和 `place` 构建可复用索引。

Rust 库同时提供比对、搜索、定位、PAF、SAM 和 CRAM 的值接口。

## FastGA 兼容性

### FastGA 1.5.1 与 1.2 模式

默认使用 `FastgaVersion::V1_5`。需要复现 FastGA 1.2 行为时：

```sh
mmat align --fastga 1.2 A.fa B.fa
mmat compat FastGA --fastga=1.2 A.fa B.fa
```

FastGA 1.5.1 支持包括：

- 基于 `TMap` 的 `(12,8)` closed syncmer 选择。
- 保留所有采样 40-mer，将频次过滤延后到 adaptive seed merge。
- 更新双基因组和自比对 adaptive merge，包括 FastGA 随线程数变化的自比对 seed 计数。
- FastGA 1.5 的 `Sampled:`、seed 密度、截断的 `dv:f:`、PAF、PSL、CIGAR 和 trace 重建。
- 1.2 模式下保留旧 hash、索引阶段频次过滤、ring-buffer 行为及四舍五入的 `dv:f:`。

### 软屏蔽

- `-M` / `--soft-mask`：屏蔽 FASTA 小写区间内的 adaptive seeds。
- `--mask-query FILE` / `--mask-target FILE`：对查询或目标基因组应用一个或多个 `.bed`、`.bed.gz`、`.bed.bgz` 文件。
- 合并重叠或相邻区间，映射到 contig，并计算掩码前缀长度 `pbg`。
- 只过滤被掩码完全覆盖的 seed；频次统计在掩码过滤前完成。
- `mmat compat FastGA` 支持 `#`、`#mask.bed`、`-M` 和 `-L:<log>`。

不直接读取 `.1ano`，请使用标准 BED。隐式 FASTA 掩码和 BED 并集已与官方 FastGA 的预建掩码 GIX 结果核对一致。

### PAF、PSL、CIGAR 和 `cs:Z:`

```sh
mmat align -F paf A.fa B.fa
mmat align -F pafx A.fa B.fa
mmat align -F pafm A.fa B.fa
mmat align -F pafs A.fa B.fa
mmat align -F pafS A.fa B.fa
mmat align -F pafxs A.fa B.fa
mmat align -F psl A.fa B.fa
```

`cg:Z:` 保存 CIGAR，`cs:Z:` 保存短或长碱基差异字符串。支持反向链序列与坐标、PSL blocks 和 `-v` 计数。`--counts` 输出 FastGA 风格计数，`--counts=tsv` 输出表格。

以下功能仍明确不支持：对称 seeds `-S`、`.1aln`、`.1gdb`、`.gix`、`.1ano`，以及非默认的 `-l` / `-i`。

## 多线程与内存管理

本次更新覆盖完整比对流程：

- 并行不稳定排序，以及使用 `(key, original_index)` 的并行稳定排序。
- 动态索引扫描、并行条目解码，以及大分区的 12-mer prefix-panel 种子合并。
- 并行 bucket 读取、排序和 contig-pair 组织。
- 使用 `SplitPair` 沿独立 triple 边界拆分超大 contig pair 的 wave 任务。
- 对跨主对角线、未知缓冲区尾部等依赖前序状态的任务按 FastGA 原顺序重放。
- 每 contig 路径缓存、序列与工作缓冲区复用、有序 PAF 分块输出和更多临时 I/O 文件。
- 不同线程数下保持 PAF、PSL、CIGAR 和 `cs:Z:` 的确定性输出。

## 主要实现文件

| 文件 | 内容 |
|---|---|
| `src/par.rs` | 并行排序、稳定顺序和通用调度 |
| `src/align/index.rs` | TMap、索引布局、扫描和条目构建 |
| `src/align/seeds.rs` | FastGA 1.5/1.2 adaptive merge 和计数 |
| `src/align/mask.rs` | 隐式/BED 掩码、区间并集和 `pbg` |
| `src/align/mod.rs` | 全流程并行调度、内存预算和结果重放 |
| `src/align/hits.rs` | 大 pair 拆分、wave 任务和顺序收尾 |
| `src/align/wave.rs` | 线程局部越界状态和共享标记 |
| `src/align/realign.rs` | 每 contig 缓存和路径工作区复用 |
| `src/align/store.rs` | 可复用读取、临时文件和更大块 |
| `src/align/paf.rs` | FastGA `dv`、CIGAR、CS 和 PSL 输出 |
| `src/alignment.rs`、`src/paf.rs` | 长短 CS API 和 writer 支持 |
| `src/bin/mmat/*.rs` | 命令行、兼容参数和帮助文本 |
| `tests/align.rs` 与内部测试模块 | 版本、掩码、哈希和并行回归测试 |

## 验证记录

已在 WSL Linux、Rust 1.91 环境完成：

- `cargo test --all-features --locked`：**142 项通过，4 项忽略**。
- release 构建及 FastGA、并行排序专项测试通过。
- 官方 FastGA 1.5.1 对比：双基因组 8 种输出各 97 条、自比对 5 种输出各 501 条，排序后逐字节一致。
- 官方预建掩码 GIX 的 71 条结果一致；隐式+BED 并集的 51 条结果及计数一致。
- 在 1、2、4、8、16、32、64、128 线程下验证 PAF、PAFX+CS、PSL 输出一致。
- 构造含 428,976 个 seeds、25 个 hits 的大 pair，16 和 32 线程各重复 20 次均只有一种输出。
- `--memory 1M` 落盘、默认 LSF 线程数和无效临时目录路径均通过检查。

## 兼容边界

- FastGA 的 fresh-FASTA 软屏蔽受上游命令构造影响，可能与预建掩码索引行为不同。本实现直接应用隐式和 BED 掩码，并与官方预建掩码 GIX 的结果一致。
- 自比对 seed 计数按 FastGA 规则可随线程数变化；PAF/PSL 内容保持确定。
- 历史性能数据不是本版在 FastGA 1.5.1 下的新基准。发布性能结论前，建议运行真实大型基因组回归并测量各阶段耗时、峰值内存和并行加速比。

## 许可证

MIT（`LICENSE`）；`mmat align` 中移植自 FastGA 的部分保留其 BSD 风格许可证（`LICENSE-FastGA`）。
