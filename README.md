# remono3 Web Firmware Installer (bundle)
このフォルダをそのまま静的ホスティング（GitHub Pages等）に置くと、ブラウザから初回ファーム書き込みができます。
## 使い方（最短）
1. `index.html` と `manifest.json` と `.bin` を同じフォルダで公開
2. PCのChrome/Edgeで `index.html` を開く
3. USBでremono(ESP32-S3)を接続 → Installボタン → CONNECT

## 重要
- iOS/iPadOSのSafariはWeb Serial非対応のため、この方式は基本PC向けです。
- もしOTA用パーティションで `boot_app0.bin` が必要なら、`manifest_with_boot_app0.json` を使い、`boot_app0.bin` を追加してください（オフセット 0xE000）。

## Checksums (SHA-256)
- remono3_controller.ino.bin: `9f829aeed99d110df7f0ae1d141ce4b84f7ed61e1a595f3918352ca624ea658f`
- remono3_controller.ino.bootloader.bin: `1776e4dd896a69d0a5c2e79957b0e2a88aa4129b1381d6478683515a1f6af343`
- remono3_controller.ino.partitions.bin: `148b959cbff1c38aa8e1d5c0ba9d612c54997b945e56a63f41223eef650653a1`
