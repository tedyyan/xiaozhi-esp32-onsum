# OnSum Robot V1

OnSum's custom firmware profile for the Spotpear ESP32-S3 1.28-inch Box hardware.

## Hardware baseline

- ESP32-S3 N16R8 (16 MB flash, 8 MB PSRAM)
- 240x240 GC9A01 round LCD
- CST816D touch controller
- ES8311 audio codec
- Pin mapping is intentionally identical to `spotpear/sp-esp32-s3-1.28-box`

## Why this is a distinct board

The unique `onsum-robot-v1` identity prevents stock Spotpear OTA artifacts from replacing OnSum firmware. Do not change the upstream Spotpear board to add OnSum features.

## Initial custom MCP tool

- `self.robot.get_profile` - returns the immutable OnSum hardware/firmware profile.

Actuator tools will be added only after the robot servo/controller wiring and safe motion limits are documented.

## Build

```bash
python3 scripts/build.py onsum/onsum-robot-v1 \
  --name onsum-robot-v1 \
  --language zh-CN \
  --wake-word nihaoxiaozhi
```

The merged image is written to `build/merged-binary.bin`.
