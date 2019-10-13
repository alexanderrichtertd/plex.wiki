## DEFAULT SHELF
> **PATH**: software/maya/shelf   

![shelf](https://user-images.githubusercontent.com/9514022/27769848-6c8673e6-5f33-11e7-845d-341df5552d9d.PNG)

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