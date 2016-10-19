Handles file and folder search, open and creation.

```python
import libFileFolder

# @BRIEF  creates a folder, checks if it already exists, 
#         creates the folder above if the path is a file
VOID createFolder(STRING path)

# @BRIEF  opens folder even if file is given
STRING openFolder(STRING path)


# @BRIEF  get a file/folder list with specifics
#
# @PARAM  path str.
#         fileType str/strList. "*.py"
#         extension bool. True:[name.py] False:[name]
#         exclude str/strList. "__init__.py" | "__init__" | ["btnReport48", "btnHelp48"]
#
# @RETURN stringList.
STRING[] getFileList(STRING path, 
                     STRING fileType='*', 
                     BOOLEAN extension=False, 
                     STRING exclude='*')


# @BRIEF  GET ALL subfolders in the path
STRING[] getDeepFolderList(STRING path)
```
