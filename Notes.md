## Kerbal EVA
KSP 1.11.1
### Male Kerbals

#### Bones in body01: 25
* bn_spA01 - Root bone
* bn_l_hip01
* bn_l_knee_a01
* bn_l_knee_b01
* bn_l_foot01
* bn_l_ball01
* bn_r_hip01
* bn_r_knee_a01
* bn_r_knee_b01
* bn_r_foot01
* bn_r_ball01
* bn_spB01 - Root bone for neck ring
* bn_spc01
* bn_spD01
* bn_helmet01
* bn_l_shld01
* bn_l_arm01 1
* bn_l_elbow_a01
* bn_l_elbow_b01
* bn_l_wrist01
* bn_l_mid_a01
* bn_l_mid_b01
* bn_l_thumb_a01
* bn_l_thumb_b01
* bn_l_thumb_c01
* bn_r_shld01
* bn_r_arm01 1
* bn_r_elbow_a01
* bn_r_elbow_b01
* bn_r_wrist01
* bn_r_mid_a01
* bn_r_mid_b01
* bn_r_thumb_a01
* bn_r_thumb_b01
* bn_r_thumb_c01

#### MeshRenderers: 3

| Transform name | Transform parent | Material | Shader | Notes |
| :------------- | :--------------- | :------- | :----- | :---- |
| kbEVA_flagDecals | jetpack01 > model01 | flagSurface | Legacy Shaders/Transparent/Diffuse | Flag decal on the left side of the EVA jetpack |
| base | EVAparachute > model | backpack_Diff | KSP/Bumped Specular | Personal parachute |
| collider | EVAparachute > model | Default_Material | KSP/Scenery/Decal/Multiply | Invisible collider for the EVA parachute backpack. Has the depth of an extra backpack beyond the actual backpack |

#### SkinnedMeshRenderers: 42

