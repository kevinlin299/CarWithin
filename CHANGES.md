# 改动说明（Fork Changes）

本仓库是 [xmz28/CarWithin](https://github.com/xmz28/CarWithin) 的 fork，由 kevinlin299 维护，**非官方版本**。按 AGPL-3.0 的要求，本文件记录本 fork 相对上游的全部改动；后续每次改动都会在此追加。

## 2026-12-04：最低系统降至 iOS 15.5

- `TDSCarKit.xcodeproj/project.pbxproj`：App 目标的 `IPHONEOS_DEPLOYMENT_TARGET` 由 `16.0` 改为 `15.5`（Debug、Release 各一处）。
- `Package.swift`：平台声明由 `.iOS(.v16)` 改为 `.iOS(.v15)`，与工程部署目标保持一致。
- `README.md`：在顶部增加 Fork 说明，更新平台徽章与最低安装目标的表述；上游原文、下载链接与署名保持不变。
- 除上述部署目标与文档外，**未改动上游任何功能代码**。

实测记录（维护者验证）：iPhone 13 / iOS 15.5 / Dopamine 越狱环境下，经 TrollStore 安装可正常启动并运行 CarPlay。其他 iOS 15.x 版本与自签安装方式未逐一验证，请勿据此推断全部旧系统均可用。

## 许可与对应源码

- 本 fork 与上游一致，按 **AGPL-3.0-only** 分发；`LICENSE`、`THIRD_PARTY_NOTICES.txt` 及源码中的版权声明完整保留。
- 本仓库即为所分发 IPA 的**对应源码**：分发哪个版本的安装包，对应源码就是本仓库同一提交。获取源码不收费、不设门槛。
- 本 fork 不对软件本身设置激活码或其他限制措施；维护者收费提供的仅为一对一安装调试等**服务**，软件本身免费。

## 关于上游的赞赏入口

上游 README 与 App「关于 → 赞赏与支持」中的支付宝/微信收款码为**上游作者 xmz28** 的赞赏入口，与本 fork 维护者无关；本 fork 不通过该入口收款。如需支持原作者，请按上游 README 的说明操作。
