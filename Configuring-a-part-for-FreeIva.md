# Authoring a part from scratch

* Cut out holes in the internal mesh where hatches will go.

# Adding support for an existing part

* Figure out how to remove any geometry covering where hatches will go:
  + If the geometry is a separate gameobject, use `HideInternalMesh`
  + If the geometry is part of the IVA shell, you need to use a cutout.  You can create a custom set of meshes for this shell to cut out its geometry, or use hatches that have cutout meshes already configured (along with `cutoutTargetTransformName` in the `PROP` placements).

# All parts

* Create a low-res shell of the internal mesh and give it a `MeshCollider`.  The normals should be facing inwards.  Make sure to leave holes for hatches.  This shell (and any other colliders that should block kerbals) should be on layer 16.
* Place hatch props as usual.
* Add a `ModuleFreeIva` to the `PART` and `InternalModuleFreeIva` to the `INTERNAL`
* Set the `shellColliderName` in the `InternalModuleFreeIva` to the name of your `MeshCollider` shell.
* Add `HatchConfig` modules to each hatch `PROP` in the `INTERNAL` and configure the airlock name and attach node name
* If the internal model has windows, make sure they are using one of the KSP alpha shaders OR create a depth mask around the windows (normals inwards) using the `DepthMask` shader and specify its name with `internalDepthMaskName` in the `InternalModuleFreeIva`.  If there are transparent objects in the IVA that *aren't* windows, use the `windowName` field to specify which ones are windows OR use the internal depth mask method.