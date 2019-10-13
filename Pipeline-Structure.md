![pipeline_dependencies](https://user-images.githubusercontent.com/9514022/66722740-c8122d80-ee11-11e9-843f-44e8bbfa99f7.jpg)

## PATHS
The starting level defines the dependency level. Should you start at _project level_ the _local level_ will be ignored and everything missing on the _project level_ will be compensated by the _master level_.   
Besides the _master level_ which needs to be complete, the other paths just need _pipeline/data_ to function properly. 

> **Note**: You can add as many levels as you like but be aware that more levels can lower the performance of starting scripts since more levels need to be searched.

- **local level**: development and test pipeline (before pushing into project or master level)
- **project level**: project dependent pipeline with specific changes and settings
- **master level**: independent part which provides the main core

> **ATTENTION**: User data can **overwrite** project data.    
> (e.g. data/user/$user/style.yml -> data/project/$project/style.yml).   
> ```python
># data/pipeline.yml
> user_data=True
> ```
![script_dependencies](https://cloud.githubusercontent.com/assets/9514022/25559035/7ccf0f74-2d33-11e7-8a97-2137a2da996c.png)

## data   
saves all configuration and logging data project dependently.

* **project**   
configuration for the project (resolution, paths etc.)

  * **project.yml**   
  Project settings and paths

  * **dcc/software.yml**   
  Software settings and paths for maya, nuke, houdini, ...

  * **templates.yml**   
  constants and naming templates

  * **script.yml**   
  script settings and paths

* **user**  
saves all the user data \[libUser\]

  * **$user.log**   
  userbasd bebug loggings [\[libLog\]](https://github.com/alexanderrichter/plex/wiki/libLog)

  * **$user.yml**   
  user info and data

  * **$user.stats**   
  user statistics

* **pipeline.yml**   
setups main (layered) PATHS and settings

## img
independent images for buttons, icons and labels

## lib  
software independent scripts

   - **lib/utils**   
   software independent widgets (Save, Load ...)  

## software
software dependent scripts and icons

  * maya 
  * max  
  * nuke
  * houdini

## exe
executable per OS

  * maya 
  * max  
  * nuke
  * houdini