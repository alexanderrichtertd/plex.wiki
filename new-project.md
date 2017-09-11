[![plex_03](https://user-images.githubusercontent.com/9514022/29426820-26fdb978-8388-11e7-98a7-febf3887ce4d.PNG)](https://youtu.be/pLII1f0oJLw)


## Data Overwrite

How to create a new project and just overwrite the data/configuration files?

1. Copy _data_ folder from your main pipeline to your project.
> PATH: _plex/data_ copy to _$project/pipeline/data_

2. change the _data files_ to match your project (resolution, paths, ...)    
Add the project path to _pipeline.yml_ so the main pipeline is below the current.   
> You can use _$this_ command for the current path.

```yaml
# plex/data/pipeline.yml

PATH:
    # 1.local (dev & debug)
    - C:\sandbox
    # 2.project (production)
    - $this
    # 3.pipeline (master)
    - D:\plex
```

3. start your software from the project.
> PATH: $project/pipeline/exe


## Script Layering
Copy the script you want to overwrite in the higher pipeline on the same relative location with the same name.   
- new: $project_path/plex/software/nuke/init.py
- old: plex/software/nuke/init.py
> The overwriting pipeline needs to have a higher priority: data/pipeline.yml/PATH