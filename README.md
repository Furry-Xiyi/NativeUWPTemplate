# NativeUWP模板

传统 UWP（C# / Windows Runtime）空白模板，保留原有主页、导航、设置和本地化资源。背景固定为亚克力。

- 直接用 Visual Studio 打开 `NativeUWPTemplate.slnx`，需要安装 UWP 构建工具和 Windows SDK 10.0.26100.0。
- 最低目标为 Windows 10 1709（10.0.16299.0）；WinUI 2 固定为 `2.7.4-prerelease.221117002`。
- SettingsCard 通过本地 NuGet FurryXiyi.Uwp.Controls.SettingsControls.Legacy 恢复，无需安装官方 WinUI 2.8 版。包位于 LocalNuGet，源码和重新打包方法见 PackageSources/SettingsControls。
- 直接由 `NativeUWPTemplate` 项目生成 APPX，不使用单独的 Packaging Project。默认不签名；分发前请在打包向导选择与清单 Publisher 匹配的证书。
