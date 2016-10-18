![Folder Structure](https://cloud.githubusercontent.com/assets/9514022/17913288/3e6d3156-6999-11e6-87fb-b7ac78dce362.png)

## Structure Type
**(shot | assets based folder structure)**
Easier to switch if the artist is working on more tasks on one shot or asset. Better for generalists & smaller projects while everything is shot and asset based.

**(task based folder structure)**
Better for specialist teams where task are strictly divided so the artist has an easy "_everything in one place_" structure. It has also less useless information because assets and shots wouldn´t appear in unrelated tasks.

## Directory
* **00_PIPELINE** - custom settings, plugins & scripts for the show

* **05_USER** - private space to save junk and test
 * arichter

* **10_PRE**
 * reference
 * animatic
 * storyboard
 * research
 * concept art
 * script

* **20_FOOTAGE** - hdri, procedural or common textures

* **30_ASSETS** 
 * assetName 
    * MODEL, RIG, TEX, SHD

* **40_SHOTS** (s010, s020 ...)
 * s010_shotName
   * ANIM, LIGHT, FX, COMP

* **45_RENDER**
 * s010_shotName
    * ANIM (playblasts), LIGHT, FX (tech render), COMP

* **50_POST**
 * edit
    * sound
    * music
 * grade
 * mov (edit & gradet movie files, like RENDER for the whole film)
 * final (every format of the final product)


## Labor structure
### WORK	
Folder which holds all the work of the artist.  	
> name_task_version_author.format

> mother_RIG_v001_ar.mb

> 010_directDiffuse_v001_ar.1001.exr
 	 	 
### PUBLISH	
Files which set out to use for others. Often this files refer to other files (shoot). They need always to have the same name so the reference will work after an update.	
> name_task.format

> mother_RIG.mb

> 010_directDiffuse.1001.exr