If you want DataTables to include data from another table, you can define an a table along with its columns and foreign key relationship.

### $this->datatables->join($table, $fk, [$type]);
Sets join statement variables.

```
$this->datatables->join('mystates', 'state, zip'), 'mycountries.state_id = mystates.id');
```
*This function also accepts an optional third parameter for specifying the join type.  
Click here for more info: http://codeigniter.com/user_guide/database/active_record.html