![console_feedback](https://user-images.githubusercontent.com/9514022/26878366-85159aa4-4b8d-11e7-8a22-8863274dbbe4.PNG)

> **PATH**: software/nuke/init.py and menu.py

**init.py** is started before Nuke starts and sets up settings, ...   
**menu.py** is started after Nuke starts and sets up menu, toolbar, ...

> **BATCH**: Batch settings MUST be in the init.py since menu.py will not be executed in batch mode.