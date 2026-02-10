# alfred-workflow

A collection of Alfred workflows.

| Workflow | Description                  |
| -------- | ---------------------------- |
| qrcode   | Generate and decode QR codes |

## Workflow Overview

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

## Included Workflow

### qrcode

An Alfred workflow for generating and decoding QR codes.

See [qrcode/README.md](qrcode/README.md) for usage and customization details.
