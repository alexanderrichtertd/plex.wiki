> **Singleton**: Just one object of this class will be created.   

Main class which combines all the important classes in terms of information and setup.

```python
from tank import Tank

# Start Maya
Tank().start_software(software="maya", open_file="/servers/project/test.ma")


#*******************************************************************
# PROPERTIES

# GET software class
Tank().software

# GET user class
Tank().user

# GET user class
Tank().context

# GET logger
Tank().log


#*******************************************************************
# DATA

# GET all config data as dict
Tank().data

# GET project.yml
Tank().data_project

# GET current dcc/$software.yml
Tank().data_software

# GET script.yml
Tank().data_script

# GET notice.yml
Tank().data_notice
```