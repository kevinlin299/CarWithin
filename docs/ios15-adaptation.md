# iOS 15.5 适配说明

日期：2026-12-03 · 基线：CarWithin 1.0.8（构建 20）· 分支：`ios15.5`

## 目标

上游最低支持 iOS 16.0；本分支把部署目标降到 **iOS 15.5**（arm64），用于在 iOS 15.5–15.x 设备上侧载运行。iOS 15 以下的系统仍未支持。

## 改动

- 部署目标：`Tools/generate_project.py`、`TDSCarKit.xcodeproj/project.pbxproj`、`Package.swift` 全部改为 15.5。重新生成工程不会把 16.0 写回去。
- 设置页的版本记录 / 版本详情：`NavigationStack` 在 iOS 16 才提供，改为 `NavigationView` + `.navigationViewStyle(.stack)`。
- `NavigationLink { destination } label:` 为 iOS 16 写法，改为 `NavigationLink(destination:)`。
- `.toolbar { ... }` 与 `ScrollView { ... }` 在新 SDK 下对 iOS 15 部署目标会同时看到新旧两个重载而报 ambiguous；改为显式参数（`ScrollView(.vertical, showsIndicators:)`）和传具体的 `ToolbarContent` 值（`CloseToolbarItem`）。
- 画中画：`AVPictureInPictureController.invalidatePlaybackState()` 仅 iOS 16+，调用点加 `#available(iOS 16.0, *)`；iOS 15 跳过（iOS 15 没有缓存播放区间的问题）。
- 屏幕方向：`setNeedsUpdateOfSupportedInterfaceOrientations()` 与 `requestGeometryUpdate` 为 iOS 16+，iOS 15 回退到 `attemptRotationToDeviceOrientation()`。
- 仪表扫码：`DataScannerViewController` 为 iOS 16+，新增 `LegacyInstrumentQRScannerViewController`，用 `AVCaptureMetadataOutput` 扫 QR；设置项按系统版本选择实现。iOS 16+ 行为不变。
- 文档：README、Source Build 的最低系统要求同步为 15.5。
- 新增 `.github/workflows/ios15-build.yml`：在本分支 push 时用 macOS runner 生成工程并做无签名 Release 构建，作为编译级回归。

## 未验证

- 本机 CarPlay（`CoreAccessories` 私有接口）在 iOS 15.x 上的实际行为需真机验证；构建通过不代表可连。
- 画中画、后台保活、声音路由、AirPlay、各车型仪表在实际 iOS 15.5 设备上的表现仍需对应硬件测试。
- iOS 15 下 `AVCaptureMetadataOutput` 扫码尚未实机验证。

## 构建

```sh
python3 Tools/generate_project.py
xcodebuild -project TDSCarKit.xcodeproj -scheme TDSCarKit \
  -configuration Release -sdk iphoneos CODE_SIGNING_ALLOWED=NO \
  -derivedDataPath build/source
```

## 构建验证与安装包

`.github/workflows/ios15-build.yml` 在 `ios15.5` 分支推送时运行：生成工程、`xcodebuild archive`（无签名）、打包未签名 IPA 并作为 artifact 上传。runner 用 `macos-15-intel`；arm64 的 `macos-15` 池曾长时间排队后被取消。

2026-12-03 该流程通过（run 47072949279）：`ARCHIVE SUCCEEDED`，IPA 内 `MinimumOSVersion = 15.5`，`CFBundleShortVersionString = 1.0.8`，`CFBundleVersion = 20`，约 3.8 MB。下载位置：仓库 Actions → 该次运行 → Artifacts → `CarWithin-ios15.5-unsigned-ipa`，下载后解压得到 `CarWithin-ios15.5-unsigned.ipa`，再用自己的签名侧载。
