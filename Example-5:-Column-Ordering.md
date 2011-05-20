For more information about column ordering, check [[http://datatables.net/examples/server_side/column_ordering.html]]

### Setting Up Your DataTables' Javascript Settings
It is required to set 'sName' with 'tablename.columnname' except for custom columns when using our library.
```   
      'aoColumns'      : 
      [
        {'sName': 'test.gender'},
        {'sName': 'anothertable.anothercolumn'},
        { 'sName': 'test.id',
          'bSearchable': false,
          'bVisible'   : false
        },
        {'sName': 'anothertable.groupname'},
        {'sName': 'test.name'},
        {'sName': 'test.age'}
      ],
```

### Custom Columns  
For custom columns, 'bSortable' is not applicable so we recommend setting it to false :
```   
      'aoColumns'      : 
      [
        { 'sName': 'test.id',
          'bSearchable': false,
          'bVisible'   : false
        },
        {'sName': 'test.gender'},
        {'sName': 'edit', 'bSortable': false},
        {'sName': 'delete' 'bSortable': false},
        {'sName': 'test.name'},
        {'sName': 'test.age'}
      ],
```
