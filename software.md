> **Singleton**: Just one object of this class will be created.   

Software template parented by all DCC packages. Creates basic functions which are overwritten per software package. 

> **DCC_PATH**: software/$software/$software_dcc.py   

```python
# START software
from tank import Tank

# USE tank to get the current software class
Tank().start_software(software='maya', open_file='')
# Will use software/maya/maya_dcc.py which is a child of lib/software.py
```
## add_menu
Generates menu from the config (dcc/$software/MENU).  

```python
# EXAMPLE: dcc/maya.yml
MENU:
  - Save: menuItem(p="{}", l='Save', c='import arSave; arSave.start()')
```
![generic_menu](https://user-images.githubusercontent.com/9514022/26878486-e95538ee-4b8d-11e7-9425-a6091a72c522.png)
![menu_config](https://user-images.githubusercontent.com/9514022/26878489-ec922756-4b8d-11e7-86b3-3404a63c4c74.PNG)

## print_header
Informs the user about changes and implementations at the software start.

```python    
def print_header()
def print_checked_header(content, func)
```
![console_feedback](https://user-images.githubusercontent.com/9514022/26878366-85159aa4-4b8d-11e7-8a22-8863274dbbe4.PNG)