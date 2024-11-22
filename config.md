![config_file](https://github.com/user-attachments/assets/1f6ee9c2-0120-41d5-a14b-c9c682df191e)

> plex_path File: config/pipeline.py

Setting pipeline, project and user configurations.

Use global and local variables:
```python
# LOCAL variables 
# !join to combine variable and string
project  : &PROJECT $pipeline/project
pipeline : !join [*PROJECT, /0_pipeline]

# GLOBAL variables from plex_path
$plex_path_variable

# example
$pipeline\project
```