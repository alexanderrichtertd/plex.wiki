[![plex_quickstart_vimeo](https://user-images.githubusercontent.com/9514022/29214667-85a7d60a-7ea8-11e7-977b-07ab7a174353.PNG)](https://vimeo.com/229461350)

> **PATH**: plex/software/$software/plugins   
> **ENV**: plex/data/project/default/software.yml

***

To add an extern plugin to your pipeline:
1. **Copy** the plugin files to the software plugin PATH.   

![tutorial_plugins01](https://user-images.githubusercontent.com/9514022/27806556-977fda34-603b-11e7-8985-5edc03c202d5.PNG)

2. **Add** the sub path to the plugin path in _software.yml_.

![tutorial_plugins02](https://user-images.githubusercontent.com/9514022/27806486-1f34571c-603b-11e7-8c6a-6f60576a4b91.PNG)

> **TIP**: read the plugin installation instruction :P

```yml
# ADD sub plugins path for maya
MAYA_PLUG_IN_PATH:
     - !env_first [SOFTWARE_PATH, /plugins]
     - !env_first [SOFTWARE_PATH, /plugins/Arnold]

# ADD additional environment variables
ARNOLD_PLUGIN_PATH:
     - !env_first [SOFTWARE_PATH, /plugins/Arnold/shaders]

```
   