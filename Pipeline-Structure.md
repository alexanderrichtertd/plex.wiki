![pipeline_dependencies](https://user-images.githubusercontent.com/9514022/66722740-c8122d80-ee11-11e9-843f-44e8bbfa99f7.jpg)

## PATHS
The starting level defines the dependency level. When you start at _project level_ the _local level_ will be ignored and everything missing or not overwritten on the _project level_ will be compensated by the _master level_.   
Besides the _master level_ which needs to be complete, the other paths just need _data and exe_ to function properly. 

> **Note**: You can add as many levels as you like just make sure not to lose track.

- **local level**: Development and test pipeline (before pushing into the project or master level).
- **project level**: Project dependent pipeline with specific changes and settings.
- **master level**: Basic part which provides the main core and can be used for multiple projects.

> **ATTENTION**: User data **overwrites** project data.    
> (e.g. data/user/$user/script.yml -> data/project/$project/script.yml).   
> ```python
># data/pipeline.yml
> user_data=True
> ```
![script_dependencies](https://cloud.githubusercontent.com/assets/9514022/25559035/7ccf0f74-2d33-11e7-8a97-2137a2da996c.png)

## data   
Stores all configuration and logging data project dependently.

* **pipeline.yml**   
Setups main (layered) paths and settings

* **project**   
Configuration per project (resolution, paths etc.).

  * **project.yml**   
  Project settings and paths

  * **dcc/$software.yml**   
  Software settings and paths for Maya, Nuke, 3ds Max, Houdini, ...

  * **templates.yml**   
  Constants and naming templates

  * **script.yml**   
  Script settings and paths

* **user**  
Saves all the user data \[users\]

  * **$user.log**   
  Userbased debug [\[pipelog\]](https://github.com/alexanderrichter/plex/wiki/pipelog)

  * **$user.yml**   
  User info and data

  * **$user.stats**   
  User statistics

## exe
Software executables per OS (Windows, Linux, Mac).

  * maya 
  * max  
  * nuke
  * houdini

## img
Project independent images for buttons, icons and labels.

## lib  
Software independent scripts

   - **lib/apps**   
   software independent widgets (Save, Load ...)  

   - **lib/extern**   
   Additional 3rd party scripts (Python, Yaml)

## software
Software dependent scripts and icons.

  * maya 
  * max  
  * nuke
  * houdini