# Python Guru Concept #9: The Import System

Python's import system is sophisticated and customizable. Understanding it deeply helps debug import issues and enables powerful module manipulation.

## What Happens During Import

```python
import mymodule

# 1. Check sys.modules cache
# 2. Find the module (finders)
# 3. Load the module (loaders)
# 4. Execute module code
# 5. Bind name in local namespace
```

## The `sys.modules` Cache

```python
import sys

# All imported modules are cached
print(sys.modules['os'])  # <module 'os' from '...'>

# Force reimport (not recommended in production)
del sys.modules['mymodule']
import mymodule  # Actually reimports

# Check if already imported
if 'numpy' in sys.modules:
    np = sys.modules['numpy']
```

## The Import Search Path

```python
import sys

# Where Python looks for modules
print(sys.path)
# ['', '/usr/lib/python3.x', '/usr/lib/python3.x/site-packages', ...]

# Modify at runtime
sys.path.insert(0, '/my/custom/path')

# Better: use PYTHONPATH environment variable
```

## Module vs Package

```python
# Module: single .py file
# Package: directory with __init__.py

mypackage/
    __init__.py      # Makes it a package
    module1.py
    subpackage/
        __init__.py
        module2.py

# Import styles
import mypackage
from mypackage import module1
from mypackage.subpackage import module2
```

## `__init__.py` Patterns

```python
# mypackage/__init__.py

# Control what 'from package import *' exports
__all__ = ['public_module', 'PublicClass']

# Convenient re-exports
from .module1 import SomeClass
from .module2 import some_function

# Package-level initialization
print("Package loaded!")

# Lazy imports for performance
def get_heavy_module():
    from . import heavy_module
    return heavy_module
```

## Relative vs Absolute Imports

```python
# In mypackage/submodule.py

# Absolute import (recommended)
from mypackage import utils

# Relative import (within packages only)
from . import sibling_module     # Same directory
from .. import parent_module     # Parent directory
from ..other import something    # Sibling package
```

## Circular Import Solutions

```python
# Problem: a.py imports b.py, b.py imports a.py

# Solution 1: Import inside function
def use_b():
    from . import b  # Deferred import
    return b.something()

# Solution 2: Import at bottom of file
class MyClass:
    pass

from . import other_module  # After definitions

# Solution 3: Restructure to break the cycle
```

## The Import Machinery

```python
import importlib
import importlib.util

# Dynamic import
module = importlib.import_module('os.path')

# Check if module exists without importing
spec = importlib.util.find_spec('numpy')
if spec is not None:
    print("numpy is available")

# Reload a module
importlib.reload(mymodule)
```

## Custom Importers

```python
import sys
from importlib.abc import MetaPathFinder, Loader
from importlib.machinery import ModuleSpec

class MyFinder(MetaPathFinder):
    def find_spec(self, fullname, path, target=None):
        if fullname == 'virtual_module':
            return ModuleSpec(fullname, MyLoader())
        return None

class MyLoader(Loader):
    def create_module(self, spec):
        return None  # Use default
    
    def exec_module(self, module):
        module.message = "I'm virtual!"

sys.meta_path.insert(0, MyFinder())

import virtual_module
print(virtual_module.message)  # "I'm virtual!"
```

## Module Attributes

```python
# Special module attributes
__name__    # Module name ('__main__' if run directly)
__file__    # Path to module file
__package__ # Package name
__doc__     # Module docstring
__all__     # Public API for 'from x import *'
__path__    # Package search paths (packages only)

# The main check
if __name__ == '__main__':
    main()
```

## Why This Matters

Understanding imports enables:
- Debugging "ModuleNotFoundError"
- Creating plugin systems
- Lazy loading for performance
- Package architecture design
- Testing with mocked imports

Ready for #10?
