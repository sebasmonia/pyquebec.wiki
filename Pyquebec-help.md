# How to use pyquebec

## Installation

Download from pip:

```
pip install pyquebec
```

or install directly from the sources:

```
python setup.py install
```

The configuration templates for each DB engine will be in the same location that the files were "installed" to, so should be in site-packages. Right now (version 0.9.0) only MSSQL and SQLite are supported out of the box, so you'll need to add a new INI to this folder to support, for example, Oracle. And touch some code too :)

## Connect to a database

The only thing we need to import is the ```pyquebec``` module. It exposes three functions: ```add```, ```open```, and ```refresh_cache```

```python
from pyquebec import pyquebec
# This step creates a .ini configuration file and reads the schema into a .cache file
db_name = pyquebec.add('name','connection string to db', 'MSSQL') # MSSQL or SQLite
# After the first call to add, only the name is required to use the DB again
db_name = pyquebec.open('name')
# if there were schema changes we can always use...
db_name = pyquebec.refresh_cache('name')
```

pyquebec stores a configuration file and the schema for the database in two files in "_homefolder_/.pyquebec"
Having the database schema enables us to _sort of_ navigate it. 

When calling ```pyquebec.add```, if the engine is not specified, pyquebec will try to retrieve the schema using the INFORMATION_SCHEMA views in the most plain way possible. This should work for most DB engines (and even MSSQL, but if MSSQL is specified a few default schemas are excluded via the queries in the configuration for this engine).

## Simple querying

The simplest way to get information from the DB is using the ```exec_sql``` method.
```python
results = a_db.exec_sql("SELECT * FROM Users")
```
The default behavior, is to get from the cursor the column names and return a list of ```namedtuple```. This makes the results readable, it's pretty lightweight, and makes further manipulation of the data with ```filter```, ```map```, etc. a breeze.

## Using the schema information

By default, the DataBase returned by ```open``` will have a property for each schema in the database, the schemas will have their tables, and the tables the columns.
This makes exploring the database using any kind an autocompletion quite handy. For example, with IPython, tabbing reveals all the tables for the schema:

```python
a_db.dbo. # press <TAB KEY>
# list of tables #
a_db.dbo.Users. # press <TAB KEY>
# list of columns in Users #
```

_NOTE: For databases that don't use schemas (like SQLite) the tables are directly in the database._

Another advantage of getting the schema information is that we can use a ```QueryBuilder``` to write the queries easily from the console:

```python
q = a_db.new_query()
q.From(a_db.dbo.Users)
q.inner_join(a_db.dbo.SomeTable).select().go()
```
The queries support chaining until the call to ```go()``` which actually runs the query and returns the results. There's also a ```preview()``` method to view the SQL generated to far. 

It is possible to make changes to the query, tweaking it until we get the desired result, but the API for it has not been defined yet (the ```clear_section()``` method provides this now, but requires knowledge of how the query information is stored in the object).

Since pyquebec is console-oriented, there are convenience methods in the ```Table``` and ```Columns``` objects to get a query using less lines/keystrokes:

```python
# equivalent to previous sample
q = a_db.dbo.Users.inner_join(a_db.dbo.SomeTable).select()
q.go()
```
All the methods are self-explanatory, and quite flexible in their parameters. Check the [[QueryBuilder documentation|QueryBuilder-documentation]] for more info on this.

It is worth noting that parameter-less calls to ```select``` and ```where``` are interactive, and present a simple interface based on the tables added to the query so far. They are still chaineable, though.

It's also very easy to export the information obtained to a CSV or view it in a searchable table in the browser:

```python
from pyquebec import dataformatters as df

# writes the data to a temp csv, and calls os.startfile on it
df.to_csv(a_query_result)
# writes the data to a temp HTML, and calls os.startfile on it.
# uses DataTables to make the information sortable and searchable!
df.to_html(a_query_result)  
```

That's all there is to pyquebec. If you find this tool useful, we recommend you go over the detailed [[QueryBuilder documentation|QueryBuilder-documentation]] to get a bit more mileage out of the package.




