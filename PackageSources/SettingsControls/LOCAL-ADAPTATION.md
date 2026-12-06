Local source adaptation of CommunityToolkit.Uwp.Controls.SettingsControls 8.2.251219.

The SettingsCard implementation and its source dependencies are compiled into NativeUWPTemplate instead of using the prebuilt NuGet assembly. The project targets UAP, keeps its Windows minimum at 10.0.16299.0, and remains pinned to Microsoft.UI.Xaml 2.7.4-prerelease.221117002. The package's prebuilt UAP assembly requires WinUI 2.8.7 and is not referenced.

The adapted card template carries the package's Fluent card fill and stroke tokens locally and removes the modern toolkit state-trigger dependencies. The SettingsPage continues to use the existing WinUI Expander. Upstream MIT notices are retained in the source files; see LICENSE.md.

The template uses a fixed card radius so its XAML does not depend on Control.CornerRadius (1809 or later).
