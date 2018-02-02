
### Error
```py
$ ipython --matplotlib=qt -c "from mayavi import mlab"
```
```py
Traceback (most recent call last):
  File "<ipython-input-3-3f0e4b94a8ea>", line 1, in <module>
    from mayavi import mlab
  File "/home/sik/miniconda3/envs/mne_py27/lib/python2.7/site-packages/mayavi/mlab.py", line 27, in <module>
    from mayavi.tools.camera import view, roll, yaw, pitch, move
  File "/home/sik/miniconda3/envs/mne_py27/lib/python2.7/site-packages/mayavi/tools/camera.py", line 25, in <module>
    from .engine_manager import get_engine
  File "/home/sik/miniconda3/envs/mne_py27/lib/python2.7/site-packages/mayavi/tools/engine_manager.py", line 12, in <module>
    from mayavi.preferences.api import preference_manager
  File "/home/sik/miniconda3/envs/mne_py27/lib/python2.7/site-packages/mayavi/preferences/api.py", line 4, in <module>
    from .preference_manager import preference_manager
  File "/home/sik/miniconda3/envs/mne_py27/lib/python2.7/site-packages/mayavi/preferences/preference_manager.py", line 29, in <module>
    from traitsui.api import View, Group, Item
  File "/home/sik/miniconda3/envs/mne_py27/lib/python2.7/site-packages/traitsui/api.py", line 36, in <module>
    from .editors.api import ArrayEditor
  File "/home/sik/miniconda3/envs/mne_py27/lib/python2.7/site-packages/traitsui/editors/__init__.py", line 23, in <module>
    from .api import ArrayEditor
  File "/home/sik/miniconda3/envs/mne_py27/lib/python2.7/site-packages/traitsui/editors/api.py", line 24, in <module>
    from .code_editor import CodeEditor
  File "/home/sik/miniconda3/envs/mne_py27/lib/python2.7/site-packages/traitsui/editors/code_editor.py", line 36, in <module>
    class ToolkitEditorFactory ( EditorFactory ):
  File "/home/sik/miniconda3/envs/mne_py27/lib/python2.7/site-packages/traitsui/editors/code_editor.py", line 48, in ToolkitEditorFactory
    mark_color = Color( 0xECE9D8 )
  File "/home/sik/miniconda3/envs/mne_py27/lib/python2.7/site-packages/traits/traits.py", line 522, in __call__
    return self.maker_function( *args, **metadata )
  File "/home/sik/miniconda3/envs/mne_py27/lib/python2.7/site-packages/traits/traits.py", line 1236, in Color
    return ColorTrait( *args, **metadata )
  File "/home/sik/miniconda3/envs/mne_py27/lib/python2.7/site-packages/traitsui/toolkit_traits.py", line 7, in ColorTrait
    return toolkit().color_trait( *args, **traits )
  File "/home/sik/miniconda3/envs/mne_py27/lib/python2.7/site-packages/traitsui/toolkit.py", line 161, in toolkit
    _toolkit = _import_toolkit(toolkit_name)
  File "/home/sik/miniconda3/envs/mne_py27/lib/python2.7/site-packages/traitsui/toolkit.py", line 83, in _import_toolkit
    return __import__( name, globals=globals(), level=1 ).toolkit
  File "/home/sik/miniconda3/envs/mne_py27/lib/python2.7/site-packages/traitsui/qt4/__init__.py", line 18, in <module>
    import pyface.qt
  File "/home/sik/miniconda3/envs/mne_py27/lib/python2.7/site-packages/pyface/qt/__init__.py", line 33, in <module>
    prepare_pyqt4()
  File "/home/sik/miniconda3/envs/mne_py27/lib/python2.7/site-packages/pyface/qt/__init__.py", line 17, in prepare_pyqt4
    sip.setapi('QDate', 2)
ValueError: API 'QDate' has already been set to version 1
```
### Solution
Run this two lines before anything else.
```py
from pyface.qt import QtGui, QtCore
%matplotlib qt
```