| Transform name | Material | Shader | Notes |
| :--- | :---------- | :----- | :---- |
| body01 | orangeSuite_diffuse | KSP/Bumped Specular | Everything below the neck. Suit was white in testing. |
| neckRing | orangeSuite_diffuse | KSP/Bumped Specular | | |
| eyeballLeft | mat_eyeballs | Legacy Shaders/Diffuse | White of the eye only |
| eyeballRight | mat_eyeballs | Legacy Shaders/Diffuse | White of the eye only |
| headMesh02 | kerbalHead | Mobile/Diffuse | All of the head other than the eyes and teeth |
| pupilLeft | mat_eyes01 | Legacy Shaders/Diffuse | | |
| pupilRight | mat_eyes01 | Legacy Shaders/Diffuse | | |
| upTeeth01 | kerbalHead | Mobile/Diffuse | Lower teeth |
| upTeeth02 | kerbalHead | Mobile/Diffuse | Upper teeth |
| helmet | orangeSuite_diffuse | KSP/Bumped Specular | Excluding glass and flares for lights |
| visor | pasted_visor | Standard (Specular setup) | |
| arm_l_arm_a01 | EVAjetpack | KSP/Emissive/Bumped Specular | The rear arm of the left EVA jetpack controls |
| arm_l_arm_b01 | EVAjetpack | KSP/Emissive/Bumped Specular | The front arm of the left EVA jetpack controls |
| arm_l_handle01 | EVAjetpack | KSP/Emissive/Bumped Specular | The box the joystick of the left hand of the EVA jetpack sticks out of |
| arm_l_handleCtrl01 | EVAjetpack | KSP/Emissive/Bumped Specular | The joystick of the left hand of the EVA jetpack |
| arm_l_pivotA01 | EVAjetpack | KSP/Emissive/Bumped Specular | The hinge pin connecting the left rear arm of the EVA jetpack to the main jetpack body |
| arm_r_arm_a01 | EVAjetpack | KSP/Emissive/Bumped Specular | The rear arm of the right EVA jetpack controls |
| arm_r_arm_b01 | EVAjetpack | KSP/Emissive/Bumped Specular | The front arm of the right EVA jetpack controls |
| arm_l_handle01 | EVAjetpack | KSP/Emissive/Bumped Specular | The box the joystick of the right hand of the EVA jetpack sticks out of |
| arm_l_handleCtrl01 | EVAjetpack | KSP/Emissive/Bumped Specular | The joystick of the right hand of the EVA jetpack |
| arm_l_pivotA01 | EVAjetpack | KSP/Emissive/Bumped Specular | The hinge pin connecting the right rear arm of the EVA jetpack to the main EVA jetpack body |
| jetpack_base01 | EVAjetpack | KSP/Emissive/Bumped Specular | The main body of the EVA jetpack |
| tank1 | EVAjetpack | KSP/Emissive/Bumped Specular | Left vertical-facing tank of EVA jetpack |
| tank2 | EVAjetpack | KSP/Emissive/Bumped Specular | Centre vertical-facing tank of EVA jetpack |
| thruster_l01 | EVAjetpack | KSP/Emissive/Bumped Specular | Lower left left-facing thruster of the EVA jetpack (translate right/roll anticlockwise) |
| thruster_l02 | EVAjetpack | KSP/Emissive/Bumped Specular | Lower left rear-facing thruster of the EVA jetpack (translate forward/pitch up) |
| thruster_l03 | EVAjetpack | KSP/Emissive/Bumped Specular | Lower left downward-facing thruster of the EVA jetpack (translate upwards/roll clockwise) |
| thruster_l04 | EVAjetpack | KSP/Emissive/Bumped Specular | Lower left forward-facing thruster of the EVA jetpack (translate backwards/pitch down) |
| thruster_l05 | EVAjetpack | KSP/Emissive/Bumped Specular | Upper left rear-facing thruster of the EVA jetpack (translate forward/pitch down) |
| thruster_l06 | EVAjetpack | KSP/Emissive/Bumped Specular | Upper left forward-facing thruster of the EVA jetpack (translate backwards/pitch up) |
| thruster_l07 | EVAjetpack | KSP/Emissive/Bumped Specular | Upper left left-facing thruster of the EVA jetpack (translate right/roll clockwise) |
| thruster_l08 | EVAjetpack | KSP/Emissive/Bumped Specular | Upper left upward-facing thruster of the EVA jetpack (translate downwards/roll anticlockwise) |
| thruster_l09 | EVAjetpack | KSP/Emissive/Bumped Specular | Upper left downward/left-facing thruster of the EVA jetpack (translate upwards/roll clockwise) |
| thruster_r01 | EVAjetpack | KSP/Emissive/Bumped Specular | Lower right right-facing thruster of the EVA jetpack (translate left/roll clockwise) |
| thruster_r02 | EVAjetpack | KSP/Emissive/Bumped Specular | Lower right downward-facing thruster of the EVA jetpack (translate upwards/roll anticlockwise) |
| thruster_r03 | EVAjetpack | KSP/Emissive/Bumped Specular | Lower right rear-facing thruster of the EVA jetpack (translate forward/pitch up) |
| thruster_r04 | EVAjetpack | KSP/Emissive/Bumped Specular | Lower right forward-facing thruster of the EVA jetpack (translate backward/pitch down) |
| thruster_r05 | EVAjetpack | KSP/Emissive/Bumped Specular | Upper right rear-facing thruster of the EVA jetpack (translate forwards/pitch down) |
| thruster_r06 | EVAjetpack | KSP/Emissive/Bumped Specular | Upper right downward/right-facing thruster of the EVA jetpack (translate upwards/roll anticlockwise) |
| thruster_r07 | EVAjetpack | KSP/Emissive/Bumped Specular | Upper right right-facing thruster of the EVA jetpack (translate left/roll anticlockwise) |
| thruster_r08 | EVAjetpack | KSP/Emissive/Bumped Specular | Upper right upward-facing thruster of the EVA jetpack (translate downwards/roll anticlockwise) |
| thruster_r09 | EVAjetpack | KSP/Emissive/Bumped Specular | Upper right forward-facing thruster of the EVA jetpack (translate backward/pitch up) |

### Female Kerbals
#### MeshRenderers: 3

