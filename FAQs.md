# ISSUES
### **"Windows cannot find 'pythonw'"** or **Maya/Nuke/... doesn't start.**   

![pythonw_error](https://user-images.githubusercontent.com/9514022/77765274-4f5d0180-703e-11ea-9e64-55af3218c9a3.png)   
Make sure that Python is installed correctly.
"_Add python.exe to Path_" has to be checked during the installation.    

**Alternative:** Add "C:\Python27;" to _System Properties/Environment Variables/System Variables/Path_   
![envpath_python](https://user-images.githubusercontent.com/9514022/77765317-613ea480-703e-11ea-8689-a12aae1027ab.png)

***

### **Your path "is not recognised as an internal or external command ..."**   

![path_issues](https://user-images.githubusercontent.com/9514022/77765271-4e2bd480-703e-11ea-9c05-72514cb928a7.PNG)

The issue is with having spaces in your path (e.g. "_C:\Google Drive\Plex_").   
Usually quotes ("_path_") around the path solve this issue. Seems sometimes not be the case. The easiest solution is to move Plex to a location without spaces ... I know it is silly. Will add other solutions when I found them.

***

# GENERAL
**Plex?**   
Pipeline Lex (lex, legis [lat.] = law): Pipeline Law 

**No parallel multiple OS?**   
It is important that this pipeline works on all OS but not at the same time.
A mixture of OS is rare in a deeper sense since it doubles the pipeline complexity.   

**Why yaml files?**   
They are much easier to read and edit by hand.


# SCRIPTS
**Git for script & plugin versioning control?**   
Git is an advanced system for tracking and versioning. There is no need to reinvent the wheel.


# UI
**Why are there (mostly) no CANCEL buttons?**   
ESC und X do the same trick. It uses code and UI space.   
Cancel is for canceling processes.
