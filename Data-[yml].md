### [data] 
**pipeline.yml** - settings & paths for pipeline    

### [data/project/$project]   
**project.yml** - settings & paths for project   
**software.yml** - settings & paths for software   
**scripts.yml** -settings & paths for scripts   

### [data/user/$user]   
**user.yml** - informations and settings for the user   
**project.yml** - overwrite the project settings (if available in pipeline.yml)   


# Guideline
UPPERCASE: for dictonarys   
> MAYA:   
>   path: C:/Program Files/Autodesk/Maya2017/maya.exe    
>   version: 2017

lowercase: for list or ones (except: ENV)
> resolution:
>   - 2048
>   - 872


# Commands   
lib/libData
## !join
Combines yml variables with strings.

> path: &PROJECT D:/Dropbox/arPipeline   
> user: !join [*PROJECT, /00_user]    


## !env
Replaces first variable with ENV_VAR.   
On multiple ENV_VAR it will return all paths divided by a semicolon.
> !env ['SOFTWARE_PATH', /scripts]   
> "master/software/scripts;project/software/scripts"