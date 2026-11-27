# LX Music iPad Edition (Unofficial)

基于 [lyswhut/lx-music-mobile](https://github.com/lyswhut/lx-music-mobile) 与 [fansa92/lx-music-mobile](https://github.com/fansa92/lx-music-mobile)（`ios-adaptation` 分支）构建的 **LX Music（洛雪音乐）iPad / iOS 专属开源编译版**。

> 本仓库完全开源透明，**不包含任何内置音源、私人数据、Apple ID 或签名证书**，严格保留上游 **Apache-2.0** 协议与版权声明。

---

## 上游来源与致谢

- 官方移动端核心：[lyswhut/lx-music-mobile](https://github.com/lyswhut/lx-music-mobile)（Apache-2.0）
- 社区 iOS 移植底座：[fansa92/lx-music-mobile](https://github.com/fansa92/lx-music-mobile)（`ios-adaptation` 分支，延续社区贡献者的 iOS 适配工作）

## iPad 专属优化与安全清理

在保持上游源码干净的前提下，本仓库针对 iPadOS 大屏与安全隐私做了 6 项定点增强：

1. **原生 iPad 全屏解锁**：在 `LxMusicMobile` 主 Target 的 Debug / Release 配置中加入 `TARGETED_DEVICE_FAMILY = "1,2"`，告别 iPhone 缩放拉伸模式。
2. **四方向旋转、分屏与隐私清理**：在 `Info.plist` 中配置 `UISupportedInterfaceOrientations~ipad` 四方向支持及 `UIRequiresFullScreen = false`（支持分屏 Split View / Slide Over / 台前调度 Stage Manager），保留后台音频播放与文件共享，并移除未使用的 `NSLocationWhenInUseUsageDescription`。
3. **iPad 侧边栏与双栏大屏布局**：优化 `isHorizontalMode(width, height)` 判定为 `width >= 700 || width / height > 1.2`，使 iPad 竖屏与宽分屏同样呈现清晰的侧边栏与双栏播放页，不影响手机端排版。
4. **平板控件与字号缩放上限**：在 `src/utils/pixelRatio.ts` 中为 iPad 限制缩放倍率上限（`1.12x`），避免控件与字体在平板屏幕上过度放大。
5. **音频焦点与混音适配**：将设置项 `player.isHandleAudioFocus` 映射至 iOS `AVAudioSession`（TrackPlayer 与原生 FLAC 流播放器同步生效）——默认开启时独占焦点（不附加 `MixWithOthers`），确保锁屏 `MPNowPlayingInfoCenter` 播控与 AirPlay 2 正常工作；仅在用户主动关闭后才启用 `MixWithOthers` 混音。
6. **iPad 文件选择器与安全外接键盘快捷键**：
   - `FilePickerModule` 在 iPad 上使用 `UIModalPresentationFormSheet` 表单弹窗并配置安全的 `popoverPresentationController` 锚点。
   - 支持外接键盘 **空格键**（播放/暂停）、**Cmd + →**（下一曲）、**Cmd + ←**（上一曲），并内置焦点检测：当任意 `UITextField` / `UITextView` / `UITextInput` 输入框处于激活态时自动放行，绝不干扰搜索或设置输入。

## 云端自动编译（GitHub Actions）

本仓库通过 [`.github/workflows/build-ipad-ipa.yml`](.github/workflows/build-ipad-ipa.yml) 在免费 GitHub Actions `macos-15` 环境自动编译未签名 arm64 `.ipa`：

- 触发方式：推送 `v*` 标签或手动执行 `workflow_dispatch`。
- 自动校验：解压生成的 `.ipa` 并严格断言 `UIDeviceFamily` 含 `1` 与 `2`、`UIRequiresFullScreen == false`、无定位权限键、**0 个 `.appex`**、**0 个 `_CodeSignature`**、**0 个 `embedded.mobileprovision`**，输出字节大小与 SHA-256 并自动发布至 GitHub Releases。
- 安装方式：配合 SideStore / AltStore / TrollStore 安装未签名 `.ipa`（详见个人自签指南）。

---

## 开源协议与免责声明

本项目遵循上游 [Apache License 2.0](LICENSE) 协议，并同样受原项目 `README` 中的数据来源、版权保护与非商业使用补充协议约束：

- 本软件本身不内置或提供任何音频版权资源；在线音源完全由用户自行导入管理，请支持正版音乐。
- 请勿在违反当地法律法规的情况下使用本项目。
