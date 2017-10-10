[![plex_01](https://user-images.githubusercontent.com/9514022/29426818-26f9b45e-8388-11e7-9323-a2b5b7746f13.PNG)](https://youtu.be/EtATYVFpBoE)

## 1. dependencies (download)
- [Python 2.7](https://www.python.org/downloads/)
- [Yaml](https://pypi.python.org/pypi/PyYAML)
- [Qt.py](https://raw.githubusercontent.com/mottosso/Qt.py/master/Qt.py)
- [PySide](https://pypi.python.org/pypi/PySide)

> Use [pip](https://pypi.python.org/pypi/pip) (package manager) for an easy install.
```cmd
python get-pip.py
pip install -U PySide
pip install pyyaml
```

> Qt.py allows Plex to be PySide1/2 and PyQt4/5 independent.   
> Just copy the Qt.py file into lib/extern

## 2. setup
1. **Download** [Plex](https://github.com/richteralexander/plex) to your pipeline path
- Download ZIP    
or 
- `git clone https://github.com/richteralexander/plex.git plex` (using _git bash console_)
2. **Download** and **copy** the [project](https://github.com/richteralexander/arProject) structure to your project path

3. **Set** your configuration:    
 - _plex/data/project/default/project.yml_ (name, path, resolution, ...)
 - _plex/data/project/default/software.yml_ (software version ...)  


## 3. start software
execute software: plex/exe (Maya | Nuke | Houdini | arDesktop)
> Tip: Add arDesktop to your OS startup    
> create shortcuts: _plex/exe/maya.bat_

***

## 4. project pipeline [advanced]
1. copy **plex/data** to **$project/pipeline/data** path    
2. set $project/pipeline & plex PATHs: _plex/data/pipeline.yml_   
3. set $project path: _$project/pipeline/data/project/default/project.yml_    
4. To overwrite scripts in the project pipeline: create the folder and file at the same path location.
- plex/software/maya/menu.py
- project/pipeline/software/maya/menu.py