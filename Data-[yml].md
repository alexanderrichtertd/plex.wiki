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

# lowercase: for list or ones (except: ENV)
> resolution:
>   - 2048
>   - 872
```

# config commands   
## !join
combines yml variables with strings

```python
# CREATE variable
&PROJECT D:/Dropbox/project_name

# USE variable  
!join [*PROJECT, /00_user]    
```

## !env
replaces the first variable with ENV_VAR.   
On multiple ENV_VAR it will return all paths divided by a semicolon.
```python
!env ['SOFTWARE_PATH', /scripts]   
"master/software/scripts;project/software/scripts"
```

## !env_first
replaces the first variable with the first ENV_VAR.   
On multiple ENV_VAR it will return just the first path.
```python
!env_first ['SOFTWARE_PATH', /scripts]   
"master/software/scripts"
```python