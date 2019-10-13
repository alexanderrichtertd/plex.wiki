> **PATH**: software/maya/userSetup.py

**userSetup.py** sets up Maya during its start: adds menu, shelves, ...

## Menu, Shelf, Setup, Rendersettings
> **DATA**: data/project/$project/maya.yml - ['MENU']/['SHELF']/['SETUP']/['RENDERSETTINGS']

The menu and shelf will be added from _maya.yml_. It is possible to change its appearance in every project without changing the code. You can also modify the scene setup and rendersettings inside this configuration file.

> **WARNING**: Adding menu items to the code (_userSetup.py_) instead of the data file (_maya.yml_) adds them to all projects.

