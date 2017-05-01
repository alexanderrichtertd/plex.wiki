![pipelining](https://cloud.githubusercontent.com/assets/9514022/24501789/4d818878-154b-11e7-9565-9b8cc4dc62c6.png)

> * a pipeline is an agreement
> * help to focus on your TASK
> * changes & evolves
> * can´t replace communication   
> (but can minimize unnecessary ones)


## **SSTP**
* simple (code, user/script understanding)
* smart (small but surprisingly easy)
* transparent (you know what you use)
* performance (fast loading & execution - no one should wait)


## **DEVELOPMENT**

* **[PEP8](https://www.python.org/dev/peps/pep-0008/)**

* **performance**
  * optimized core scripts
  * git for script & plugin versioning
  * script baked instead of configs
    * logging
  * just two config layer (project & user)
  * one OS at a time (no multi-OS)

* **reuse**
  * libraries
  * parent
  * ui

* **independent**
  * size
  * project
  * relative paths
  * software (maya, nuke, houdini ...) 
  * OS (windows, linux, mac)

* **scripts**
  * **data** - project dependent
  * **lib** - indepentend scripts
  * **img** - indepentend script images
  * **software** - software dependent scripts

* **UI**
  * **Placement**    
    UI files are always in a folder after the script (ui/script.ui)
  * **Usability**    
    As much care as goes into the process should go into handling it.
  * **Style**    
    Is consistent through all scripts and static style is defined inside the ui file.
  * **Parenting**    
    _One ui to rule them all_ which adds basic functions and rules.
  * **simple & consistent**    
    Always same looking and handling
  * **keyboard driven**    
    RETURN: Accept, ESC: Close
  * **important** must be first selected
  * **intuitive**
  * **less is more** in terms of interaction

* **updates**
  * patch day (once a week or month)
  * not before away time (weekends, evening holidays)
  * transparent of what and when (patch day, logs, popups)

* **versioning**
  * data - software version (Maya 2017, NukeX 10.5)
  * git  - scripts, plugins (no path redirecting)

* **understandable**
  * structure
  * readability before complexity
  * tooltips and help
  * default ui

* **closed modular** 
  * add | change | delete without breaking
  * can't exclude parts full functionaly

* **specific before general**
  * project data before pipeline 
  * user data before project (overwritable)

* **explicit over implicit**
  * ```libImg.getImg() (instead getImgPath())```
  * ```from PySide import QtGui (instead *)```

* **entertainment**
  * achievement
  * surprise (quotes)
  * hints (of how to use)

## RIGHTS
The rights provide different ways of changing settings in the pipeline and helping define what is important or not for the different departments.
- **admin** (super): project independent admin.
   - king of the hill (all projects)
- **pipeline** (admin): project dependent admin + development extras
   - change project, personal, pipeline settings
- **production** (admin): project dependent admin
   - change project, personal settings
- **user**: restricted access
   - change personal settings