## DEFAULT SHELF
> **PATH**: software/maya/shelf   

![arshelf](https://cloud.githubusercontent.com/assets/9514022/17834413/5cf0f574-673f-11e6-982a-cbd7a0a30833.png)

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