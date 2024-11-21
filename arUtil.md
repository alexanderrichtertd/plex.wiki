> **PATH**: lib/apps/arUtil.py

Basic UI with standard functions to setup current and future apps. It allows to template parts, centralize them and avoids extra code.

![arutil](https://user-images.githubusercontent.com/9514022/31863123-4e6ca98e-b749-11e7-9828-95e61f72fb21.PNG)

![arutil_origin](https://user-images.githubusercontent.com/9514022/31863212-f4184694-b74a-11e7-97e2-63ef1d229d3a.png)

# How to use arUtil as UI template
Default UI and functions for new scripts with and without UI.

```python
import os

from Qt import QtWidgets, QtGui, QtCore

from tank import Tank
from arUtil import ArUtil


#*********************************************************************
# VARIABLE
TITLE = os.path.splitext(os.path.basename(__file__))[0]
LOG   = Tank().log.init(script=__name__)


#*********************************************************************
# CLASS
class NewScript(ArUtil):

    def __init__(self):
        super(NewScript, self).__init__()

        path_ui = ("/").join([os.path.dirname(__file__), "ui", __name__ + ".ui"])
        self.wgNewScript = QtUiTools.QUiLoader().load(path_ui)

        self.wgHeader.setWindowTitle(__name__)
        self.resize_widget(self.wgNewScript)
        self.wgHeader.layMain.addWidget(self.wgNewScript, 0, 0)

        self.wgNewScript.show()
```