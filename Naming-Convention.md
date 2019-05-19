![naming_convention](https://cloud.githubusercontent.com/assets/9514022/25559033/718524b4-2d33-11e7-9b16-4ee71268cea4.png)

> 1. consistent and script readable    
> 2. human readable informations    
> 3. rules of communication

* english
* camelCase (_ragingBull_)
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
-|- 
PRE  | PREVIZ
SLAP | SlapComp
COMP | Compositing
-|-
EDIT | Editing
GRAD | Grading

***
## TYPE
short | long
------------ | -------------
CHAR | Character
PROP | Prop
SET  | Set  
-|-
CAM | Camera
-|-
GRP | Group

***

> **IMPORTANT**   
> The main informations are **assetName/shotNr**, **task** and **version**    
> **shotName**, **author** and **comments** can be saved as metadata and shown by scripts.

### ASSET
* assetName_TASK_version_author.format  
_cat_RIG_v001_ar.mb_

### SHOT
* shotNr_TASK_version_author.format  
_s010_LGT_v001_ar.mb_
 * shots are counted in 10 steps (s010). Inbetweens start with 5 (s045) and then above (s046) and bellow (s044).
 * shots start with a _s_ (to avoid software conflicts & differentiate to other namings)

### RENDER
* shotNr_AOV_version_author.frame.format  
_s010_beauty_v001_ar.0001.exr_

### SCENE
* CAM_GRP  
* s010_CAM(_extra)   
* ASSET_GRP   
* assetName   
* LGT_GRP   
* key_LGT(_extra)
   
***

## TEXTURES
> textures are linear (LIN).  
> blueCar_DIF_v001_ar.tif


**8-bit tiff** 
  
short | long
------------ | -------------
dif   | diffuse
difR  | diffuse roughness   
-|- 
sss    | subsurface scattering color
sssW   | subsurface scattering weight 
-|- 
spec   | specular color (_mostly metal_)
specR  | specular roughness
spec2  | specular color 2
spec2R | specular roughness2
-|-  
bmp    | bump map
norm   | normal map  
-|-
trans | transparency
emis  | emission
mask  | mask


**16-bit exr**

short | long
------------ | -------------
dsp   | displacement
vdm   | vector displacement

