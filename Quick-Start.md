[![plex_01](https://user-images.githubusercontent.com/9514022/29426818-26f9b45e-8388-11e7-9323-a2b5b7746f13.PNG)](https://youtu.be/EtATYVFpBoE)

## Plex Pipeline - Tutorial
[00 - Introduction](https://youtu.be/gqRailvSmtw)   
[01 - Quick Start](https://youtu.be/EtATYVFpBoE)   
[02 - Add Plugin](https://youtu.be/QluO92LbPQ0)   
[03 - New Project](https://youtu.be/pLII1f0oJLw)   

[04 - Development Introduction](https://youtu.be/7S6PjIr6PBE)  
[05 - Development Configuration](https://youtu.be/uukQS8PGc6k) 

## FMX 2017 - Talk
[Video: Open Source Pipeline Talk](https://www.youtube.com/watch?v=_JC0AMYX_Bw)   


## 1. packages (download)
**DESKTOP APP**
- [Python 3](https://www.python.org/downloads)   
CHECK if installed correctly: Open console, type "python" and execute      

- [PySide 6](https://pypi.org/project/PySide6)   
(needed for arDesktop)

**INCLUDED** (lib/extern)
- [yaml](https://pypi.python.org/pypi/PyYAML)
- [Qt.py](https://raw.githubusercontent.com/mottosso/Qt.py/master/Qt.py)

## 2. setup
1. **Download** [Plex](https://github.com/alexanderrichtertd/plex) to your pipeline path

![download](https://user-images.githubusercontent.com/9514022/31459764-7106165c-aec4-11e7-850e-653d60c27078.jpg)

- Download ZIP    
or 
- `git clone https://github.com/alexanderrichtertd/plex.git plex`    (using the console with git installed)

2. **Copy** the _project template folder_ to your project path

3. **Set** your configurations:   
Set software versions, paths and the main project path.    
 - _config/project/default/project.yml_ (name, path, resolution, ...)
 - _config/project/default/ddc/maya.yml_ (software version ...)  


## 3. start software
execute software: _exe/windows/maya.bat_ (Maya | Nuke | Houdini | arDesktop)
> Tip: Add arDesktop to your OS startup and create shortcuts of the software executable.


## 4. create project
project template: plex/project
1. COPY and rename this folder to your project directory
2. ADD this path to _data/project/default/project.yml_ path


***

## Troubleshooting   

**"Windows cannot find 'pythonw'"** or **Maya/Nuke/... doesn't start.**   

![pythonw_error](https://user-images.githubusercontent.com/9514022/77765274-4f5d0180-703e-11ea-9e64-55af3218c9a3.png)   
Make sure that Python is installed correctly.
"_Add python.exe to Path_" has to be checked during the installation.    

**Alternative:** Add "C:\Python27;" to _System Properties/Environment Variables/System Variables/Path_   
![envpath_python](https://user-images.githubusercontent.com/9514022/77765317-613ea480-703e-11ea-8689-a12aae1027ab.png)

***

**Your path "is not recognized as an internal or external command ..."**    

![path_issues](https://user-images.githubusercontent.com/9514022/77765271-4e2bd480-703e-11ea-9c05-72514cb928a7.PNG)

The issue is with having spaces in your path (e.g. "_C:\Google Drive\Plex_").    

Usually quotes ("_path_") around the path solve this issue. Seems sometimes not be the case. The easiest solution is to move Plex to a location without spaces ... I know it is silly. Will add other solutions when I found them.