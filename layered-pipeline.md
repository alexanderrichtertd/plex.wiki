## Data Layering

How to create a new project and just overwrite the data/configuration files?

1. Copy _data_ folder from your main pipeline to your project.
> PATH: plex/data -> project/data

2. change the _data files_ to match your project (resolution, paths, ...)    
MUST CHANGE: pipeline.yml so the main pipeline is below the current. You can use $this command for the current path.

3. start your software from the project.
> PATH: project/data/exe


## Script Layering