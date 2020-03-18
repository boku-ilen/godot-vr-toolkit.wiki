# ARVRControllerExtension
Inherited by: [RayTeleport](https://github.com/boku-ilen/godot-vr-toolkit/wiki/RayTeleport), [ObjectInteraction](https://github.com/boku-ilen/godot-vr-toolkit/wiki/ObjectInteraction), [GuiInteraction](https://github.com/boku-ilen/godot-vr-toolkit/wiki/GuiInteraction)

This Node must always be a child of an ARVRController.

For implementing tools that are bound to the controller (said children of the controller) i built a custom node called ``ARVRControllerExtension`` it is
in the actual node-system of godot and does not need to be instanced in order to work with it. I made this to ease the implementation of tools on the controller. A guide on how to create
and install plugins can be found here:
* Make: https://docs.godotengine.org/en/stable/tutorials/plugins/editor/making_plugins.html
* Install: https://docs.godotengine.org/en/stable/tutorials/plugins/editor/installing_plugins.html

It automatically connects the signals of button pressed to a function called
``func on_button_pressed(id: int)`` and ``func on_button_released(id: int)``. The ``joystick_position`` gets updated every frame, also access camera, origin, and according controller easily.
Using it you do not have to implement this on your own each time, as for many cases something like this will be required.


