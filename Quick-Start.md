## 1. dependencies
- [Yaml](https://pypi.python.org/pypi/PyYAML)
- [PySide](https://pypi.python.org/pypi/PySide)

> Use [pip](https://pypi.python.org/pypi/pip) (package manager) for an easy install.

## 2. pipeline and project
1. **Download** and **Copy** pipeline to your pipeline path
2. **Download** and **Copy** [project](https://github.com/richteralexander/arProject) to your project path


## 3. master pipeline
1. set pipeline PATHs: _$pipeline/data/pipeline.yml_  
2. set project data: _$pipeline/data/project/default/..._ 
 - project.yml
 - software.yml  

## 4. project pipeline
1. copy **$pipeline/data** to **$project/pipeline/data** path    
2. set $project/pipeline PATHs: _$pipeline/data/pipeline.yml_   
3. set $project path: _$pipeline/data/project/default/project.yml_    
4. create folder and file at the same path location to overwrite the master scripts

## 5. start software
1. create shortcuts: $pipeline/data/exe    
2. execute software (Maya | Nuke | Houdini | arDesktop)
> Tip: Add arDesktop to your OS startup