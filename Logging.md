![Logging](https://cloud.githubusercontent.com/assets/9514022/19410899/44f17ad2-92f7-11e6-90e9-70a454864452.png)

> import os   
> import logging   
> import libLog  

> TITLE   = os.path.splitext(os.path.basename(__file__))[0]   
> LOG     = libLog.initLog(script=TITLE, level=logging.INFO)   

## DEBUGGIN
By changing `level=logging.INFO` to `level=logging.DEBUG` you change the current script into debug logging which saves its logs into your user directory:   
> `$user/pipeline_debug.log `   
> (WIN: C:\Users\Alex\pipeline_debug.log) 