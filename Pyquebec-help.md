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

The setup of the INI file is a bit contrived right now, sorry about that :)
The template will be in the same location that the files were "installed" to, so should be in site-packages.

## Connect to a database

The only thing we need to import is the ```databases``` module, to connect to a DB:

```python
from pyquebec import database

a_db = database.connect('MyAppDB')
```
If the string is the name of an entry in the database.ini file, ```connect``` will use it to instantiate the DataBase object. Otherwise it will try to use the parameter as a connection string.
By default, pyquebec will attempt to load the schema information for the database, which enables us to _sort of_ navigate it. 

## Simple querying

The simplest way to get information from the DB is using the ```exec_query``` method.
```python
results = a_db.exec_query("SELECT * FROM Users")
```
The default behavior, is to get from the cursor the column names and return a list of ```namedtuple```. This makes the results readable, it's pretty lightweight, and makes further manipulation of the data with ```filter```, ```map```, etc. a breeze.

## Using the schema information

By default, the DataBase returned by ```connect``` will have a property for each schema in the database, the schemas will have their tables, and the tables the columns.
This makes exploring the database using any kind an autocompletion quite handy. For example, with IPython, tabbing reveals all the tables for the schema:

```python
a_db.dbo. # press <TAB KEY>
# list of tables #
a_db.dbo.Users. # press <TAB KEY>
# list of columns in Users #
```

Another advantage of getting the schema information is that we can use a ```QueryBuilder``` to write the queries easily from the console:

```python
q = a_db.new_query()
q.From(a_db.dbo.Users)
q.inner_join(a_db.dbo.SomeTable).select().go()
```
The queries support chaining until the call to ```go()``` which actually runs the query and returns the results. There's also a ```preview()``` method to view the SQL generated to far. 

It is possible to make changes to the query, tweaking it until we get the desired result, but the API for it has not been defined yet (the ```clear_section()``` method provides this now, but requires knowledge of how the query information is stored in the object).

Since pyquebec is console-oriented, there convenience methods in the ```Table``` or ```Columns``` objects to get a query in less lines:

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
The formatters work best with ```namedtuple``` lists, but also support lists of tuples, dicts, etc.

That's all there is to pyquebec. If you find this tool useful, we recommend you go over the detailed [[QueryBuilder documentation|QueryBuilder-documentation]] to get a bit more mileage out of the package.




