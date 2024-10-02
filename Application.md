This page describes the main entry points for the library to set up the application and its properties.

# Application

The ``Application`` is the entry point into the execution flow of ImGui.Forms.<br>
There can only be one instance of ``Application`` in the lifetime scope of your .NET application.

## Usage

- Simply create a new instance of ``Application`` at the start of your .NET application
```
var application = new Application();
```
This instance can then be referred to globally by calling the singleton ``Application.Instance``.<br>

- Execute and render a form
```
application.Execute(form);
```
The form executed can be referred to globally by calling the property ``Application.Instance.MainForm``.

- Close and dispose the entire application, if you want to programmatically close the application on errors or user actions
```
Application.Instance.Exit();
```

# Form

The abstract class ``Form`` is the base for the form the application should render and contains the actual components, layouts, and window information.

By design, there is only ever one form per ``Application``.

Create your own class and derive from ``Form`` to execute it with the ``Application``.

```
class MainForm : Form
{
    public MainForm()
    {
        // Setup form and properties here
    }
}
```

## Properties

- ``Title``: The application title, normally shown at the top of the application window
- ``Size``: The absolute size of the form and the application window
- ``Width``: The absolute width of the form and the application window; Equivalent to ``Size.X``
- ``Height``: The absolute height of the form and the application window; Equivalent to ``Size.Y``
- ``AllowDragDrop``: Allows files to be dropped across the whole form and application window; See event ``DragDrop`` to react to this event
- ``Icon``: The application icon, normally shown at the top (left) of the application window and in the taskbar
- ``MenuBar``: The main menu bar, normally shown at the top of the application; Usually contains options like "File", "Edit", and "About"; See [MenuBar](https://github.com/FanTranslatorsInternational/ImGui.Forms/wiki/MenuBar)
- ``Content``: The content of the form to render; Contains an indefinitely nested structure of [Components](https://github.com/FanTranslatorsInternational/ImGui.Forms/wiki/Components) and [Layouts](https://github.com/FanTranslatorsInternational/ImGui.Forms/wiki/Layouts)
- ``Padding``: The space between the application window border and ``Content``
- ``DefaultFont``: The default font used throughout the rendering process, if not otherwise specified; See [Fonts](https://github.com/FanTranslatorsInternational/ImGui.Forms/wiki/Fonts) for a more thorough explanation of the font management

## Events

- ``DragDrop``: The event to handle application wide drag drop actions; Components on ``Content`` handle drag drop actions beforehand and may be ignored here
- ``Load``: The event called directly after the application window is shown; Can be ``async``
- ``Resized``: The event called on resizing the application window; Can be ``async``
- ``Closing``: The event called directly before closing the application window; Allows to cancel the closing operation

## Methods

- ``HasOpenModals``: Determines if any modals are currently open; May be important to control the responsiveness of custom components

# Localization

The framework natively supports localization via ``LocalizedString``s and the ``ILocalizer``.

## LocalizedString

Every text-based property is a ``LocalizedString``, which represents either a fixed text or a localization ID.<br>
``LocalizedString``s implicitly convert to ``string``. ``string``s implicitly convert to a ``LocalizedString`` representing a fixed text.

### Usage

To set a localized text to a component or property, that supports it:
```
// "Label.Caption1" => "This is a label."

var label = new Label(LocalizedString.FromId("Label.Caption1"));
```

To set a localized text with formattable arguments to a component or property, that supports it:
```
// "Label.Caption2" => "This is a label with number {0}."

var label = new Label(LocalizedString.FromId("Label.Caption2", () => 2));
```

To set a fixed text, meaning a text that won't get localized, to a component or property, that supports it:
```
var label1 = new Label(LocalizedString.FromText("This is also a label."));
// - or -
var label2 = new Label("This is also a label.");
```

### Properties

- ``IsEmpty``: Determines that the ``LocalizedString`` has no fixed text or localization information set.

### Methods

- ``ToString``: Resolves the localization ID and its optional arguments, returns the fixed text, or returns ``string.Empty`` otherwise; Equivalent to implicit conversion to ``string``
- ``Equals``: Determines that the representation of a localized or fixed text matches another

## ILocalizer

``LocalizedString``s are resolved by an ``ILocalizer``, which has to be passed to the constructor of ``Application``.<br>
If necessary, it can be referenced by calling ``Application.Instance.Localizer``.

The base class ``BaseLocalizer`` implements ``ILocalizer`` and only requires a deriving class to set some default properties and the intialization methods.

### Usage

A minimally implemented localizer:
```
class MyOwnLocalizer : BaseLocalizer
{
    protected override string DefaultLocale => "en";
    protected override string UndefinedValue => "<undefined>";

    protected override IList<LanguageInfo> InitializeLocalizations()
    {
        return new[] {
            new LanguageInfo("en", "English", new Dictionary<string, string> { ["Caption"] = "Show Text" }),
            new LanguageInfo("de", "Deutsch", new Dictionary<string, string> { ["Caption"] = "Zeige Text" }),
            // Continue with more languages
        }
    }

    protected override string InitializeLocale() => File.ReadAllText("stored_locale.txt");
    protected override void SetCurrentLocale(string locale) => File.WriteAllText("stored_locale.txt", locale);
}
```

To set a localizer for the application:
```
var localizer = new MyOwnLocalizer();
var applciation = new Application(localizer);
```

### Properties

- ``CurrentLocale``: Returns the currently selected locale to resolve ``LocalizedString``s with

### Methods

- ``GetLocales``: Returns a list of all loaded locales
- ``GetLanguageName``: Returns the natural name of a language by locale
- ``ChangeLocale``: Changes the current language by locale
- ``Localize``: Returns the localized string by current locale and localization ID

# Themes

Colors, styles, and themes are all managed by ``Style``.<br>
It offers direct access to the colors and styles of Dear ImGui.

Custom components should try to use those colors and styles to allow for seamless theme switching.

## Light & Dark Mode

With ``Style.Theme`` you get the current theme of the application.<br>
Currently, only light and dark mode can be selected. They each represent the equally named theme in Dear ImGui.

Change the theme at any point in the application lifetime with ``Style.ChangeTheme(Theme.Dark)`` or ``Style.ChangeTheme(Theme.Light)``.

## Colors

Colors use the ``Color`` struct from ImageSharp.

They are global default colors and can be changed in local scopes, like specific components, by using ``ImGuiNET.imGui.PushStyleColor`` and ``ImGuiNET.imGui.PopStyleColor``.

Get a color for the current theme in Dear ImGui like so:
```
Color color = Style.GetColor(ImGuiCol.Border);
```

Get a color for a specific theme in Dear ImGui like so:
```
Color color = Style.GetColor(Theme.Dark, ImGuiCol.Border);
```

Set a color for the current theme in Dear ImGui like so:
```
Style.SetColor(ImGuiCol.Border, Color.AliceBlue);
```

Set a color for a specific theme in Dear ImGui like so:
```
Style.SetColor(Theme.Dark, ImGuiCol.Border, Color.AliceBlue);
```

### ThemedColor

Components that allow changing at least one of their colors, take a ``ThemedColor``.

A ``ThemedColor`` represents either a color index from Dear ImGui directly, or up to two static colors, one for each mode.

Set a color index for a specific component's color property:
```
// Respects theme switching
label.TextColor = ImGuiCol.Border;
```

Set a single color for a specific component's color property:
```
// A fixed color for all themes
label.TextColor = Color.AliceBlue;
```

Set a single color for a specific component's color property:
```
// Respects theme switching; First light mode, the dark mode color
label.TextColor = new ThemedColor(Color.AliceBlue, Color.DeepSkyBlue);
```

## Styles

Similar to [colors](Application#Colors), styles affect the look of various aspects of Dear ImGui, like padding and rounding.

Styles are of type ``float`` or ``Vector2``, based on Dear ImGui specifications.

Get a style for the current theme in Dear ImGui like so:
```
float rounding = Style.GetStyleFloat(ImGuiStyleVar.FrameRounding);
// - or -
Vector2 padding = Style.GetStyleVector2(ImGuiStyleVar.FramePadding);
```

Get a style for a specific theme in Dear ImGui like so:
```
float rounding = Style.GetStyleFloat(Theme.Dark, ImGuiStyleVar.FrameRounding);
// - or -
Vector2 padding = Style.GetStyleVector2(Theme.Dark, ImGuiStyleVar.FramePadding);
```

Set a style for the current theme in Dear ImGui like so:
```
Style.SetStyle(ImGuiStyleVar.FrameRounding, 2f);
// - or -
Style.SetStyle(ImGuiStyleVar.FramePadding, Vector2.Zero);
```

Set a style for a specific theme in Dear ImGui like so:
```
Style.SetStyle(Theme.Dark, ImGuiStyleVar.FrameRounding, 2f);
// - or -
Style.SetStyle(Theme.Dark, ImGuiStyleVar.FramePadding, Vector2.Zero);
```