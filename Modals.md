# Modal

Modals are the base class for dialogs, that are overlayed over the form.

## Example

To create a custom modal, derive from abstract class ``Modal`` and set its properties.

```
var modal = new CustomModal();
await modal.ShowAsync();

// ...

class CustomModal : Modal
{
    public CustomModal()
    {
        Caption = "Title";

        Content = new Label("Content");
        Size = new Size(SizeValue.Relative(.2f), SizeValue.Relative(.1f));

        Result = DialogResult.Cancel;
    }
}
```

## Properties

- ``Caption``: The localizable text in the header of the dialog
- ``Content``: The content component of the dialog
- ``BlockFormClosing``: If the dialog cancels closing the application and has to be closed first
- ``OkAction``: The ``KeyCommand`` to set ``Result`` to ``DialogResult.Ok`` and closes the dialog
- ``CancelAction``: The ``KeyCommand`` to set ``Result`` to ``DialogResult.Cancel`` and closes the dialog
- ``Result``: Protected; Is the ``DialogResult`` returned by method ``ShowAsync``, when the dialog was closed
- ``Size``: The size of the dialog

## Methods

- ``ShowAsync``: Opens and renders the dialog asynchronously and returns the ``Result`` when it was closed; Can set ``BlockFormClosing`` directly
- ``Close``: Closes the dialog programmatically; Optionally sets a different ``Result``
- ``ShowInternal``: Virtual; Protected; Is called directly after the dialog was opened
- ``CloseInternal``: Virtual; Protected; Is called directly after the dialog was closed
- ``ShouldCancelClose``: Virtual; Protected; Is called directly before the dialog closes; Can cancel the operation

# MessageBox

A messagebox with a caption, text, type, and selectable buttons.

![messagebox_error](https://github.com/user-attachments/assets/dc264988-d9ed-4f82-becb-f9705d344349)
![messagebox_info](https://github.com/user-attachments/assets/3def1a6c-2c8c-4fe3-bbc0-56ac16b05b41)
![messagebox_yesno](https://github.com/user-attachments/assets/e362db88-c1e5-4f78-87dc-138a1e55e10b)
![messagebox_yesnocancel](https://github.com/user-attachments/assets/d5c8dbb0-af24-4703-b524-9f6011728a2c)

## Usage

Show an error messagebox:
```
await MessageBox.ShowErrorAsync("Error", "An error occurred.");
```

Show an information messagebox:
```
await MessageBox.ShowInformationAsync("Info", "This is an information.");
```

Show a messagebox with Yes and No buttons:
```
await MessageBox.ShowYesNoAsync("Question", "Do you want to continue?");
```

Show a messagebox with Yes, No, and Cancel buttons:
```
await MessageBox.ShowYesNoCancelAsync("Question", "Do you want to continue?");
```

Show a custom messagebox:
```
var messagebox = new MessageBox("Custom", "A messagebox appeared.",
    MessageBoxType.Warning, MessageBoxButton.No | MessageBoxButton.Cancel);
await messagebox.ShowAsync();
```

## Localizations

The button captions are localizable with localization IDs:
- ``ImGui.Button.Ok``: The localization ID for the ``Ok`` button; Falls back to english localization "Ok"
- ``ImGui.Button.Yes``: The localization ID for the ``Yes`` button; Falls back to english localization "Yes"
- ``ImGui.Button.No``: The localization ID for the ``No`` button; Falls back to english localization "No"
- ``ImGui.Button.Cancel``: The localization ID for the ``Cancel`` button; Falls back to english localization "Cancel"

# ComboInputBox

A simple modal with a combobox to select an item.

![comboboxinput](https://github.com/user-attachments/assets/dfb507bc-41ca-4a4f-8b3e-447e82537e95)

## Usage

To show a combobox input:
```
await ComboInputBox.ShowAsync("Choice", "Choose an item from the list below.",
    new LocalizedString[] { "Item1", "Item2" }, "Item1");
```

## Localizations

- ``ImGui.Button.Ok``: The localization ID for the ``Ok`` button; Falls back to english localization "Ok"
- ``ImGui.Button.Cancel``: The localization ID for the ``Cancel`` button; Falls back to english localization "Cancel"

# InputBox

A simple modal with a textbox.

![inputbox_preset](https://github.com/user-attachments/assets/4d170444-cd39-4229-b3b5-dca9c34d01e3)
![inputbox_empty](https://github.com/user-attachments/assets/2386b92a-7961-47df-a99e-3573efdfe860)

## Usage

To show an inputbox:
```
await InputBox.ShowAsync("Input", "Input your text:", "Preset", "No value");
```

## Localizations

- ``ImGui.Button.Ok``: The localization ID for the ``Ok`` button; Falls back to english localization "Ok"
- ``ImGui.Button.Cancel``: The localization ID for the ``Cancel`` button; Falls back to english localization "Cancel"

# OpenFileDialog