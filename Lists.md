# List

A scrollable list of components, which can optionally be selected.

![list_vertical](https://github.com/user-attachments/assets/5b9cd77d-7c1f-4573-8480-dd3907f3b3fd)
![list_horizontal](https://github.com/user-attachments/assets/67dd04c7-ac30-44fa-aba8-2a9566708935)

## Usage

To create a list of labels:
```
var list = new List<Label>
{
    Items =
    {
        new Label("Label 1"),
        new Label("Label 2")
    }
}
```

## Properties

- ``Items``: The items to render
- ``SelectedItem``: The currently selected item, or ``null``; Does not invoke the ``SelectedItemChanged`` event
- ``Alignment``: If the items are displayed vertically and horizontally
- ``Size``: The size of the list
- ``ItemSpacing``: The spacing between the items
- ``Padding``: The padding between the list border and items
- ``ScrollToLastItem``: If the list should scroll to the last item in the list after adding a new item
- ``IsSelectable``: If items can be selected

## Events

- ``SelectedItemChanged``: For when the ``SelectedItem`` was changed

# DataTable