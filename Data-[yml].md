### [data] 
**pipeline** - settings & paths for the pipeline    

### [data/project/$project]   
**project** - settings & paths for the project   
**software** - settings & paths for the software   
**scripts** -settings & paths for the scripts   

### [data/user/$user]   
**user** - informations and settings for the user   
**project** - means an overwrite of the project settings (if set in pipeline.yml)   


# Guideline
UPPERCASE: for dictonarys   
> MAYA:   
>   path: C:/Program Files/Autodesk/Maya2017/maya.exe    
>   version: 2017

lowercase: for list or ones (except: ENV)
> resolution:
>   - 2048
>   - 872


# config commands   
## !join
combines yml variables with strings

> path: &PROJECT D:/Dropbox/arPipeline   
> user: !join [*PROJECT, /00_user]    


## !env
replaces the first variable with ENV_VAR.   
On multiple ENV_VAR it will return all paths divided by a semicolon.
> !env ['SOFTWARE_PATH', /scripts]   
> "master/software/scripts;project/software/scripts"

## !env_first
replaces the first variable with the first ENV_VAR.   
On multiple ENV_VAR it will return just the first path.
> !env_first ['SOFTWARE_PATH', /scripts]   
> "master/software/scripts"