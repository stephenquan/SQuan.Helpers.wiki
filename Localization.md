#### Introduction

This WIKI describes how to translate your .NET MAUI application in multiple languages.

#### Getting started - Create resource files

For your .NET MAUI project create the neutral resource file in the format `<FullTypeName>.resx` (e.g. AppStrings.resx).

| Resource Name          | Localized String                      |
| ---------------------- | ------------------------------------- |
| LABEL_HELLO_WORLD      | Hello, World!                         |
| LABEL_WELCOME          | Welcome to .NET Multi-platform App UI |
| BUTTON_CLICK_ME        | Click me                              |
| BUTTON_CLICKED_1_TIME  | Clicked 1 time!                       |
| BUTTON_CLICKED_N_TIMES | Clicked {0} times!                    |

The for each language, create localized resource files in the format `<FullTypeName><.Locale>.resx` (e.g. to add translations for French, German and Chinese, you will need to create AppStrings.fr.resx, AppStrings.de.resx and AppStrings.zh.resx respectively). In Visual Studio, this is a manual process, which means, you will need to supply the translation strings for each locale you wish to support. There are some tools such as ResXManager that can automated this process using 3rd-party APIs some of which may require an API key to access.

#### Add SQuan.Helpers.Localization NuGet package

To use the NuGet Package Manager to install the SQuan.Helpers.Localization package in Visual Studio, follow these steps:

 1. Select Project > Manage NuGet Packages
 2. On the NuGet Package Manager page, next to Package source, select nuget.org
 3. Go to the Browse tab and search for SQuan.Helpers.Localization. In the list, select SQuan.Helpers.Localization, and then select Install.

#### Configure the LocalizationManager's LocalizationProvider

LocalizationManager will need you to set the LocalizationProvider to perform string lookups. You can do this by using your ResourceManager's GetString function, for example:

```c#
LocalizationManager.Current.LocalizationProvider
    = AppStrings.ResourceManager.GetString;
```

* Since: As of SQuan.Helpers.Localization 10.0.102

#### Including the XAML namespace

In order to use localization in XAML the following `xmlns` needs to be added into your page or view:

### Localize markup extension properties

The following bindable properties are implemented in the `Localize` markup extension:

| Name          | Description                          |
| ------------- | ------------------------------------ |
| Key (default) | The name of the string resource      |
| X0            | Value for `{0}` in the format string |
| X1            | Value for `{1}` in the format string |
| X2            | Value for `{2}` in the format string |
| X3            | Value for `{3}` in the format string |
| X4            | Value for `{4}` in the format string |
| X5            | Value for `{5}` in the format string |
| X6            | Value for `{6}` in the format string |
| X7            | Value for `{7}` in the format string |
| X8            | Value for `{8}` in the format string |
| X9            | Value for `{9}` in the format string |

The `Localize` markup extension can be used in 
```xaml
xmlns:i18n="clr-namespace:SQuan.Helpers.Maui.Localization;assembly=SQuan.Helpers.Maui.Localization"
```

#### Using the Localize markup extension

The `Localize` markup extension can be used as follows in XAML:

```xaml
<ContentPage xmlns:i18n="clr-namespace:SQuan.Helpers.Maui.Localization;assembly=SQuan.Helpers.Maui.Localization">
    <ScrollView>
        <VerticalStackLayout>
           <Label Text="{i18n:Localize LABEL_HELLO_WORLD}" />
           <Label Text="{i18n:LocalizeLABEL_WELCOME}" />
           <Button x:Name="CounterBtn" Text="{i18n:Localize BUTTON_CLICK_ME}" />
        </VerticalStackLayout>
    </ScrollView>
</ContentPage>
```

#### Localize Fluent C# extension method

The Localize is provided as a BindableObject extension method. There are numerous overloads available.

| Name                                      | Description                               |
| ----------------------------------------- | ----------------------------------------- |
| Localize(String, Object[])                | Translate using a string key              |
| Localize(BindingBase, Object[])           | Translate using a binding to a string key |
| Localize(LocalizationProvider, Object[])  | Translate using a localization provider   |

#### Using the extension method

Use `Localize` to create a culture-aware binding to a string resource:

