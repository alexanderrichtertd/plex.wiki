Handles file and folder search, open and creation.

```python
# @BRIEF  creates a folder, checks if it already exists, 
#         creates the folder above if the path is a file
void createFolder(STRING path)

# @BRIEF  opens folder even if file is given
string openFolder(STRING path)


# @BRIEF  get a file/folder list with specifics
#
# @PARAM  path str.
#         fileType str/strList. "*.py"
#         extension bool. True:[name.py] False:[name]
#         exclude str/strList. "__init__.py" | "__init__" | ["btnReport48", "btnHelp48"]
#
# @RETURN stringList.
string[] getFileList(STRING path, 
                     STRING fileType='*', 
                     BOOLEAN extension=False, 
                     STRING exclude='*')


# @BRIEF  GET ALL subfolders in the path
string[] getDeepFolderList(STRING path)
```
