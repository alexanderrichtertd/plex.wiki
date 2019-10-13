[![plex_03](https://user-images.githubusercontent.com/9514022/29426820-26fdb978-8388-11e7-98a7-febf3887ce4d.PNG)](https://youtu.be/pLII1f0oJLw)

## Data Overwrite

Create a new project and and overwrite the data/configuration files.

1. Copy the _data and exe_ folder from your main pipeline to your project pipeline folder.
> EXAMPLE: Copy _plex/data_  to _$project/pipeline/data_

2. Edit and change the order of the project path in _pipeline.yml_ so the main pipeline is below the current ($this).   

3. change the _data configurations_ to match your project (name, resolution, paths, ...)    

```yaml
# data/pipeline.yml

# ORDER: top to bottom (local, project, master)
# if top doesnt exist: next
# use $this for current location
PATH:
    # 1.local (dev & debug)
    - sandbox: C:\sandbox

    # 2.project (production)
    - project: D:\project

    # 3.pipeline (master)
    - master:  $this # D:\plex
```

3. start your software from the project.
> EXAMPLE: $new_project/pipeline/exe


## Script Layering: Override and Add
You can override an existing script in your higher project by putting in the same folder as the sub pipeline.
- NEW: $project_path/plex/software/nuke/menu.py
- OLD: plex/software/nuke/menu.py
> The pipeline needs to have a higher priority: data/pipeline.yml - PATH
You can also just add new scripts to the your project which only can be used there.