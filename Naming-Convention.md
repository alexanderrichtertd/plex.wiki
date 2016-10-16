![Naming Convention](https://cloud.githubusercontent.com/assets/9514022/19417267/01745d9e-93a9-11e6-9af7-a9fd316301a1.png)

* english
* use camelCase (_ragingBull_)
* no space ( ) instead underline (_)
* task are in UPPERCASE (RIG)
* versions are a v with 3 digits (v001)
* names are initials (_arichter -> ar_)
* no comments in file name


***
### TASK
* GEO  - Modeling
* SHD  - Shading
* TEX  - Texturing
* RIG  - Rigging
* ANIM - Animating
* FX   - Effects
* LGT  - Lighting
* REND - Rendering 
* PRE  - PREVIZ
* SLAP - SlapComp
* COMP - Compositing
* EDIT - Editing
* GRAD - Grading

***
### TYPE
* CHAR - Character
* PROP - Prop
* SET  - Set   
* CAM - Camera
* CRP - Group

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

***

### TEXTURES
> All textures are linear (LIN).  
> blueCar_DIFF_v001_ar.tif

**8 bit tiff**
* diff  - diffuse
* diffR - diffuse roughtness
* sss  - subsurface scattering color
* sssW - subsurface scattering weight  
* spec  - specular color (_mostly metal_)
* specR - specular roughtness
* spec2  - specular color 2
* specR2 - specular roughtness 2  
* bump  - bump map
* norm  - normal map  
* trans - transparency
* emis  - emission
* mask  - mask

**16 bit exr**
* disp  - displacement
* vdm   - vector displacement

