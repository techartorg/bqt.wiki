bqt creates a QApplication for you.
so no need to app._exec() to show your widgets. (this freezes Blender)

to access the QApplication you can use
```python
from PySide2 import QtWidgets

QtWidgets.QApplication.instance()
```