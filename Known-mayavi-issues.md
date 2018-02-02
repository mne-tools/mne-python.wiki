
### Error
```py
ValueError: API 'QDate' has already been set to version 1
```
### Solution
Run this two lines before anything else.
```py
from pyface.qt import QtGui, QtCore
%matplotlib qt
```