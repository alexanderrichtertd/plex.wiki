![Logging](https://cloud.githubusercontent.com/assets/9514022/19410899/44f17ad2-92f7-11e6-90e9-70a454864452.png)

# LOG
Get a tracking of the scripts written into _.log_ files.

### IMPORT
Add this snippet into your script to use the pipeline log system. 
```python
import os   
import libLog  

TITLE = os.path.splitext(os.path.basename(__file__))[0]   
LOG   = libLog.initLog(script=TITLE)
```
  
### USE
The logging system is adapted from the python logging with custom settings and additions.      
```python
LOG.info/debug/warning/critical(STRING)   
LOG.error(STRING, exc_info=True)
```

# DEBUG
The path to the log files is in the data folder in dependence of the software and script you are using:
> `$pipeline/data/$software/$script.log`   
> WINDOWS: $pipeline\data\maya\saveScript.log     

By changing `level=logging.INFO` to `level=logging.DEBUG` you change the current script into debug logging which saves its logs into your user directory:   
> `$user/pipeline_debug.log`   
> WINDOWS: C:\Users\Alex\pipeline_debug.log