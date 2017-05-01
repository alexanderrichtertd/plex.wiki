## PATHS
![script_dependencies](https://cloud.githubusercontent.com/assets/9514022/25559035/7ccf0f74-2d33-11e7-8a97-2137a2da996c.png)
Dependencies starts from the point in the pipeline where you start it. If you start at project level the local level will be ignored and everything missing on the project level will be compensate by the master level.   
Besides the master which needs to be complete, the other paths just need a fraction of the scripts to function properly adapting the scripts below them. 
(standard order)
- **master**: independent part which provides the main core
- **project**: project dependent pipeline with specific changes and settings
- **local**: development and test pipeline (before pushing into project or master)

> ATTENTION: User (e.g. data/user/$user/style.yml) can overwrite the project data (e.g. data/project/$project/style.yml).   
> VARIABLE: data/pipeline.yml - user_data

## data   
All configuration and logging data are saved here.
* **project**   
Stores all the configuration for the project (resolution, paths etc.)

  * **project.yml**   
  Project settings and paths.

  * **software.yml**   
  Software settings and paths.

  * **rules.yml**   
  Constants and naming rules.

  * **script.yml**   
  Script settings and paths.

  * **style.yml**   
  Basic styles.

* **user**  
Saves all the user data. (will be replaced with a data system like Shotgun & fTrack) [\[libUser\]](https://github.com/alexanderrichter/arProject/wiki/libUser).

  * **user.log**   
  Debug Loggings [\[libLog\]](https://github.com/alexanderrichter/arProject/wiki/libLog).

  * **user.yml**   
  User info and data.

  * **statistics.yml**   
  User statistics.

* **report**   
Saves report images while the report is saved in Git as Issue [\[libReport\]](https://github.com/alexanderrichter/arProject/wiki/libReport).   

* **pipeline.yml**   
Setup main (layered) PATHS and settings.

## lib  
script independent methods

- **lib/classes**   
independent classes (Users, Context)

- **lib/utils**   
Software independent widgets (Save, Load ...) are saved here.  

## img
Images for buttons, icons and labels

## software
  * maya, nuke, houdini
   
  * **utilities**    
  