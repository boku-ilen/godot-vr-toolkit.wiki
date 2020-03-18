# ViewportToMesh
Used for ``GuiToMesh``, ``CamToMesh``

This script has two functionalities: 
1. Rendering a viewport on a mesh
2. Making interaction with that mesh possible

## Viewport to Mesh
For easy usability i created an export variable where you can load a ``PackedScene`` and it will be automatically instanced on the viewport of the mesh.
To understand how you can render a texture on a mesh i recommend reading this guide: https://godotengine.org/qa/22529/godot-3-how-to-texture-a-3d-model

The following lines do the trick, we firstly add the PackedScene as a child of the viewport. In addition the texture of our new material will be set to the viewport-texture. Furthermore the flags of ``unshaded`` and ``transparent`` will be set to true. Making it unshaded is required so the brightness (especially for UI-cases) is always the according brightness of the PackedScene. The transparency will make it so only the elements of the viewport will be shown with a transparent background. 
```python
viewport.add_child(viewport_texture)
material.albedo_texture = viewport.get_texture()
material.flags_unshaded = true
material.flags_transparent = true
set_surface_material(0, material)
```

## Interaction

Inspired by  https://github.com/godotengine/godot-demo-projects/tree/3.1-342f27e/viewport/gui_in_3d ...

Also look into [``GuiInteraction``](https://github.com/boku-ilen/godot-vr-toolkit/wiki/GuiInteraction) to fully understand how this works.

The method ``ray_interaction_input(position3D: Vector3, event_type, device_id, pressed=null)`` can  be called from a colliding ``Raycast``: 
* The ``position3D`` will be the position of the rays collision point on the mesh 
* The ``event_type`` will be a ``InputEventMouseMotion``
* The ``device_id`` will be set to the controller's id. This is specifically required for the vibration on the controllers.
* The ``pressed=null`` field will stay untouched as it is not required for now

The ``position3D`` will be transformed affinly so it is  the actual values for the viewport and not those in the world.
And then changed to a 2D-Vector that is on the area of the collision shape, as the instance is rotated by 90 degrees it will be x and z axis.
In addition, the accurate position for the mouse-position will be calculated. For this we need the size of the shape, which can accessed by property on primitive meshes such as a plane.
``NOTE: For more complex shapes you have to approximate the size with an entry on the manual_mesh_size. In this repository i did this on the curved shape for example.``

Furthermore, a check is included, if it is an ``InputEventMouseMotion`` or an ``InputEventMouseButton``. Logic will be handled differently for that, if it is a ``InputEventMouseButton`` the additional function argument ``pressed`` has to be set as well to decide if it was button down, or button up.


