# QueryBuilder

A ```QueryBuilder``` object is returned from a call to ```new_query()``` on the database or from any of the convenience methods in the schema objects (more on this later).

## Building a query

pyquebec doesn't let you build _really_ complex queries. You can always execute any SQL using ```DataBase.exec_sql(SQL_string)```. 
However, in 80% of the cases you just want to get rows from a couple tables and play with the data, and in these situations, pyquebec is at its best.

```python
from pyquebec import pyquebec
db = database.open('db_name')
q = db.new_query()
q.From(db.dbo.Users)
q.preview()
'SELECT * FROM db.dbo.Users'
results = q.go() # will fetch all Users rows
# shorter version
results = db.dbo.Users.From().go()
```
## Methods & Parameters

### From

* ```From('table_name')```: find in each schema the table named 'string' and add it to the query. Beware that it stops searching after the first match.
* ```From(db.schema.table)``` : add ```table``` to the query.
* ```From(db.schema.table1, db.schema.table2,...db.schema.tableN)```: add ```table1``` to the query, then inner join all subsequent tables with ```table1```. See the inner_join section for details on how the joins happen.
* ```From(list_of_tables)```: works just like the previous version. More convenient if you are building a list of the tables you need as you poke around the DB.



### inner_join and left_join

Both inner_join and left_join work in the same way.

* ```inner_join(db.schema.table1.columnA, db.schema.table1.columnB)```: joins 'ON columnA == columnB'.
* ```inner_join((columnA, columnB),(columnB, columnC)...)```: joins each column pair in the parameters list.

Those are the only ways to control exactly which fields are joined. The call below makes two assumptions:
1. There's only one field to join, and has the same name in both tables
2. All joins are made with the first table

* ```inner_join(db.schema.table1, db.schema.table2,...db.schema.tableN)```: joins each table using the rules above. If ```From``` wasn't called before, it just uses ```table1``` as starting point.


### Relationship between From and join

Calling ```From()``` with more than one table is equivalent to doing ```From(tbl1).inner_join(tbl2, tbl3,...,tblN)```.

Using ```inner_join(tbl1, tbl2, tbl3)``` is equivalent to ```From(tbl1).inner_join(tbl2, tbl3)```. Works the same for ```left_join()```.

### select

* ```select(col1, col2, col3)``` or ```select([col1, col2, col3])```: create a select list based on the columns listed.

* ```select()```: prints all columns available based on the tables included in the query so far, and you can select which ones to include.

If no call to ```select``` is made, the query defaults to ```SELECT *```

### where

* ```where('string')```: just use ```string``` as the where clause. No questions asked.

* ```where()```: prints all columns available and you type the where clause using {#} notation, and also {var_name} to include any variable in your environment.

The parameter-less call is convenient to type less for the column names, and also if you are querying based on a previous result or external data:

```python
name = 'Monty'
hundred = 100
q = db.dbo.Users.From().where()
1 - UserId
2 - UserName
3 - FirstName
# listing continues
Provide the where clause. You can use {#} to refer to columns and {var_name} to refer to any variable in your environment (using format notation for list/dict elements)
{3} = '{name}'  AND (UserID > {hundred} OR {2} IN ('Name', 'Name1') )

q.preview()
SELECT * FROM dbo.Users WHERE FirstName = 'Monty' AND (UserID > 100 OR UserName IN ('Name', 'Name1') )
```
## Convenience methods

### Tables

Tables have ```From()```, ```inner_join()``` and ```left_join()``` methods. They use the invoking table as the first parameter.


```python
q = db.new_query()
q.From(db.dbo.User)
# equivalent
q = db.dbo.User.From()

q1 = db.new_query()
q1.left_join(db.dbo.User, db.dbo.Table1)
# equivalent
q1 = db.dbo.User.left_join(db.dbo.Table1)
```
Column objects also have the same methods. The only difference is that the column on which you call the method is added to the SELECT list:

```python
from pyquebec import pyquebec, formatters as qf

# get all the usernames
q = db.dbo.Users.UserName.From()
q.preview()
'SELECT db.dbo.User.UserName FROM db.dbo.User'
query_result = q.go()
# I just want the strings, not rows
usernames = [x.username for x in query_result]
```