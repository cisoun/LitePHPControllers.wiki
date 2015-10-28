# General
Always connect and close your database.

Usage is pretty much always as the following example :

```PHP
$link = Database::connect('localhost', 'admin', '1234', 'mydb');
$records = Database::findAll($link, 'users');
Database::close($link);
``` 

# Methods
## Connection
```PHP
$link = Database::connect($host, $user, $password, $database);
```

## Close
```PHP
Database::close($link);
```

## Find
Find a record in the database by criterions.  
Only supporting LIKE operator for the moment.
```PHP
Database::find($link, 'table', array('id' => 0));
```

## Find all
Get all the records from a table.
```PHP
Database::findAll($link, 'table');
```

## Insert
Insert a record.  
Returns the ID of the new record.
```PHP
Database::insert($link, 'database', 'table', array('name' => 'Joe', 'age' => 32))
```

## Remove
Removes a record.  
Only supporting equal operator for the moment.
```PHP
Database::remove($link, 'database', 'table', array('id' => 1))
```

## Update
Update a or many records.  
Only supporting equal operator for the moment.
```PHP
Database::update($link, 'table', array('name' => 'Georges'), array('id' => 2))
```
