> [github: project structure](https://github.com/richteralexander/arProject)

![Folder Structure](https://cloud.githubusercontent.com/assets/9514022/17913288/3e6d3156-6999-11e6-87fb-b7ac78dce362.png)

## Structure Types
**task based**   
Better for specialist teams where task are strictly divided so the artist has an easy "_everything in one place_" structure. It has also less useless information because assets and shots wouldn´t appear in unrelated tasks.

**shot & asset based**   
Easier to switch if the artist is working on more tasks on one shot or asset. Better for generalists & smaller projects while everything is shot and asset based.

## Directory
* **00_pipeline** - custom settings, plugins & scripts for the show

* **05_user** - private space to save junk and test
  * arichter

* **10_pre**
  * reference
  * rnd
  * script
  * concept
  * storyboard
  * animatic

* **20_footage** - common assets, shaders & textures
  * SHD
  * TEX
  * HDRI
  * SCENE

* **30_assets** 
  * assetName 
     * GEO, RIG, SHD(, TEX)

* **40_shots** (s010, s020 ...)
  * s010_shotName
    * ANIM, FX, LGT, COMP

* **45_render**
  * s010_shotName
     * ANIM (playblasts), FX (tech render), LGT, COMP

* **50_edit**
  * cut
     * sound
     * music
  * grade
  * mov - edited & graded movie files. RENDER for the whole film
  * final - every format of the final product

* (60_production
  * festival
  * meetings
  * presentation
  * promotion
  * makingOf  

_Can also be replaced with GoogleDocs, fTrack, Shotgun etc._)

## Status
### WORK	
Folder which holds all the work of the artist.  	
> name_TASK_version_author.format   
> mother_RIG_v001_ar.mb      
>
> shotNr_shotName_AOVs_version_author.####.format   
> s010_firstShot_diffuse_v001_ar.1001.exr
 	 	 
### PUBLISH	
Files which set out to use for others. Often this files refer to other files (shoot). They need always to have the same name so the reference will work after an update.	
> name_TASK.format   
> mother_RIG.mb   
>
> shotNr_shotName_AOVs.####.format   
> s010_firstShot_diffuse.1001.exr