# VisionHub Private Releases

本仓库为 **VisionHub**（`cn.visionx.hub`）专用私有发版仓库，**仅存放签名 APK、更新清单 `latest.json` 与 `SHA256SUMS.txt`**，不包含任何源代码或账号数据。

- 最新版本清单：`latest.json`
- 应用内自动更新：通过单仓库只读 Fine-grained PAT 访问 GitHub Releases API 拉取并校验 SHA-256 与签名证书。
