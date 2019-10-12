[![plex_01](https://user-images.githubusercontent.com/9514022/29426818-26f9b45e-8388-11e7-9323-a2b5b7746f13.PNG)](https://youtu.be/EtATYVFpBoE)

## 1. packages (download)
**DESKTOP APP**
- [Python 2.7](https://www.python.org/downloads) (need install)       
Add your Python path to the environment variable PATH    
e.g PATH: C:\Python27;    
CHECK: open console and type in "python"
If Python 2.7.xxx shows up you are good.

**INCLUDED** (lib/extern)
- [PySide](https://pypi.python.org/pypi/PySide)
- [yaml](https://pypi.python.org/pypi/PyYAML)
- [Qt.py](https://raw.githubusercontent.com/mottosso/Qt.py/master/Qt.py)

## 2. setup
1. **Download** [Plex](https://github.com/alexanderrichtertd/plex) to your pipeline path

![download](https://user-images.githubusercontent.com/9514022/31459764-7106165c-aec4-11e7-850e-653d60c27078.jpg)

- Download ZIP    
or 
- `git clone https://github.com/alexanderrichtertd/plex.git plex` (using _git bash console_)

2. **Copy** the project template from _plex/project_ to your project path

3. **Set** your configuration:
To make it YOUR project you have to set software version and project paths.    
 - _data/project/default/project.yml_ (name, path, resolution, ...)
 - _data/project/default/ddc/maya.yml_ (software version ...)  


## 3. start software
execute software: _exe/windows/maya.bat_ (Maya | Nuke | Houdini | arDesktop)
> Tip: Add arDesktop to your OS startup    
> create shortcuts of the software exe