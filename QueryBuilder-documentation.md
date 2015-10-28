# QueryBuilder

A ```QueryBuilder``` object is returned from a call to ```new_query()``` on the database or from any of the convenience methods in the schema objects (more on this later).

## Building a query

pyquebec doesn't let you build _really_ complex queries. You can always execute any SQL using ```DataBase.exec_query(SQL_string)```. 
However, in 80% of the cases you just want to get rows from a couple tables and play with the data, and in these situations, pyquebec is at its best.

```python
db = database.connect('a_conn_string')
q = db.new_query()
q.From(db.dbo.Users)
q.preview()
'SELECT * FROM db.dbo.Users'
results = q.go() # will fetch all Users rows
# shorter version
results = db.dbo.Users.From().go()
```
## Methods & Parameters

* From
* inner_join and left_join
* select
* where

## Getting : you get an empty query

* From a table: the table is added to the FROM clause:
```python
db = database.connect('a_conn_string')
q = db.dbo.Users.From
```
