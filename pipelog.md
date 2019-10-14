![Logging](https://cloud.githubusercontent.com/assets/9514022/19410899/44f17ad2-92f7-11e6-90e9-70a454864452.png)

> LOG File: data/user/$user/$user.log   
> WINDOWS: data\user\arichter\arichter.log     

Tracking the script processes printing it into the _console_ (info) and _$user.log_ (debug) files.

### IMPORT
Add this snippet into your script to use the pipeline log system. 
```python
import os   
from tank import Tank


#*********************************************************************
# VARIABLE
TITLE = os.path.splitext(os.path.basename(__file__))[0]   
LOG   = Tank().log.init(script=TITLE)
```
  
### USE
The logging system is adapted from the python logging with custom settings.      
```python
LOG.info/debug/warning/critical(STRING) # console  - inform the user about processes      
LOG.error(STRING, exc_info=True)        # log file - debug information
```