# PDF-signer-download

PDF签名工具 安装包下载（公开仓）

## 最新版本：v1.9.12（2026-12-30）

下载地址：https://github.com/pojianhuaidao/PDF-signer-download/releases/latest

| 文件 | 大小 | SHA-256 |
| --- | --- | --- |
| PDFSignerSetup_v1.9.12.exe | 4,554,094 字节 | 64884EFD43D23CE310CA34937B8DAE3E68455CB47AF666B3F630CB5861CE032C |

### 本版要点

- 正式版改用 UCRT64 静态单文件构建，主程序不再依赖 libwinpthread-1.dll，安装后无需随包运行库 DLL。
- 功能与 v1.9.11 一致：Windows 内置 OCR 双级识别（文字层优先、图像识别兜底）、矢量导出 WMF/DXF、OCR 结果导出 DOC/EXCEL、符号与印章缩放。
- 安装包体积较 v1.9.11 略减，减少部分即不再包含的 libwinpthread-1.dll。

### 运行要求

- Windows 10 及以上（UCRT 运行库系统内置）；Windows 7/8 需安装 UCRT 更新。
- Windows 内置 OCR 需对应系统语言包，未安装时程序会提示原因。

### 说明

- 本仓只放安装包，源码不公开。
- 程序内「检查更新」读取本仓 releases/latest。
