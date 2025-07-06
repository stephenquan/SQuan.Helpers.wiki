## AppThemeBinding

### AppThemeBinding.Create(light, dark) method

The `AppThemeBinding.Create` helps configure theme-aware behavior for your bindable properties in C# by setting the light and dark parameters, where light and dark may be either parameters or binding to parameters.

```c#
HelloLbl.SetBinding(Label.TextColorProperty, AppThemeBinding.Create(Colors.Black, Colors.White));
HelloLbl.SetBinding(Label.BackgroundColorProperty, AppTHemeBinding.Create(Colors.White, Colors.Black));
```

### AppThemeExtension

The `AppThemeExtension` is a XAML markup extension where one can define the app theme in XAML. This is a generalized version of the built-in .NET MAUI AppThemeBinding markup extension, where the Light and Dark properties can either be scalar values or a binding.

```xaml
<Label TextColor="{sqhm:AppTheme Light=Black, Dark=White)"
       BackgroudnColor="{sqhm:AppTheme Light=White, Dark=Black)" />
```

## AppThemeManager

### AppThemeManager.Current

The `AppThemeManager.Current` returns an observable instance of the `AppThemeManager` where one can react to property change events for `RequestedTheme` and `UseAppTheme`.

### AppThemeManager.Current.RequestedTheme

The `AppThemeManager.Current.RequestedTheme` to either `AppTheme.Light` or `AppTheme.Dark` and informs us whether the application is in light or dark mode. This property is read-only.

### AppThemeManager.Current.UserAppTheme

The `AppThemeManager.Current.UserAppTheme` can be set to either `AppTheme.Light`, `AppTheme.Dark`, or `AppTheme.Unspecified`. Setting it to the first two values will put the application in light or dark mode respectively. Setting it to `AppTheme.Unspecified` will mean that the application will follow the operating system.
