# MenuBar

A simple menu bar.

## Properties

- ``Items``: A list of ``MenuBarItem``
- ``Font``: The font used for all texts in this menu bar; Can be overwritten in certain ``MenuBarItem``
- ``Height``: The absolute height in pixels for this menu bar

## Methods

- ``Update``: Updates and renders the menu bar each frame

## MenuBarItem

A single item in a menu bar, [ContextMenu](https://github.com/FanTranslatorsInternational/ImGui.Forms/wiki/Menus#contextmenu), or [MenuBarMenu](https://github.com/FanTranslatorsInternational/ImGui.Forms/wiki/Menus#menubarmenu).

Has to be derived from, to create an item with content.

### Properties

- ``Id``: Protected; The unique ID of the menu bar item; Is used directly in Dear ImGui, where applicable
- ``Height``: Abstract; The absolute height in pixels for this menu bar item
- ``Enabled``: Virtual; If the menu bar item is active and processes events

### Methods

- ``Update``: Updates and renders the menu bar item each frame
- ``UpdateInternal``: Protected; Abstract; Renders the menu bar item on every frame
- ``UpdateEventsInternal``: Protected; Abstract; Executes key command events on every frame
- ``ApplyStyles``: Protected; Virtual; Pushes Dear ImGui styles, colors, and fonts for the menu bar item; Is called directly before ``UpdateInternal``
- ``RemoveStyles``: Protected; Virtual; Pops Dear ImGui styles, colors, and fonts for the menu bar item; Is called directly after ``UpdateInternal``
- ``IsKeyDown``: Protected; If a given key is pressed
- ``IsKeyUp``: Protected; If a given key is released

# MainMenuBar

A menu bar at the top of the application.

# MenuBarButton

A menu bar item representing a button.

![menubarbutton_hover](https://github.com/user-attachments/assets/0e44def9-5544-4a9f-8459-cbfd17992468)
![menubarbutton](https://github.com/user-attachments/assets/1badfa64-0a3c-46c0-a11e-bdcc787bcbdf)

## Properties

- ``Text``: The localizable text on the button
- ``Font``: The font for the localizable text
- ``KeyAction``: The ``KeyCommand`` to invoke the ``Clicked`` event

## Events

- ``Clicked``: For when the button was clicked

# MenuBarCheckBox

A menu bar item representing a checkbox with right-side text.

![menubarcheckbox_sub](https://github.com/user-attachments/assets/3269c310-4e30-4901-bb59-0ebac9ac8ece)
![menubarcheckbox](https://github.com/user-attachments/assets/33b62318-aa81-44ae-b39a-4aa7a223441d)

## Properties

- ``Text``: The localizable text on the checkbox
- ``Font``: The font for the localizable text
- ``Checked``: If the checkbox is checked; Invokes the ``CheckChanged`` event

## Events

- ``CheckChanged``: For when the checkbox was changed

# MenuBarMenu

A menu bar item representing a sub menu bar.

![menubarmenu](https://github.com/user-attachments/assets/af368124-efd4-4d52-8e75-47e25031929c)

## Properties

- ``Text``: The localizable text on the sub menu bar
- ``Font``: The font used for all texts in this sub menu bar; Can be overwritten in certain ``MenuBarItem``
- ``Padding``: the padding between the sub menu bar border and localizable text
- ``Items``: A list of ``MenuBarItem``

# MenuBarRadio

A menu bar item representing a radio button menu.

![menubarradio](https://github.com/user-attachments/assets/7f1fe6c2-1c06-4a6a-9378-fd8d7ffb3bb3)

## Properties

- ``Text``: The localizable text on the radio button menu
- ``Font``: The font for the localizable text
- ``CheckItems``: A list of ``MenuBarCheckBox`` representing the radio options
- ``SelectedItem``: The currently selected item, or ``null``;

## Events
- ``SelectedItemChanged``: For when an item was selected

# MenuBarSplitter

A menu bar item representing a splitter.

![menubarsplitter_vertical](https://github.com/user-attachments/assets/3f6c0040-4cfb-4630-a425-d59cee5e572c)
![menubarsplitter_horizontal](https://github.com/user-attachments/assets/25d704b2-33a3-41d8-b618-c4345a03d283)

# ContextMenu

A context menu on some components.<br>
Opens on right-click.

![contextmenu](https://github.com/user-attachments/assets/c2cc0214-8c6c-497f-9fd1-2ce8aeb3d9b2)

## Properties

- ``Items``: A list of ``MenuBarItem``