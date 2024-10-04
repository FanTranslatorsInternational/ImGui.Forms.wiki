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

- ``ShowAsync``: Opens and renders the dialog asynchronously and returns the ``Result`` when it was closed
- ``Close``: Closes the dialog programmatically; Optionally sets a different ``Result``
- ``ShowInternal``: Virtual; Protected; Is called directly after the dialog was opened
- ``CloseInternal``: Virtual; Protected; Is called directly after the dialog was closed
- ``ShouldCancelClose``: Virtual; Protected; Is called directly before the dialog closes; Can cancel the operation