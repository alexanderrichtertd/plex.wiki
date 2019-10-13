[![plex_02](https://user-images.githubusercontent.com/9514022/29426819-26fc33f0-8388-11e7-97b9-305a0e9f3a87.PNG)](http://youtu.be/QluO92LbPQ0?a)

> **TIP**: read the plugin installation instruction :P

***

To add an external plugin to your pipeline:
1. **Copy** the plugin files to the software plugin PATH.   
> **PATH**: software/$software/plugins   

![tutorial_plugins01](https://user-images.githubusercontent.com/9514022/27806556-977fda34-603b-11e7-8985-5edc03c202d5.PNG)

2. **Add** the sub path to the plugin path in _software.yml_.
> **ENV**: data/project/default/dcc/$software.yml (add your environment variable here)

![tutorial_plugins02](https://user-images.githubusercontent.com/9514022/27806486-1f34571c-603b-11e7-8c6a-6f60576a4b91.PNG)

### Additions
```yml
# ADD sub plugin paths in maya.yml
# env_first takes the first in your ENV
MAYA_PLUG_IN_PATH:
     - !env_first [SOFTWARE_PATH, /plugins]
     - !env_first [SOFTWARE_PATH, /plugins/Arnold]

# ADD additional environment variables
ARNOLD_PLUGIN_PATH:
     - !env_first [SOFTWARE_PATH, /plugins/Arnold/shaders]

```
   