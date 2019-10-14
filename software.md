> **Singleton**: Just one object of this class will be created.   



```python
# START software
# USE tank to get the current software class

from tank import Tank
Tank().start_software(software='maya', open_file='')
# Will use software/maya/maya_dcc.py which is a child of lib/software.py
```
## add_menu
generates menu informed by the config (software/$SOFTWARE/MENU)  

```python
def add_menu(menu_node, new_command) 
```
![generic_menu](https://user-images.githubusercontent.com/9514022/26878486-e95538ee-4b8d-11e7-9425-a6091a72c522.png)
![menu_config](https://user-images.githubusercontent.com/9514022/26878489-ec922756-4b8d-11e7-86b3-3404a63c4c74.PNG)

## print_header
partly hardcoded partly informed by the config (software)    

```python    
def print_header()
def print_checked_header(text, content, func)
```
![console_feedback](https://user-images.githubusercontent.com/9514022/26878366-85159aa4-4b8d-11e7-8a22-8863274dbbe4.PNG)