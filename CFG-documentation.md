- [PropHatchAnimated](#prophatchanimated)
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

## HideInternalMesh
Used to make a given MeshRenderer in an IVA invisible.
Name | Type | Notes
---- | ---- | ----
meshIndex | int | The index of the MeshRenderer, which can be found using the UI. Required field.
meshName | string | The name of the MeshRenderer, which can be found using the UI. Required field.

