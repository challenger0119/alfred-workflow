# alfred-workflow

[English](#english) | [中文](#中文)

## English

A collection of Alfred workflows.

| Workflow | Description                  |
| -------- | ---------------------------- |
| qrcode   | Generate and decode QR codes |

### Workflow Overview

```plantuml
@startuml
skinparam dpi 150

actor User
rectangle Alfred
component "qrcode binary" as QR
file "qrcode.png" as PNG
collections "decoded text" as TXT

User --> Alfred : Trigger workflow with input
Alfred --> QR : encode <text>\nor decode <image path>
QR --> PNG : Generate QR image
QR --> TXT : Print decoded message
Alfred --> User : Return result

@enduml
```

### Included Workflow

#### qrcode

An Alfred workflow for generating and decoding QR codes.

See [qrcode/README.md](qrcode/README.md) for usage and customization details.

---

## 中文

这是一个 Alfred 工作流集合。

| 工作流 | 说明             |
| ------ | ---------------- |
| qrcode | 生成/解析二维码 |

### 工作流概览

```plantuml
@startuml
skinparam dpi 150

actor User
rectangle Alfred
component "qrcode binary" as QR
file "qrcode.png" as PNG
collections "decoded text" as TXT

User --> Alfred : 触发工作流并输入参数
Alfred --> QR : encode <文本>\nor decode <图片路径>
QR --> PNG : 生成二维码图片
QR --> TXT : 输出解析后的文本
Alfred --> User : 返回结果

@enduml
```

### 已包含工作流

#### qrcode

用于生成和解析二维码的 Alfred 工作流。

详细用法与自定义方式请参考 [qrcode/README.md](qrcode/README.md)。
