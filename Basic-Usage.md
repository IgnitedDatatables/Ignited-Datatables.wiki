The following functions allow you to build DataTables with minimum configuration.  
Note: If you are using PHP 5 you can use method chaining for more compact syntax. This is described here: [[Method Chaining]]

### $this->datatables->select($columns);
Sets which columns to fetch from the specified table.  

```
$this->datatables->select('id, name, age, gender');
```
*This function also accepts an optional second parameter. Click here for more info: [[http://codeigniter.com/user_guide/database/active_record.html]]

### $this->datatables->from($table);
Sets the primary table in which data will be fetched from.

```
$this->datatables->from('mytable');
```

### $this->datatables->generate();
Builds all the necessary query segments and performs the main query based on results set from chained statements.

```
$this->datatables->generate();
```