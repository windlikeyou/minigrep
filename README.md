# minigrep

一个用 Rust 实现的简化版 `grep`：在文本文件中查找包含指定关键字的行并输出。

关键词：Rust / grep / CLI / 字符串搜索 / IGNORE_CASE

## 功能

- 从命令行读取 `query`（关键字）与 `file_path`（文件路径）
- 输出文件中所有包含关键字的行
- 支持环境变量 `IGNORE_CASE` 启用忽略大小写搜索

## 运行

```bash
cd minigrep
cargo run -- <query> <file_path>
```

示例（区分大小写）：

```bash
cargo run -- to poem.txt
```

示例（忽略大小写）：

```bash
$env:IGNORE_CASE=1
cargo run -- to poem.txt
```

## 项目结构

- [src/main.rs](file:///d:/workspace/rust-demo/minigrep/src/main.rs)：命令行入口，解析参数并调用库函数
- [src/lib.rs](file:///d:/workspace/rust-demo/minigrep/src/lib.rs)：核心逻辑（配置解析、文件读取、搜索、测试）

## 测试

```bash
cargo test
```

