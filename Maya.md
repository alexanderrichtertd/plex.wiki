> **PATH**: software/maya/userSetup.py

**userSetup.py** sets up Maya during its start: adds menu, shelves, ...

## Setup, Rendersettings
> **DATA**: config/projects/default/maya.yml - ['SETUP']/['RENDERSETTINGS']


## DEFAULT SHELF
> **PATH**: software/maya/shelf   

![image](https://user-images.githubusercontent.com/9514022/77828952-f7e29280-711e-11ea-956e-fa02ff3ef89d.png)

[Example]

All shelves placed in this folder will be loaded for all pipeline user.

> **TIP**: 'READ-ONLY' avoids unwanted shelf overwrites (after closing Maya).

***

## GENERIC SHELF
> custom shelf path: data/project/default/dcc/maya.yml - ['SHELF']

``` python
# ADD a GEO shelf with one shelf button
SHELF:
  GEO:
    - cool_script: l='Some script', command='print("nothing")', dcc='', image='shelf_default.png'
```
> The header HEADER and FOOTER buttons will be loaded on ALL shelves.


