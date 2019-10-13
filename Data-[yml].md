### [data] 
**pipeline.yml** - Settings and paths for the pipeline    

### [data/project/$project]   
**project.yml** - Settings and paths for the project (rigging, lighting, ...)
**scripts.yml** - Settings and paths for the scripts (arSave, arLoad, ...)   
**notice.yml** - Popup messages for information, warning and errors  
**dcc/maya.yml** - Settings & paths for the software (menu, shelf, open, save)

### [data/user/$user]   
**$user.yml** - User settings
**$user.stats** - User statistics
**user.log** - User loggings

**Overwrite project settings per user:**
**project.yml** - If allowed in pipeline.yml this user will use his custom settings.   

```python
# Guideline
# UPPERCASE: for dictionary   
> MAYA:   
>   path: C:/Program Files/Autodesk/Maya2017/maya.exe    
>   version: 2017

# lowercase: For lists or ones (except: ENV)
> resolution:
>   - 2048
>   - 872
```

# environment 
- OS, PYTHON_VERSION
- PIPELINE_PATH    
***
- DATA_PATH, DATA_USER_PATH
- IMG_PATH
- LIB_PATH, UTILS_PATH
- DATA_PATH, DATA_PROJECT_PATH, DATA_USER_PATH
- SOFTWARE, SOFTWARE_PATH, SOFTWARE_VERSION   
***
- PROJECT_NAME, PROJECT_PATH   

# config commands   
## !join
Combines yml variables with strings.

```
# CREATE variable
&PROJECT D:/Dropbox/project_name

# USE variable  
!join [*PROJECT, /00_user]    
```

## !env
Replaces the variable with the environment variables.   
On multiple environment variables it will return all paths divided by a semicolon.
```
# Use
!env ['SOFTWARE_PATH', /scripts] 

# Result  
"master/software/scripts;project/software/scripts"
```

## !env_first
Replaces the variable with the environment variables.   
```
# Use
!env_first ['SOFTWARE_PATH', /scripts]  

# Result  
"master/software/scripts"
```