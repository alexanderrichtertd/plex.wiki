> **Singleton**: Just one object of this class will be created.   

Set software ENV variables, holds current software variables, start software package and add software specific menus and functions.

```python
from software import Software
soft = Software.setup('nuke')
soft.start()

#************************
# FUNCTIONS
def setup(STR software)
def add_env()

#************************
def start(STR open_file)

def add_menu(menu_node, new_command)
    
def print_header(menu_data)
def print_checked_header(text, content, func)
```
## add_menu
generates menu informed by the config (software/$SOFTWARE/MENU)  
  
![generic_menu](https://user-images.githubusercontent.com/9514022/26878486-e95538ee-4b8d-11e7-9425-a6091a72c522.png)
![menu_config](https://user-images.githubusercontent.com/9514022/26878489-ec922756-4b8d-11e7-86b3-3404a63c4c74.PNG)

## print_header
partly hardcoded partly informed by the config (software)    

![console_feedback](https://user-images.githubusercontent.com/9514022/26878366-85159aa4-4b8d-11e7-8a22-8863274dbbe4.PNG)