![dependencies](https://cloud.githubusercontent.com/assets/9514022/25559029/68275e50-2d33-11e7-8e1d-e0526431d035.png)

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

  * **software.yml**   
  Software settings and paths

  * **rules.yml**   
  constants and naming rules

  * **script.yml**   
  script settings and paths

  * **style.yml**   
  script styles

* **user**  
saves all the user data \[libUser\]

  * **user.log**   
  userbasd bebug loggings [\[libLog\]](https://github.com/alexanderrichter/plex/wiki/libLog)

  * **user.yml**   
  user info and data

  * **statistics.yml**   
  user statistics

* **report**   
saves report images while the report is saved in Git as Issue \[libReporter\]   

* **pipeline.yml**   
setups main (layered) PATHS and settings

## lib  
independent scripts

   - **lib/classes**   
   independent classes (users, context)

   - **lib/utils**   
   software independent widgets (Save, Load ...)  

## img
independent images for buttons, icons and labels

## software
software dependent scripts

  * maya 
  * nuke
  * houdini  