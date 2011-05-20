The following functions allow you to build DataTables with minimum configuration.  
Note: If you are using PHP 5 you can use method chaining for more compact syntax. This is described here: [[Method Chaining]]

### $this->datatables->get($table, $columns, [$index]);
Sets the table, columns, and default index column in which data will be fetched from.  
*specifying an index is optional

```
$this->datatables->get('mytable', array('id', 'name', 'age', 'gender'), 'name');
```

### $this->datatables->select($columns);
Sets which columns to fetch from the specified table.

```
$this->datatables->select(array('id', 'name', 'age', 'gender'));
```

### $this->datatables->from($table);
Sets the primary table in which data will be fetched from.

```
$this->datatables->from('mytable');
```

### $this->datatables->using($index);
Sets the default index column to be used.

```
$this->datatables->from('name');
```

### $this->datatables->generate();
Builds all the necessary query segments and performs the main query based on results set from chained statements.

```
$this->datatables->generate();
```