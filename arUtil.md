> **PATH**: plex/lib/utils/arUtil.py

![arutil](https://cloud.githubusercontent.com/assets/9514022/25595303/8c669762-2ec4-11e7-9cb8-f21576c94033.png)

Default UI and functions for new scripts with and without UI.

```python
import os

from PySide import QtGui, QtCore, QtUiTools

import libLog
from arUtil import ArUtil

#*********************************************************************
# VARIABLE
TITLE = os.path.splitext(os.path.basename(__file__))[0]
LOG   = libLog.init(script=TITLE)


#*********************************************************************
# CLASS
class NewScript(ArUtil):

    def __init__(self):
        super(NewScript, self).__init__()

        path_ui = ("/").join([os.path.dirname(__file__), "ui", TITLE + ".ui"])
        self.wgNewScript = QtUiTools.QUiLoader().load(path_ui)

        self.wgHeader.setWindowTitle(TITLE)
        self.resize_widget(self.wgNewScript)
        self.wgHeader.layMain.addWidget(self.wgNewScript, 0, 0)

        self.wgNewScript.show()
```