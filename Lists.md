# List

A scrollable list of components, which can optionally be selected.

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