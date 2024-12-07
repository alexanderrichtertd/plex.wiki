> **PATH**: scripts/plugins/arNotice.py     

Popup to inform the user about success, warnings, problems and extra information.

![arnotice](https://user-images.githubusercontent.com/9514022/30782760-ae78cdfc-a138-11e7-936c-b4a72c4453ed.jpg)

```python
import arNotice

# set note
note = arNotice.Notice(title    = 's310_Halo_RIG_v004',
                       msg      = 'open this and this file',
                       user     = 'name', # optional
                       func     = 'LOAD',
                       img      = 'icon/load',
                       img_link = 'www.richteralexander.com')

# create note
arNotice.ArNotice(note)
```