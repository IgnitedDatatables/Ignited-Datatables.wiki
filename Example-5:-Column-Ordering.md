For more information about column ordering, check [[http://datatables.net/examples/server_side/column_ordering.html]]

## Basic Usage (no $options defined)
  
```   
      'aoColumns'      : 
      [
        {'sName': 'gender'},
        {'sName': 'name'},
        { 'sName': 'id',
          'bSearchable': false,
          'bVisible'   : false
        },
        {'sName': 'age'}
      ],
```


## Advanced Usage  

If we have definitions for $options like when using joins and custom filters, we must set 'sName' with 'tablename.columnname' except for custom columns.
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


## Custom Columns  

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

