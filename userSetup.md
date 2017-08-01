> **PATH**: plex/software/maya/userSetup.py

**userSetup.py** sets up Maya after its start: adds menu, shelves, ...

## Menu
> **PATH**: plex/software/maya/userSetup.py   
> **DATA**: $project/data/project/$project/software.yml - ['SOFTWARE']['MENU']

The menu will be added from _software.yml_. So it is possible to change its appearance in every project without changing the code.

> **CAUTION**: Adding menu items to the code (_userSetup.py_) instead of the data file (_software.yml_) adds them to all projects.

