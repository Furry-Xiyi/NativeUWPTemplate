# Legacy UWP SettingsControls

This source package contains the locally adapted SettingsCard from CommunityToolkit 8.2.251219. It compiles C# and XAML into the consuming classic UWP project and does not install the official WinUI 2.8-based package.

- Use `using:CommunityToolkit.WinUI.Controls` in your XAML.
- Merge `ms-appx:///Themes/ToggleSwitchStyles.xaml` in App.xaml after WinUI's XamlControlsResources.
- Requires the classic UWP XAML compiler and C# 10 or later. Tested configuration: WinUI `2.7.4-prerelease.221117002`, Windows SDK 26100, and a 16299 minimum target.
- To regenerate the package, run `dotnet pack SettingsControls.Package.csproj` from this directory. Bump the NuSpec version when changing a package already restored by consumers.