```c#
// Localize using the string key.
CounterBtn.Localize(
    Button.TextProperty,
    "BUTTON_CLICKED_N_TIMES",
    Count);

// Localize using a binding to a string key (useful for collections).
CounterBtn.Localize(
    Button.TextProperty,
    new Binding(".", source: "BUTTON_CLICKED_N_TIMES"),
    Count);

// Localize using a localization provider function.
CounterBtn.Localize(
    Button.TextProperty,
    _ => AppStrings.BUTTON_CLICKED_N_TIMES,
    Count);
```

#### Runtime culture switching

`CultureUICulture` is exposed as an observable wrapper that raises property changed notifications. As a result, updating the value automatically triggers localization updates throughout the application.

```c#
LocalizationManager.Current.CurrentUICulture = new CultureInfo("fr-FR"); // switch to French
```

#### Bindable arguments

If a localized resource has arguments, e.g. "Button clicked {0} times", the arguments may be supplied as bindings to the Localize extension method rather than scalar values. For example:

```c#
CounterBtn.Localize(
    Button.TextProperty,
    _ => AppStrings.BUTTON_CLICKED_N_TIMES,
    BindingBase.Create(static (MainPage p) => p.Count));

Likewise, arguments can be provided through bindings as parameters to the Translate XAML markup extension using X0 or X1, e.g.

```xaml
<Button x:Name="CounterBtn"
        Text="{i18n:Translate BUTTON_CLICKED_N_TIMES,
                              X0={Binding Count}}" />
```

#### LocalizeBindingBase.Create

LocalizeBindingBase.Create can also be used to create culture-aware bindings.

```c#
CounterBtn.SetBinding(
    Button.TextProperty,
    LocalizeBindingBase.Create(
        _ => AppStrings.BUTTON_CLICKED_N_TIMES,
        BindingBase.Create(static (MainPage p) => p.Count)));
```

While this approach is more verbose than the Fluent C# Localize extension method, `LocalizeBindingBase.Create` is provided to support MultiBinding scenarios that require a BindingBase instance and therefore cannot be implemented using the Fluent C# Translate extension.

#### Localize non-string types

The localization APIs are not limited to strings. Any bindable property can react to culture changes, enabling scenarios such as automatically switching FlowDirection or mirroring directional images for right-to-left languages.

```c#
// Right-to-left aware
this.Localize(
   FlowDirectionProperty,
   uiCulture => uiCulture?.TextInfo.IsRightToLeft == true
      ? FlowDirection.RightToLeft
      : FlowDirection.LeftToRight);

// Horizontal mirror
DotNetBot.Localize(
    Image.ScaleXProperty,
    uiCulture => uiCulture?.TextInfo.IsRightToLeft == true ? 1 : -1);
```

#### Localize collections

If a collection contains localization keys (for example, `"CHOICE_YES"`, `"CHOICE_NO"`, and `"CHOICE_MAYBE"`), the Translate markup extension can bind to each key and automatically resolve the corresponding localized value:

```xaml
<CollectionView ItemsSource="{Binding Choices}">
    <CollectionView.ItemTemplate>
        <DataTemplate>
            <Button Text="{i18n:Localize Key={Binding .}}" />
        </DataTemplate>
    </CollectionView.ItemTemplate>
</CollectionView>
```

```c#
public List<string> Choices { get; } = [ "CHOICE_YES", "CHOICE_NO", "CHOICE_MAYBE" ];
```

#### Complex LocalizationProvider

`LocalizationManager.Current.LocalizationProvider` abstracts ResourceManager string lookups, allowing applications to source translations from one or more RESX files, custom resource managers, or third-party localization engines.

```c#
LocalizationManager.Current.LocalizationProvider = (key, uiCulture) =>
{
    foreach (var localizer in new Func<string, CultureInfo, string?>[]
    {
        AppStrings.ResourceManager.GetString,
        MoreStrings.ResourceManager.GetString,
        (key, culture) => JsonDictionary.TryGetValue(key + "-" + culture.Name, out var value) ? value : null,
        (key, culture) => JsonDictionary.TryGetValue(key, out var value2) ? value2 : null,
    })
    {
        if (localizer(key, uiCulture) is { Length: > 0 } value)
        {
            return value;
        }
    }
    return null;
};
```

#### References

 - https://learn.microsoft.com/en-us/dotnet/core/extensions/localization
 - https://marketplace.visualstudio.com/items?itemName=TomEnglert.ResXManager