# qrcode Workflow

An Alfred workflow for generating and decoding QR codes.

## Usage

Open `QRCode.alfredworkflow` directly to import it into Alfred.

## Customize

- Modify `qrcode.swift`, then rebuild the `qrcode` binary.
- In Alfred, locate the workflow file location in Finder and replace the `qrcode` executable.

### Rebuild Example

```bash
swiftc qrcode.swift -o qrcode
```

### CLI Reference

```bash
./qrcode encode "https://example.com"
./qrcode decode "/path/to/qrcode.png"
```

When running `encode`, the program writes `qrcode.png` to the current directory.
