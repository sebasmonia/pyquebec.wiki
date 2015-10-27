# How to use pyquebec

## Connect to a database

The only thing we need to import is the ```databases``` module, to connect to a DB:

```python
from pyquebec import databases

a_db = databases.connect('MyAppDB')
another_db = databases.connect('MyWebsiteDB', load_schema=False)
```
If the string is the name of an entry in the databases.ini file, ```connect``` will use it to instantiate the DataBase object. Otherwise it will try to use the parameter as a connection string.

## Simple querying

By default, pyquebec will attempt to load the schema information for the database, which enables us to _sort of_ navigate the database. In the case of ```another_db```, since we won't have this information, the only way to execute queries is passing a SQL string to ```exec_query``` method:

```python
nice_results = another_db.exec_query("SELECT * FROM Users")
mysterious_results = another_db.exec_query("SELECT * FROM Users", raw_result=True)
```
pypyodbc returns tuple-like objects for each row. Using the ```raw_result``` option, pyquebec will convert these objects to regular tuples and return them in a list.
The default behavior, though, is to read from the cursor the column names and return a list of ```namedtuple```. This makes the results more readable, it's still pretty lightweight, and makes further manipulation of the data with ```filter```, ```map```, etc. a breeze.

