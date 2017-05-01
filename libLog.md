![Logging](https://cloud.githubusercontent.com/assets/9514022/19410899/44f17ad2-92f7-11e6-90e9-70a454864452.png)

Tracking of the scripts process written into _console_ (info) and _user.log_ (debug) files.

### IMPORT
Add this snippet into your script to use the pipeline log system. 
```python
import os   
import libLog  

TITLE = os.path.splitext(os.path.basename(__file__))[0]   
LOG   = libLog.initLog(script=TITLE)
```
  
### USE
The logging system is adapted from the python logging with custom settings.      
```python
LOG.info/debug/warning/critical(STRING)   
LOG.error(STRING, exc_info=True)
```

LOG.info(console) - inform the user about processes   
LOG.debug(log file) - informations to debug

> `$pipeline/data/user/$user/$user.log`   
> WINDOWS: $pipeline\data\user\arichter\arichter.log     