| Transform name | Transform parent | Material | Shader | Notes |
| :------------- | :--------------- | :------- | :----- | :---- |
| kbEVA_flagDecals | jetpack01 > model01 | flagSurface | Legacy Shaders/Transparent/Diffuse | Flag decal on the left side of the EVA jetpack |
| base | EVAparachute > model | backpack_Diff | KSP/Bumped Specular | Personal parachute |
| collider | EVAparachute > model | Default_Material | KSP/Scenery/Decal/Multiply | Invisible collider for the EVA parachute backpack. Has the depth of an extra backpack beyond the actual backpack |

#### SkinnedMeshRenderers: 43
Extra transform for the pony tail. EVA jetpack controls and control arms are white vs grey for male kerbals.

| Transform name | Material | Shader | Notes |
| :--- | :---------- | :----- | :---- |
| mesh_female_kerbalAstronaut01_body01 | orangeSuite_diffuse | KSP/Bumped Specular | |
| neckRing | orangeSuite_diffuse | KSP/Bumped Specular | |
| mesh_female_kerbalAstronaut01_helmet | orangeSuite_diffuse | KSP/Bumped Specular | |
| mesh_female_kerbalAstronaut01_visor | pasted_visor | Standard (Specular setup) | |
| mesh_female_kerbalAstronaut01_kerbalGirl_mesh_eyeballLeft | mesh_female_kerbalAstronaut01_kerbalGirl_export_15_lambert17 | Legacy Shaders/Diffuse | |
| mesh_female_kerbalAstronaut01_kerbalGirl_mesh_eyeballRight | mesh_female_kerbalAstronaut01_kerbalGirl_export_15_lambert17 | Legacy Shaders/Diffuse | |
| mesh_female_kerbalAstronaut01_kerbalGirl_mesh_pupilLeft | mesh_female_kerbalAstronaut01_kerbalGirl_export_15_lambert17 | Legacy Shaders/Diffuse | |
| mesh_female_kerbalAstronaut01_kerbalGirl_mesh_pupilRight | mesh_female_kerbalAstronaut01_kerbalGirl_export_15_lambert17 | Legacy Shaders/Diffuse | |
| mesh_female_kerbalAstronaut01_kerbalGirl_mesh_pCube1 | kerbalGirl_06_BaseColor | Legacy Shaders/Diffuse | Hair (pony tail) |
| mesh_female_kerbalAstronaut01_kerbalGirl_mesh_polySurface51 | kerbalGirl_06_BaseColor | Legacy Shaders/Diffuse | Head |
| mesh_female_kerbalAstronaut01_kerbalGirl_mesh_downTeeth01 | mesh_female_kerbalAstronaut01_kerbalGirl_export_15_lambert17 | Legacy Shaders/Diffuse | Lower teeth |
| mesh_female_kerbalAstronaut01_kerbalGirl_mesh_upTeeth01 | mesh_female_kerbalAstronaut01_kerbalGirl_export_15_lambert17 | Legacy Shaders/Diffuse | Upper teeth |
| arm_l_arm_a01 | EVAjetpack | KSP/Emissive/Bumped Specular | The rear arm of the left EVA jetpack controls |
| arm_l_arm_b01 | EVAjetpack | KSP/Emissive/Bumped Specular | The front arm of the left EVA jetpack controls |
| arm_l_handle01 | EVAjetpack | KSP/Emissive/Bumped Specular | The box the joystick of the left hand of the EVA jetpack sticks out of |
| arm_l_handleCtrl01 | EVAjetpack | KSP/Emissive/Bumped Specular | The joystick of the left hand of the EVA jetpack |
| arm_l_pivotA01 | EVAjetpack | KSP/Emissive/Bumped Specular | The hinge pin connecting the left rear arm of the EVA jetpack to the main jetpack body |
| arm_r_arm_a01 | EVAjetpack | KSP/Emissive/Bumped Specular | The rear arm of the right EVA jetpack controls |
| arm_r_arm_b01 | EVAjetpack | KSP/Emissive/Bumped Specular | The front arm of the right EVA jetpack controls |
| arm_l_handle01 | EVAjetpack | KSP/Emissive/Bumped Specular | The box the joystick of the right hand of the EVA jetpack sticks out of |
| arm_l_handleCtrl01 | EVAjetpack | KSP/Emissive/Bumped Specular | The joystick of the right hand of the EVA jetpack |
| arm_l_pivotA01 | EVAjetpack | KSP/Emissive/Bumped Specular | The hinge pin connecting the right rear arm of the EVA jetpack to the main EVA jetpack body |
| jetpack_base01 | EVAjetpack | KSP/Emissive/Bumped Specular | The main body of the EVA jetpack |
| tank1 | EVAjetpack | KSP/Emissive/Bumped Specular | Left vertical-facing tank of EVA jetpack |
| tank2 | EVAjetpack | KSP/Emissive/Bumped Specular | Centre vertical-facing tank of EVA jetpack |
| thruster_l01 | EVAjetpack | KSP/Emissive/Bumped Specular | Lower left left-facing thruster of the EVA jetpack (translate right/roll anticlockwise) |
| thruster_l02 | EVAjetpack | KSP/Emissive/Bumped Specular | Lower left rear-facing thruster of the EVA jetpack (translate forward/pitch up) |
| thruster_l03 | EVAjetpack | KSP/Emissive/Bumped Specular | Lower left downward-facing thruster of the EVA jetpack (translate upwards/roll clockwise) |
| thruster_l04 | EVAjetpack | KSP/Emissive/Bumped Specular | Lower left forward-facing thruster of the EVA jetpack (translate backwards/pitch down) |
| thruster_l05 | EVAjetpack | KSP/Emissive/Bumped Specular | Upper left rear-facing thruster of the EVA jetpack (translate forward/pitch down) |
| thruster_l06 | EVAjetpack | KSP/Emissive/Bumped Specular | Upper left forward-facing thruster of the EVA jetpack (translate backwards/pitch up) |
| thruster_l07 | EVAjetpack | KSP/Emissive/Bumped Specular | Upper left left-facing thruster of the EVA jetpack (translate right/roll clockwise) |
| thruster_l08 | EVAjetpack | KSP/Emissive/Bumped Specular | Upper left upward-facing thruster of the EVA jetpack (translate downwards/roll anticlockwise) |
| thruster_l09 | EVAjetpack | KSP/Emissive/Bumped Specular | Upper left downward/left-facing thruster of the EVA jetpack (translate upwards/roll clockwise) |
| thruster_r01 | EVAjetpack | KSP/Emissive/Bumped Specular | Lower right right-facing thruster of the EVA jetpack (translate left/roll clockwise) |
| thruster_r02 | EVAjetpack | KSP/Emissive/Bumped Specular | Lower right downward-facing thruster of the EVA jetpack (translate upwards/roll anticlockwise) |
| thruster_r03 | EVAjetpack | KSP/Emissive/Bumped Specular | Lower right rear-facing thruster of the EVA jetpack (translate forward/pitch up) |
| thruster_r04 | EVAjetpack | KSP/Emissive/Bumped Specular | Lower right forward-facing thruster of the EVA jetpack (translate backward/pitch down) |
| thruster_r05 | EVAjetpack | KSP/Emissive/Bumped Specular | Upper right rear-facing thruster of the EVA jetpack (translate forwards/pitch down) |
| thruster_r06 | EVAjetpack | KSP/Emissive/Bumped Specular | Upper right downward/right-facing thruster of the EVA jetpack (translate upwards/roll anticlockwise) |
| thruster_r07 | EVAjetpack | KSP/Emissive/Bumped Specular | Upper right right-facing thruster of the EVA jetpack (translate left/roll anticlockwise) |
| thruster_r08 | EVAjetpack | KSP/Emissive/Bumped Specular | Upper right upward-facing thruster of the EVA jetpack (translate downwards/roll anticlockwise) |
| thruster_r09 | EVAjetpack | KSP/Emissive/Bumped Specular | Upper right forward-facing thruster of the EVA jetpack (translate backward/pitch up) |

## Useful links
NecroBones' _KSP Blender Fuel-Tank Example Demo_: how to create and texture a part in Blender:

https://www.youtube.com/watch?v=gtrUBkpMRRc