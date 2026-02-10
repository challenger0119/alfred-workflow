# qrcode Workflow

[English](#english) | [中文](#中文)

## English

An Alfred workflow for generating and decoding QR codes.

### Usage

Open `QRCode.alfredworkflow` directly to import it into Alfred.

### Customize

- Modify `qrcode.swift`, then rebuild the `qrcode` binary.
- In Alfred, locate the workflow directory in Finder and replace the `qrcode` executable.

#### Rebuild Example

```bash
swiftc qrcode.swift -o qrcode
```

#### CLI Reference

```bash
./qrcode encode "https://example.com"
./qrcode decode "/path/to/qrcode.png"
```

When running `encode`, the program writes `qrcode.png` to the current directory.

---

## 中文

这是一个用于生成与解析二维码的 Alfred 工作流。

### 使用

直接打开 `QRCode.alfredworkflow`，即可导入到 Alfred。

### 自定义

- 修改 `qrcode.swift` 后，重新编译 `qrcode` 二进制文件。
- 在 Alfred 中找到该工作流目录（Finder 打开），替换其中的 `qrcode` 可执行文件。

#### 重新编译示例

```bash
swiftc qrcode.swift -o qrcode
```

#### 命令行参考

```bash
./qrcode encode "https://example.com"
./qrcode decode "/path/to/qrcode.png"
```

执行 `encode` 时，程序会在当前目录输出 `qrcode.png`。
