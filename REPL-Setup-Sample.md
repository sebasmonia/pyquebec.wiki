Connecting to the database it's simple, but depending on the size of the schema or the number of databases you would like to access, initializing each DataBase can become a bit time consuming.

What follows is a simple recipe to get immediate access to your most used databases, using a module to pickle the DataBase objects and retrieve them on demand, plus a start up script to make the stuff global in the console for quick querying.

In the future the caching might be added to pyquebec itself, but in the meantime this small module & init script get the work done.

### Sample module

Let's assume the file is named pyquebec_console.py

```python
from pyquebec import database

app1 = None
app2 = None
_cache_location = "C:/temp/pyquebec.cache"

def init(refresh=False):
    import pickle
    import os
    global app1, app2

    if os.path.isfile(_cache_location) and not refresh:
        print('Using cache.')
        temp_dict = {}
        with open(_cache_location, 'rb') as f:
            temp_dict = pickle.load(f)
        app1 = temp_dict['app1']
        app2 = temp_dict['app2']
    else:
        print('Retrieving metadata...', end='')

        app1 = database.connect('app1')
        app2 = database.connect('app2')

        print('Caching...')
        temp_dict = {'app1': app1, 'app2': app2}
        with open(_cache_location, 'wb+') as f:
            pickle.dump(temp_dict, f, pickle.HIGHEST_PROTOCOL)
        print('Caching completed!')
```
### Startup script

```python
import pyquebec_console

y_n = input("\n\nRefresh pyquebec_console cache? ")
# Being very explicit about refreshing the cache...just pressing Enter means using the store info
if y_n == 'Y' or y_n == 'y':
    print("Reloding schema information for all databases. This will take a while...")
    refresh = True
else:
    refresh = False

pyquebec_console.init(refresh)
app1 = pyquebec_console.app1
app2 = pyquebec_console.app2
del y_n
del refresh
```

### End result
```
Python 3.4.2 (v3.4.2:ab2c023a9432, Oct  6 2014, 22:16:31) [MSC v.1600 64 bit (AMD64)]
Type "copyright", "credits" or "license" for more information.

IPython 4.0.0 -- An enhanced Interactive Python.
?         -> Introduction and overview of IPython's features.
%quickref -> Quick reference.
help      -> Python's own help system.
object?   -> Details about 'object', use 'object??' for extra details.


Refresh pyquebec_console cache? n
Using cache.

In[1] C:\WorkingFolder>app1
               Out[2]: <external.pyquebec.database.DataBase at 0x8aa6cf8>
```
Simple, fast, and super convenient!
