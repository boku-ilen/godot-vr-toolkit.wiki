# ObjectInteraction
Inherits: [ARVRControllerExtension](https://github.com/boku-ilen/godot-vr-toolkit/wiki/ARVRControllerExtension)

Inspired by https://github.com/GodotVR/godot_openvr_fps this node gives a controller the ability to interact with objects of 
the type interactable. This is managed via the group-system in godot -> an ``InteractableObject`` has to be in the group ``Interactable``. Look at [InteractableObject](https://github.com/boku-ilen/godot-vr-toolkit/wiki/InteractableObject) to see how it is used in this node.

Events will happen on two specific inputs: If you use the button for the according ``pick_up_id``, or if you use the
``interact_id``. If the object we try to pick up is in the group of ``Interactable``, we will set our ``current_object`` to this object and translate it with the controller. Continuing, to prevent errors we will first check if the current object is set and then call for its ``interact()`` method of the ``InteractableObject``. This can for example be the shoot-button on a pew-pew gun. 
If the button is no longer being pressed the ``dropped()`` method will be called.
