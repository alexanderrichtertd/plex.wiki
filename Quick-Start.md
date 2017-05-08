## 1. dependencies
- [Python 2.7](https://www.python.org/downloads/)
- [Yaml](https://pypi.python.org/pypi/PyYAML)
- [PySide](https://pypi.python.org/pypi/PySide)

> Use [pip](https://pypi.python.org/pypi/pip) (package manager) for an easy install.


## 2. setup
1. **Download** and **copy** plex to your (master) pipeline path
2. **Download** and **copy** [project](https://github.com/richteralexander/arProject) to your project path


## 3. master pipeline
1. set pipeline PATHs: _$pipeline/data/pipeline.yml_  
2. set project data: _$pipeline/data/project/default/..._ 
 - project.yml
 - software.yml  


## 4. start software
1. create shortcuts: $pipeline/data/exe    
2. execute software (Maya | Nuke | Houdini | arDesktop)
> Tip: Add arDesktop to your OS startup

***

## 5. project pipeline [advanced]
1. copy **$pipeline/data** to **$project/pipeline/data** path    
2. set $project/pipeline PATHs: _$pipeline/data/pipeline.yml_   
3. set $project path: _$pipeline/data/project/default/project.yml_    
4. To overwrite scripts in the project: create the folder and file at the same path location