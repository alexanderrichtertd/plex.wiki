Set software ENV variables, holds current software variables, start software package and add software specific menus and functions.

```python
from software import Software
soft = Software('nuke').start_software()

#************************
# FUNCTIONS
def start_software()

@staticmethod
def add_menu(menu_node, new_command)
       
@staticmethod
def print_header(menu_data)

@staticmethod
def print_checked_header(text, content, func)
```