- PartModules
  * [ModuleFreeIva](#modulefreeiva)
- InternalModules
  * [InternalModuleFreeIva](#internalmodulefreeIva)
    + [Cut](#internalmodulecut)
  * [HideInternalMesh](#hideinternalmesh)
- Prop Modules
  * [FreeIvaHatch](#freeivahatch)
    + [PropHatchConfig](#prophatchconfig)
  * [PropBuckleButton](#propbucklebutton)

# ModuleFreeIva

This is a module that must be placed in any part that can be traversed in FreeIva, or for customizing some behavior relating to FreeIva.

```
PART
{
    MODULE
    {
        name = ModuleFreeIva
        passThroughNodeA = top
        passThroughNodeB = bottom
        doesNotBlockEVA = true
    }
}
```

Name | Type | Default | Notes
---- | ---- | --------| -----
passThroughNodeA  passThroughNodeB | string (attachment node name) | | If not empty, specifies a pair of attachment nodes that hatches on either side should treat as a passthrough.  This should be used for thin parts that should not obstruct a kerbal's movement but do not have internal models or hatches of their own.  For example, a stack of batteries between two crewed parts.  The hatches in the crewed parts will connect directly to each other, passing through the batteries.  Do not include any prefixes (e.g. `node_stack_top` should just be `top`).  Passthroughs are symmetric, it doesn't matter which one is A and which is B.
doesNotBlockEVA | boolean | false | When true, specifies that this part should not obstruct going EVA from a hatch on the part that it is connected to.  This should be used for hollow parts like cargo bays that don't have internal models of their own.

# InternalModuleFreeIva

This is an internal module that should be placed inside the `INTERNAL` node of spaces that can be traversed in FreeIva.

```
INTERNAL
{
	MODULE
	{
		name = InternalModuleFreeIva
		shellColliderName = FreeIvaShell

		Cut
		{
			target = shell
			type = ProceduralCylinder
			radius = 0.45
			height = 1.89
			slices = 24
			position = 0, 0, -0.937
			rotation = 0, 0, 0
			scale = 1, 1, 1
		}
	}
}
```

Name | Type | Default | Notes
---- | ---- | --------| -----
shellColliderName | string (transform name) | | If not empty, specifies a transform in the model that should be used as the collider shell for the internal space.  Every `MeshCollider` in that transform and its children will have `convex` set to false, allowing arbitrary meshes to be used as shells.  Colliders used for this purpose should have their layer set to 16.

## Cut

Specifies a section of the internal model to cut out.  Usually used to remove baked-in geometry so that a hatch can be placed there.

```
Possible configurations:
Cut
{	
    target = target_object
    type = Mesh
    tool = tool_object
}
			    
Cut
{
    target = target_object
    type = Cube
    position = 0, 0, 0
    rotation = 0, 0, 0
    scale = 1, 1, 1
}	
			    
Cut
{
    target = target_object
    type = Cylinder
    position = 0, 0, 0
    rotation = 0, 0, 0
    scale = 1, 1, 1
}	
			    
Cut
{	
    target = target_object
    type = ProceduralCylinder
    radius = 0.5
    height = 1
    slices = 8
    position = 0, 0, 0
    rotation = 0, 0, 0
    scale = 1, 1, 1
}	
```

Name | Type | Notes
---- | ---- | -----
target | string (transform name) | Specifies the name of the transform that contains the mesh to cut
type | string (Mesh, Cube, Cylinder, ProceduralCylinder) | Specifies the type of geometry to cut with
position | Vector3 | The location of the cut
rotation | Vector3 (euler) | The orientation of the cut
scale | Vector3 | The scale of the cut
tool | string (transform name) | `type = Mesh` only.  This is the name of a transform inside the model to use as a cutting tool.  Note that this can be from a different `MODEL` node than the transform being cut out.  The cutting mesh should be completely closed with normals facing outwards.  The tool mesh will be removed afterwards.
radius  height | float | `type = ProceduralCylinder` only.  The dimensions of the cylinder
slices | float | `type = ProceduralCylinder` only.  The number of slices in the cylinder.  The default Unity cylinder primitive has 20 slices, but most KSP parts use 24.

# HideInternalMesh
Used to make a given MeshRenderer in an IVA invisible.
Name | Type | Notes
---- | ---- | ----
meshIndex | int | The index of the MeshRenderer, which can be found using the UI. Required field.
meshName | string | The name of the MeshRenderer, which can be found using the UI. Required field.


# FreeIvaHatch

This is an internal module that should be placed inside `PROP` configs.

```
PROP
{
    MODULE
    {
        name = FreeIvaHatch
        hatchOpenSoundFile = "FreeIva/Sounds/HatchOpen"
        hatchCloseSoundFile = "FreeIva/Sounds/HatchClose"
        handleTransformName = handle_interior
        doorTransformName = Hatch_Size1_Door
        tubeTransformName = tube
        cutoutTransformName = cutout
    }
}
```

Name | Type | Default | Notes
---- | ---- | --------| -----
hatchOpenSoundFile | string (sound path) | FreeIva/Sounds/HatchOpen | The sound to play when the hatch is opened.
hatchCloseSoundFile | string (sound path) | FreeIva/Sounds/HatchClose | The sound to play when the hatch is closed.
handleTransformName | string (transform name) | | The name of a collider that can be clicked to open or close the hatch.
doorTransformName | string (transform name) | | The name of the transform that represents the door part of the hatch.  This transform and all of its children will be deactivated when the hatch is open and reactivated when it is closed.
tubeTransformName | string (transform name) | | The name of a transform that contains the tube geometry for the hatch.  Tubes are used to connect hatches that have separation between them.  Often a hatch is placed some distance on the "inside" of where the part's attachment node is.  To prevent a kerbal from slipping or seeing out of that gap between the hatches, the tube is scaled to reach from the hatch to the attachment node.  Tubes should start at Y=0 and extend to Y=-1 in order to be scaled propery.  They should be surrounded by colliders and have a flange on the bottom side so that there is no gap if they meet a larger tube.  ![image](https://user-images.githubusercontent.com/9804078/200186386-30b1e332-7f60-4071-aa5d-9e96611d2dde.png)
cutoutTransformName | string (transform name) | | If not empty, specifies a mesh in the prop's model to use to cut out geometry from the internal shell.  Must be configured per prop placement (see [PropHatchConfig](#prophatchconfig) below).  This mesh is removed regardless if it was used for cutting.

## PropHatchConfig

This node can be placed inside `PROP` nodes inside `INTERNAL` nodes (i.e. per *placement* of a prop) to configure aspects of that hatch.

```
INTERNAL
{
    PROP
    {
        MODULE
        {
            name = PropHatchConfig
            attachNodeId = top
            airlockName = airlock
            tubeExtent = 2
            hideDoorWhenConnected = false
            cutoutTargetTransformName = shell
            HideWhenOpen
            {
                name = rung
                position = -0.162, 0.839, -0.011
            }
	}
    }
}
```

Name | Type | Default | Notes
---- | ---- | --------| -----
attachNodeId | string (attach node) | | If not empty, specifies the attachment node that this hatch is associated with for this part.  Do not include prefixes (e.g. use `top` instead of `node_stack_top`).  This is used to connect hatches between parts that are connected at nodes.  If not specified, this hatch can only be used to go EVA.  The position of the attachment node is also used to automatically scale the hatch's tube length.
airlockName | string (external model transform) | | If not empty, specifies the airlock transform on the part model to spawn the kerbal at when going EVA
tubeExtent | float | 0 | When non-zero, scales the hatch's tube so that it reaches this distance from the center of the internal model.  If not specified, the position of the attachNode is used instead.
hideDoorWhenConnected | boolean | false | If true, this hatch will automatically and permanently open if there is another hatch connected to it.  This can be useful for small parts like docking ports which are really just extensions of another part's hatch.
cutoutTargetTransformName | string (transform name) | | If not empty, specifies the name of a mesh inside the internal model to cut out using this prop's `cutoutTransformName` as a cutting tool.
HideWhenOpen | | | Specifies transforms in the internal model that should be hidden when the hatch is opened.  The position must be included to disambiguate potential transforms of the same name.

OLD STUFF BELOW HERE

- [InternalModuleFreeIva](#InternalModuleFreeIva)
  * [depthMask](#depthmask)
- [ModuleFreeIva](#modulefreeiva)
  * [InternalCollider](#internalcollider)
  * [Hatch](#hatch)
    + [HideWhenOpen](#hidewhenopen)
    + [InternalCollider](#internalcollider-1)
  * [PropHatch](#prophatch)
  * [HideInternalMesh](#hideinternalmesh)

# PropHatchAnimated
This internal module is currently the best method of implementing a hatch. These support custom user interaction, animations for unlocking and opening, sounds and depth masks. For example, a player could click on a lever to unlock the hatch, with the lever animating to the unlocked position. The player could then click on a handle to open the hatch, with the hatch animating to the open position. The player could then do the reverse to close and lock the hatch.
This should be added to the CFG file of the PROP that contains the hatch, e.g.
```
PROP
{
  /* ... */
	MODULE
	{
		name = PropHatchAnimated
		openAnimationName = openHatch
		unlockAnimationName = unlockHatch
		unlockTriggerTransform = hatchWheel
		openTriggerTransform = hatchHandle
		animationStartsOpened = false
		invertOpenState = false
		animationStartsUnlocked = false
		invertLockedState = true
		depthMask
		{
			position = 0, 0, 0.835
			scale = 0.512, 1, 0.512
			rotation = 270, 0, 0
		}
	}
  /* ... */
}
```

Name | Type | Notes
---- | ---- | ----
openAnimationName | string | Animation that is triggered when the player opens the hatch. The hatch door collider should be moved by this. On closing the hatch, the animation is played in reverse.
animationStartsOpened | bool | Whether the starting point of the open animation should be reversed.
openTriggerTransform | string | The name of the trigger collider that the player should click on to trigger the hatch to be opened.
HatchOpenSoundFile | string | The filename and path from the GameData directory to a sound that should be played when the hatch is opening, e.g. "FreeIva/Sounds/HatchOpen". This should not include the file extension. Optional.
HatchCloseSoundFile | string | The filename and path from the GameData directory to a sound that should be played when the hatch is closing, e.g. "FreeIva/Sounds/HatchClose". This should not include the file extension. Optional.
unlockAnimationName | string | Animation that is triggered when the player unlocks the hatch. Optional. On locking the hatch, the animation is played in reverse.
unlockTriggerTransform | string | The name of the trigger collider that the player should click on to trigger the unlock animation to be played.
animationStartsUnlocked | bool | Whether the starting point of the unlock animation should be reversed.
invertOpenState | bool | Set this to true if the open state of the hatch doesn't match the animation to invert it.
invertLockedState | bool | Set this to true if the locked state of the hatch doesn't match the animation to invert it.
depthMask |  | See below.

## depthMask
A circular depth mask that can be placed to put a visual hole in an IVA for when the hatch is open, to allow seeing out of the IVA.
This is only required when the IVA mesh doesn't already have a hole for the hatch.
Name | Type | Notes
---- | ---- | ----
position | Vector3 | Local (i.e. attached to the IVA space) X Y Z position within the IVA to locate the depth mask.
scale | Vector3 | Local X Y Z scaling factor used to size the depth mask, with 1,1,1 being the standard.
rotation | Vector3 | Local X Y Z euler angle rotation for the depth mask, e.g. 0, 90, 180


# ModuleFreeIva
Part module to set up parts for Free IVA. It can contain the sub modules below.

## InternalCollider
A collider used when in IVA, e.g. for floors and walls within a IVA space.
Name | Type | Notes
---- | ---- | ----
name | string | Free text label used to aid in modding.
type | UnityEngine.PrimitiveType | Shoud normally be Cube, but supports Sphere, Capsule, Cylinder, Cube, Plane and Quad.
scale | Vector3 | Local X Y Z scaling factor used to size the collider, with 1,1,1 being the standard.
rotation | Vector3 | Local X Y Z euler angle rotation for the collider, e.g. 0, 90, 180

## Hatch
A basic mask-based hole that can be opened or closed (enabled or disabled) for use when the IVA mesh can't otherwise be edited.
Name | Type | Notes
---- | ---- | ----
attachNodeId | string | Used to determine the attached part and allow visibility into it if it also has an opened hatch.
position | Vector3 | 
scale | Vector3 | 
rotation | Vector3 | 
HideWhenOpen | | See below.
InternalCollider | | See below.

### HideWhenOpen
Hides a mesh when the hatch is open and unhides when the hatch is closed, e.g. a handle on the hatch.
Name | Type | Notes
---- | ---- | ----
name | string | The name of the mesh to be hidden.

### InternalCollider
Same as the higher-level InternalCollider above, but is disabled when the hatch is opened and reenabled when it is closed.
alwaysVisible | bool | Whether to show the collider in game, as an untextured object. Can be used to fill gaps, e.g. between parts when hatches are open.

## PropHatch
A hatch that uses one or more props to show the hatch being open or closed.
Name | Type | Notes
---- | ---- | ----
propIndex | int | The index of the closed hatch prop in the part. Mandatory.
closedPropName | string | The name of the prop which shows the hatch as closed.
openPropName | string | The name of the prop which shows the hatch as open, e.g. an emtpty door frame. Optional.
attachNodeId | string | Used to determine the attached part and allow visibility into it if it also has an opened hatch.
position | Vector3 | 
scale | Vector3 | 
rotation | Vector3 | 
HatchOpenSoundFile | | See above. 
HatchCloseSoundFile | | See above. 
HideWhenOpen | | See above.
InternalCollider | | See above.



