> [github: project structure](https://github.com/richteralexander/arProject)

![Folder Structure](https://cloud.githubusercontent.com/assets/9514022/17913288/3e6d3156-6999-11e6-87fb-b7ac78dce362.png)

## Structure Types
**task based**   
For specialist teams where tasks are strictly divided so the artist has an easy "_everything in one place_" structure.   
Shows just assets and shots related to the task.

**shot & asset based**   
Easier to switch if the artist is working on more tasks at once. Generalistic approach for smaller projects.

## Directory
* **00_pipeline** - custom settings, plugins & scripts for the show
* **05_sandbox** - private space to save junk and tests
  * arichter

* 10_planning
  * festival
  * meetings
  * presentation
  * promotion
  * making_of  

* **20_pre**
  * reference
  * rnd
  * screenplay
  * concept
  * storyboard
  * animatic

* **25_footage** - common assets, shaders & textures
  * shader
  * texture
  * hdri
  * scene

* **30_assets** 
  * asset_name 
     * GEO, RIG, SHD(, TEX)
       * WORK, PUBLISH

* **40_shots** (s010, s020 ...)
  * s010
    * ANIM, FX, LGT, COMP
       * WORK, PUBLISH

* **45_render**
  * s010
     * ANIM (playblasts), FX (tech render), LGT, COMP
       * WORK, PUBLISH

* **50_post**
  * edit
     * cut
     * sound
     * music
  * grade
  * mov - edited & graded movie files. RENDER for the whole film
  * deliver - every format of the final product

## Status
### WORK	
Work in progress files.  	
> name_TASK_version_author.format   
> mother_RIG_v001_ar.mb      
>
> shotNr_AOVs_version_author.####.format   
> s010_diffuse_v001_ar.1001.exr
 	 	 
### PUBLISH	
Files which are used by others. Often these files refer to other files (RIG -> GEO).   
Will be overwritten since they are referenced.	
> name_TASK.format   
> mother_RIG.mb   
>
> shotNr_AOVs.####.format   
> s010_diffuse.1001.exr