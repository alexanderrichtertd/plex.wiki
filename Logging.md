![Logging](https://cloud.githubusercontent.com/assets/9514022/19410884/fe89dfbc-92f6-11e6-882d-4a03e1d74b3d.png)

> import os   
> import logging   
> import libLog  

> TITLE   = os.path.splitext(os.path.basename(__file__))[0]   
> LOG     = libLog.initLog(script=TITLE, level=logging.INFO)   

## DEBUGGIN
By changing `level=logging.INFO` to `level=logging.DEBUG` you change the current script into debug logging which saves its logs into your user directory:   
> `$user/pipeline_debug.log `   
> (WIN: C:\Users\Alex\pipeline_debug.log) 