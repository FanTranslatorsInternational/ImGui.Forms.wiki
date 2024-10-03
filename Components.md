# Component

The base class for every component.

It provides basic methods, that every component must implement to be properly used in [Forms](https://github.com/FanTranslatorsInternational/ImGui.Forms/wiki/Application#form) and [Layouts](https://github.com/FanTranslatorsInternational/ImGui.Forms/wiki/Layouts).

## Example

A minimally implemented button component:
```
class Button : Component
{
    public override Size GetSize()
    {
        var textSize = TextMeasurer.MeasureText("Click");
        return new Size(textSize.X, textSize.Y);
    }

    protected override void UpdateInternal(Rectangle contentRect)
    {
        if (ImGuiNET.ImGui.Button("Click", contentRect.Size) && Enabled)
            ; // Invoke click event
    }
}
```

## Properties

- ``Id``: The unique ID of the component; Is used directly in Dear ImGui, where applicable
- ``Visible``: If the component should be rendered and acknowledged for size and spacing calculations
- ``Enabled``: If the component is active and processes events
- ``AllowDragDrop``: Like ``AllowDragDrop`` in [Forms](https://github.com/FanTranslatorsInternational/ImGui.Forms/wiki/Application#form), allows files to be dropped on the component area only; See event ``DragDrop`` to react to this event
- ``ShowBorder``: Renders a border around the component; Mostly intended for layout debugging

## Events

- ``DragDrop``: The event to handle component wide drag drop actions

## Methods

- ``Update``: Updates the component on every frame; Receives the absolute position and size of the component
- ``GetSize``: Gets the size definition of the component; For the final dimensions, invoke ``GetWidth`` and ``GetHeight``
- ``GetWidth``: Gets the final, absolute width of the component; Needs a parent width for calculation of relative size values
- ``GetHeight``: Gets the final, absolute height of the component; Needs a parent height for calculation of relative size values
- ``SetTabInactive``: Invoked by custom components in child components to propagate ``TabPage`` inactivity

- ``UpdateInternal``: Protected; Renders the component on every frame; Receives the absolute position and size of the component
- ``IsHoveredCore``: Protected; If the mouse hovers the component
- ``IsActiveCore``: Protected; If the component is considered active by Dear ImGui
- ``IsTabInactiveCore``: Protected; If the component is on an unselected ``TabPage`` in ``TabControl``
- ``IsKeyDown``: Protected; If a given key is pressed
- ``IsKeyUp``: Protected; If a given key is released
- ``ApplyStyles``: Protected; Virtual; Pushes Dear ImGui styles, colors, and fonts for the component; Is called directly before ``UpdateInternal``
- ``RemoveStyles``: Protected; Virtual; Pops Dear ImGui styles, colors, and fonts for the component; Is called directly after ``UpdateInternal``
- ``SetTabInactiveCore``: Protected; Virtual; Should invoke ``SetTabInactive`` on child components, if they exist, to propagate ``TabPage`` inactivity

