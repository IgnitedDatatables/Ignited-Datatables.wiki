If you want DataTables to include data from another table, you can define an a table along with its columns and foreign key relationship.

### $this->datatables->join($table, $columns, $fk);
Sets join statement variables.

```
$this->datatables->join('mystates', array('state', 'zip'), 'mycountries.state_id = mystates.id');
```