Common functions

```python
import pipefunc

# Open webbrowser
# data/project/$project/project.yml - HELP
pipefunc.help(name='report')

# decorator: return function duration time
pipefunc.get_duration(func)

# @BRIEF  creates a folder, checks if it already exists, 
#         creates the folder above if the path is a file
pipefunc.create_folder(path)

# @BRIEF  opens folder even if file is given
pipefunc.open_folder(path)

# @BRIEF  get a file/folder list with specifics
#
# @PARAM  path str.
#         fileType str/strList. "*.py"
#         extension bool. True:[name.py] False:[name]
#         exclude str/strList. "__init__.py" | "__init__" | ["btnReport48", "btnHelp48"]
pipefunc.get_file_fist(STRING path, 
                     STRING fileType='*', 
                     BOOLEAN extension=False, 
                     STRING exclude='*')

# @BRIEF  GET ALL subfolders in the path
pipefunc.get_deep_folder_list(path)
```