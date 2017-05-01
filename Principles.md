![pipelining](https://cloud.githubusercontent.com/assets/9514022/24501789/4d818878-154b-11e7-9565-9b8cc4dc62c6.png)

> * a pipeline is an agreement
> * help to focus on your TASK
> * change and evolve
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
  * no parallel multi OS

* **reuse**
  * libraries
  * parenting
  * UI

* **independent**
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
    UI files are in a folder after the script (ui/script.ui)
  * **Usability**    
    As much care as goes into the process should go into handling it.
  * **Style**    
    Is consistent through all scripts and static style is defined inside the UI file.
  * **Parenting**    
    arUtil: _One ui to rule them all_ which adds basic functions and rules.
  * **simple & consistent**    
    Always same looking and handling
  * **keyboard driven**    
    RETURN: Accept | ESC: Close
  * **important** must be first selected
  * **intuitive**
  * **less is more** in terms of interaction

* **code updates**
  * patch day (once a week/month)
  * not before away time (weekends, evening holidays)
  * transparent update (clear day, logs, update popups)

* **versioning**
  * data - software version (Maya 2017, NukeX 10.5)
  * git  - scripts, plugins (no path redirecting)

* **understandable**
  * structure
  * readability before complexity
  * tooltips & help
  * default UI & functions

* **closed modular** 
  * add | change | delete without breaking
  * can't exclude parts full functional

* **specific before general**
  * project data before pipeline 
  * user data before project (overwritable)

* **explicit over implicit**
  * ```libImg.get_data() (instead get_data())```
  * ```from PySide import QtGui (instead *)```

* **extras**
  * achievement
  * surprise (quotes)
  * hints (of how to use)
  * instant help

## RIGHTS
Rights provide different ways of changing settings in the pipeline. They help define the importants for the different departments.
- **admin** (super): project independent admin.
   - king of the hill (all projects)
- **pipeline** (admin): project dependent admin + development extras
   - change project, personal, pipeline settings
- **production** (admin): project dependent admin
   - change project, personal settings
- **user**: restricted access
   - change personal settings