Common functions

```python
import pipefunc

# OPEN web browser
# data/project/$project/project.yml - HELP
pipefunc.help(name='report')

# decorator: return function duration time
@pipefunc.get_duration
def test():
    print("test")

# CREATES a folder, checks if it already exists, 
# CREATES the folder above if the path is a file
pipefunc.create_folder(path)

# @BRIEF  opens folder even if file is given
pipefunc.open_folder(path)

# GET a file/folder list with specifics
#
# @PARAM  path str.
#         fileType str/strList. "*.py"
#         extension bool. True:[name.py] False:[name]
#         exclude str/strList. "__init__.py" | "__init__" | ["btnReport48", "btnHelp48"]
pipefunc.get_file_fist(path,   
                     fileType='*',   
                     extension=False,   
                     exclude='*')

# GET all sub folders in the path
pipefunc.get_deep_folder_list(path)
```