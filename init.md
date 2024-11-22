![console_feedback](https://user-images.githubusercontent.com/9514022/26878366-85159aa4-4b8d-11e7-8a22-8863274dbbe4.PNG)

> **PATH**: software/nuke/init.py and menu.py

**init.py** is started before Nuke starts and sets up settings, ...   
**menu.py** is started after Nuke starts and sets up menu, toolbar, ...

> **BATCH**: Batch settings MUST be in the init.py since menu.py will not be executed in batch mode.

> **PATH**: software/nuke/gizmos   
All gizmos placed in the gizmos-folder will be loaded in the toolbar.

![generic_menu](https://user-images.githubusercontent.com/9514022/26878486-e95538ee-4b8d-11e7-9425-a6091a72c522.png)


***

## arWrite   
  
> **PATH**: software/nuke/gizmos/arWrite.gizmo   
> **SCRIPT**: software/nuke/scripts/write_node.py

![arwrite_result](https://user-images.githubusercontent.com/9514022/27688221-2021f288-5cda-11e7-94c6-e13569d80648.png)

arWrite is an advanced Write node.   

- [x] **Paths**
 - project path
 - different formats (exr, jpg, tif)
 - status (preViz, postViz, ...)
- [x] **Settings**
 - resolution
 - ratio
 - frame range
- [x] **Render Modes**
 - renderthreads (extern)
 - renderfarm
 - local
- [x] **Meta Data**
 - meta data (project, path, resolution, fps, time, frame, user)
 - comment
 - status
- [x] **Publish**
 - saves a copy into the publish folder
- [x] **Extras**
 - open render folder
 - open render in RV
 - setup meta info
