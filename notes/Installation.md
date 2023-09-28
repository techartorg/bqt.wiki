

Choose your type of setup:
- (recommended) [[Install bqt addon]]
- (advanced) pip [[install bqt module]]
- (advanced) bqt contributors might want to install with [[setup bqt develop environment]].
⚠️ mac users need to install additional python modules, this is not yet automated. see [[mac-dependencies]]


Once bqt is running, create a test widget in Blender (from console, not Text Editor)
```python
import PySide2.QtWidgets
a = PySide2.QtWidgets.QMainWindow()
a.show()
```