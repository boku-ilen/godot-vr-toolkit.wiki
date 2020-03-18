# GuiInteraction
Inherits: [ARVRControllerExtension](https://github.com/boku-ilen/godot-vr-toolkit/wiki/ARVRControllerExtension)

Inspired by  https://github.com/godotengine/godot-demo-projects/tree/3.1-342f27e/viewport/gui_in_3d this node gives a controller the ability to interact with objects of the type VRGui. This is managed via the group-system in godot -> an ``ViewportToMesh`` has to be in the collision layer ``VRGui``. This is not so straight forward however. You will definetly have to check out [``ViewportToMesh``](https://github.com/boku-ilen/godot-vr-toolkit/wiki/ViewportToMesh), as this is where the sent out ``RayCast`` will be transformed into viewport logic. I will try to give a good overview on both pages, however.

Firstly a ``RayCast`` is set to the forward of the controller. However visualization and logic will only happen if the node gets enabled via the ``enabled`` variable. Events will also only happen if the ray will collide with an area in the collision layer of ``VRGui``. 

Firstly on every frame that the ray collides an [``InputEventMouseMotion``](https://docs.godotengine.org/en/latest/classes/class_inputeventmousemotion.html)  will be sent to the viewport using the method ``ray_interaction_input(position3D: Vector3, event_type, device_id, pressed=null)`` of the [``ViewportToMesh``](https://github.com/boku-ilen/godot-vr-toolkit/wiki/ViewportToMesh). 
* The ``position3D`` will be the position of the rays collision point on the mesh 
* The ``event_type`` will be a ``InputEventMouseMotion``
* The ``device_id`` will be set to the controller's id. This is specifically required for the vibration on the controllers.
* The ``pressed=null`` field will stay untouched as it is not required for now

The ``position3D`` will be transformed affinly so it is  the actual values for the viewport and not those in the world.
And then changed to a 2D-Vector that is on the area of the collision shape, as the instance is rotated by 90 degrees it will be x and z axis.

Secondly, there is also the  ``interact_id``: It will respond to both ``on_button_presssed(id)`` and ``on_button_released(id)`` usig the ``ray_interaction_input(position3D: Vector3, event_type, device_id, pressed=null)`` explained above. On pressed, it will set the pressed variable to ``true``, as opposed to released where it will be set to ``false``. This should simulate an ``InputEventMouseButton``.

Last but not least, the button for the according ``menu_id``. The id for the menu let's a menu spawn/hide in front of your player, similarly to other known VR-main-menus, note here that i also enable/disable the collision-shape.


