<p align="center">
  <img src="assets/banner.svg" alt="leafcut：离线 PDF 工具箱。合并、拆分、旋转、压缩，不上传任何内容。" width="820">
</p>

<h3 align="center">你的 PDF，从不离开你的电脑。</h3>

<p align="center">
  用小巧的桌面应用或命令行合并、拆分、旋转和压缩 PDF：不上传、不注册账号、不联网。
</p>

<p align="center">
  <a href="https://github.com/hytztrk-ux/leafcut/actions/workflows/ci.yml"><img src="https://github.com/hytztrk-ux/leafcut/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="MIT license"></a>
  <img src="https://img.shields.io/badge/rust-1.88%2B-orange.svg" alt="Rust 1.88+">
  <img src="https://img.shields.io/badge/platforms-Linux%20%7C%20macOS%20%7C%20Windows-lightgrey.svg" alt="Linux, macOS, Windows">
</p>

<p align="center">
  <a href="README.md">English</a> · <a href="README.tr.md">Türkçe</a> · <b>简体中文</b>
</p>

> 本文为英文 README 的翻译。如有出入，以[英文版](README.md)为准。

---

<!-- GIF: 8-10 s screen capture (drop three PDFs, press Merge, result) goes here -->
<p align="center">
  <img src="assets/gui-merge.png" alt="合并后列表中有三个 PDF 的 leafcut-gui" width="760">
</p>

## 为什么选 leafcut？

- **文件始终留在你的机器上。** 本仓库中没有任何网络代码，什么都不会被上传。
- **一个可执行文件。** 不需要运行时、浏览器或服务器，也不依赖 C 库、Ghostscript 或 pdfium。
- **两个前端，一个核心。** `leafcut` 命令行工具和 `leafcut-gui` 桌面应用都只是同一个库之上的薄薄一层。
- **输入文件是安全的。** 除非你明确要求，输入文件永远不会被覆盖；输出先写入临时文件再重命名，所以程序崩溃也不会留下写了一半的 PDF。

## 快速试用

需要 Rust 1.88 或更高版本。

```sh
git clone https://github.com/hytztrk-ux/leafcut
cd leafcut
cargo build --release

./target/release/leafcut merge a.pdf b.pdf -o both.pdf
./target/release/leafcut info both.pdf
./target/release/leafcut-gui both.pdf
```

