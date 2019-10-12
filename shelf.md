## DEFAULT SHELF
> **PATH**: plex/software/maya/shelf   

![shelf](https://user-images.githubusercontent.com/9514022/27769848-6c8673e6-5f33-11e7-845d-341df5552d9d.PNG)

All shelves placed in the shelf-folder will be loaded for all pipeline user.

> **TIP**: 'READ-ONLY' on the file avoids unwanted shelf overwrites (after closing Maya).

***

## GENERIC SHELF
> custom shelf path: data/project/§project/dcc/maya.yml

``` python
#
SHELF:
  GEO:
    - temp: l='Nothing', command='print("nothing")', dcc='', image='shelf_default.png'
```
> HEADER and FOOTER will be loaded on all shelves.