Helps with common functions.

```python
import pipefunc

# Open webbrowser
# data/project/$project/project.yml - HELP
def help(STRING name = '')

# decorator: return function duration time
STRING get_duration(func)


# @BRIEF  creates a folder, checks if it already exists, 
#         creates the folder above if the path is a file
VOID create_folder(STRING path)


# @BRIEF  opens folder even if file is given
STRING open_folder(STRING path)


# @BRIEF  get a file/folder list with specifics
#
# @PARAM  path str.
#         fileType str/strList. "*.py"
#         extension bool. True:[name.py] False:[name]
#         exclude str/strList. "__init__.py" | "__init__" | ["btnReport48", "btnHelp48"]
STRING[] get_file_fist(STRING path, 
                     STRING fileType='*', 
                     BOOLEAN extension=False, 
                     STRING exclude='*')


# @BRIEF  GET ALL subfolders in the path
STRING[] get_deep_folder_list(STRING path)
```