在 Linux 上编译图形界面需要常见的 X11/Wayland 和 OpenGL 开发头文件，软件包列表见 [CONTRIBUTING.md](CONTRIBUTING.md#development-setup)。只安装命令行工具：`cargo install --path crates/leafcut-cli`。

Linux、macOS 和 Windows 的预编译二进制文件在 [Releases 页面](https://github.com/hytztrk-ux/leafcut/releases)。

## 功能

| 操作 | |
|------------|---|
| `merge`    | 按给定顺序把多个 PDF 合并成一个 |
| `split`    | 按页、按范围（`1-3,7,10-`）或每 N 页拆分成多个文件 |
| `extract` / `delete` | 把选中的页面按任意顺序写入新文件 / 删除页面 |
| `rotate`   | 把全部或选中的页面旋转 90、180 或 270 度 |
| `reorder`  | 重新排列页面，或倒序 |
| `compress` | 无损优化；效果差异很大（详见下方“局限”） |
| `info`     | 页数、页面尺寸、PDF 版本和元数据，以文本或 JSON 输出 |
| `meta`     | 设置或清除标题、作者、主题、关键词、创建程序、生成程序 |

桌面应用里有同样的操作。`leafcut` 是命令行工具，完整参考（含示例、页面范围语法和退出码）：[docs/cli.md](docs/cli.md)。`leafcut-gui` 是一个原生窗口（egui）：可以用按钮、拖放或命令行参数添加文件；选择操作；运行。处理在后台线程中进行。界面支持英文和土耳其文，跟随系统语言。已有的输出文件只有在使用 `--force`（或图形界面中的复选框）时才会被替换；只有使用 `--in-place` 时才会覆盖输入文件。

<p align="center">
  <img src="assets/cli-session.svg" alt="终端会话：leafcut merge、info、split 和 compress" width="720">
</p>

<p align="center"><sub>图片来自本仓库的发布版本，处理的是示例文件：<code>report.pdf</code> 写入时没有压缩数据流，所以缩小了 65%，而由三页 JPEG 图片组成的 <code>scan.pdf</code> 几乎没有变化，这种差距很常见（详见下方“局限”）。</sub></p>

---

<details>
<summary><b>工作原理</b></summary>
<br>

```mermaid
flowchart LR
    A[磁盘上的 PDF 文件] --> B[leafcut-core<br/>用 lopdf 在内存中解析]
    B --> C[页面操作<br/>合并、拆分、旋转……]
    C --> D[临时文件<br/>位于目标文件夹]
    D -->|重命名| E[输出 PDF]
    CLI[leafcut CLI] --> B
    GUI[leafcut-gui] --> B
```

所有 PDF 逻辑都在 `leafcut-core` 中，这是一个基于 [`lopdf`](https://crates.io/crates/lopdf) 的纯 Rust 库。命令行和图形界面只是它之上的薄薄一层。本仓库中没有任何网络代码，也不依赖 C 库、Ghostscript 或 pdfium。

</details>

<details>
<summary><b>与常见方案对比</b></summary>
<br>

| | leafcut | 自托管 PDF 网页应用 | 在线 PDF 网站 |
|---|---|---|---|
| 文件在哪里处理 | 你的机器 | 你自己运行的服务器 | 别人的服务器 |
| 需要什么 | 一个可执行文件 | 一台服务器或容器，再加浏览器 | 浏览器和上传 |
| 断网能用吗 | 能 | 仅当服务器在本地时 | 不能 |

</details>

<details>
<summary><b>局限</b></summary>
<br>

leafcut v0.1 有意保持小巧。它*不*做的事：

- **压缩是无损的，效果有限。** `compress` 会删除未被引用的对象，对未压缩存储的数据流进行 Flate 压缩，在体积更小时以最高级别重新压缩已有的 Flate 数据流，并把对象打包进压缩对象流（PDF 1.5）。它**不会**对图片降采样、重新编码或重新压缩，也不会对字体做子集化或删除字体。由写入未压缩或臃肿 PDF 的工具生成的文件可能缩小很多（上面的示例为 65%），而已经优化得很好或主要由扫描图片组成的 PDF 通常只缩小百分之几，甚至完全不变（示例扫描件为 0.4%）。leafcut 会报告处理前后的大小。
- **不支持加密（有密码保护）的 PDF。** 这类文件会被检测出来，并以清晰的错误（退出码 3）拒绝，而不是生成损坏的输出，即使它们不需要密码就能打开。
- **合并保留页面，不保留文档级附加内容。** 页面内容、资源、注释和页面内的链接都会保留。输入文件的书签（大纲）、交互式表单字段（AcroForm）、命名目标、结构树（标签 PDF）和文档元数据不会带入合并后的文件。
- **页面编辑与书签。** 执行 `delete`、`extract`、`split` 或 `reorder` 后，指向已删除页面的书签会失去目标，而不是指向错误的页面。
- **元数据。** `meta` 编辑的是文档信息字典。设置或清除元数据时，任何 XMP 元数据流都会被删除，以免阅读器继续显示过时的值。和所有 PDF 编辑器一样，任何修改都会使数字签名和 PDF/A 合规声明失效。
- **损坏的文件。** leafcut 依赖 lopdf 的解析器，它能修复许多损坏的文件，但不是全部。
- **内存。** 文档在内存中处理；非常大的文件（数百 MB）需要相当的内存。

</details>

<details>
<summary><b>安装与实测数据</b></summary>
<br>

按上面“快速试用”中的步骤从源码编译始终可行。

每个发布压缩包都包含两个程序：

- **Windows：** `leafcut-gui.exe` 打开窗口；`leafcut.exe` 是命令行工具。
- **macOS：** 二进制文件尚未签名。首次启动时右键选择*打开*，或运行 `xattr -d com.apple.quarantine leafcut leafcut-gui`。
- **Linux：** 图形界面需要 X11 或 Wayland 以及 OpenGL。文件对话框使用 XDG 桌面门户；没有门户时仍然可以把文件拖进窗口。

### 本版本实测

发布配置（thin LTO，已 strip），x86_64 Linux，rustc 1.97.0：

| | |
|---|---|
| `leafcut` 二进制文件 | 2.0 MiB（2,145,392 字节） |
| `leafcut-gui` 二进制文件 | 12.0 MiB（12,614,608 字节） |
| 峰值内存，`leafcut merge` 合并上面三个示例文件（16 页，37 KiB） | 13.5 MiB |
| 峰值内存，`leafcut compress scan.pdf`（242 KiB） | 13.6 MiB |

由于文档保存在内存中，内存占用随文档大小增长。

<p align="center">
  <img src="assets/gui-compress.png" alt="压缩 report.pdf 之后的 leafcut-gui" width="640">
</p>

</details>

<details>
<summary><b>作为库使用</b></summary>
<br>

```rust
use leafcut_core::{merge_files, PageRanges, Pdf, Rotation};

let mut merged = merge_files(&["a.pdf", "b.pdf"])?;
merged.save("merged.pdf")?;

let mut doc = Pdf::open("scan.pdf")?;
let pages = PageRanges::parse("1-3")?.resolve(doc.page_count())?;
doc.rotate(Some(&pages), Rotation::Cw90)?;
doc.save("scan-rotated.pdf")?;
```

```
crates/
  leafcut-core   库：全部 PDF 逻辑、类型化 API、测试
  leafcut-cli    `leafcut` 命令行工具（clap）
  leafcut-gui    `leafcut-gui` 桌面应用（egui/eframe、rfd）
```

</details>

<details>
<summary><b>路线图</b></summary>
<br>

后续版本的想法，欢迎贡献：

- 把页面渲染成图片（PNG/JPEG），在图形界面中显示页面缩略图
- 图片重新压缩和降采样，真正缩小扫描文档的体积
- OCR，让扫描的 PDF 可以搜索
- 用密码打开加密 PDF；添加和移除密码
- 合并时保留书签和表单字段
- 水印、页码、印章
- 图片转 PDF，PDF 转图片
- 签名的 macOS/Windows 二进制文件，以及包管理器发布（winget、Homebrew、Flatpak）

</details>

---

## 参与贡献与许可证

欢迎提交 bug 报告、想法和 pull request；请先阅读 [CONTRIBUTING.md](CONTRIBUTING.md)。Issue 和 pull request 可以用英文或土耳其文撰写，也欢迎使用中文。

[MIT](LICENSE) © leafcut 贡献者

---

<p align="center"><sub>由 <a href="https://nexnexus.com">NEXNEXUS</a> 开发和维护。</sub></p>
