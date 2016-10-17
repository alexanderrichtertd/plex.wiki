![Naming Convention](https://cloud.githubusercontent.com/assets/9514022/19417394/05729318-93ac-11e6-8c7c-a1b4f9fda79e.png)

* english
* use camelCase (_ragingBull_)
* no space ( ) instead underline (_)
* tasks are in UPPERCASE (RIG)
* versions are a v with 3 digits (v001)
* names are initials (_arichter -> ar_)
* no comments in the file name


***
## TASK
short | long
------------ | -------------
GEO  | Modeling
SHD  | Shading
TEX  | Texturing
RIG  | Rigging
ANIM | Animating
FX   | Effects
LGT  | Lighting
REND | Rendering
| 
PRE  | PREVIZ
SLAP | SlapComp
COMP | Compositing
|
EDIT | Editing
GRAD | Grading

***
## TYPE
short | long
------------ | -------------
CHAR | Character
PROP | Prop
SET  | Set  
| 
CAM | Camera
|
GRP | Group

***

### ASSET
* assetName_TASK_version_name.format  
_cat_RIG_v001_ar.mb_

### SHOT
* assetName_TASK_version_name.format  
_s010_LIGHT_v001_ar.mb_
 * shots are counted in 10 steps. inbetweens start with 5 (s045) and then above (s046) and bellow (s044).
 * shots start with a _s_ (to avoid software conflicts & differentiate to others)

### RENDER
* fileName_aov.frame.format  
_s010_LGT_v001_ar_beauty.0001.exr_

### SCENE
CAM_GRP  
	- s010_CAM(_extra)   
ASSET_GRP   
	- assetName   
LGT_GRP   
	- key_LGT(_extra)   
***

## TEXTURES
> All textures are linear (LIN).  
> blueCar_DIFF_v001_ar.tif

**8 bit tiff** 
  
short | long
------------ | -------------
diff   | diffuse
diffR  | diffuse roughness
|
sss    | subsurface scattering color
sssW   | subsurface scattering weight 
| 
spec   | specular color (_mostly metal_)
specR  | specular roughness
spec2  | specular color 2
spec2R | specular roughness2
|  
bump   | bump map
norm   | normal map  
|
trans  | transparency
emis   | emission
mask   | mask

**16 bit exr**

short | long
------------ | -------------
disp  | displacement
vdm   | vector displacement

