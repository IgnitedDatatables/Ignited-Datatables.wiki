For more information about column ordering, check [[http://datatables.net/examples/server_side/column_ordering.html]]

## with Basic Usage (no $option defined)  
[[Example 1: Basic Usage]]    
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
## Table Joins  
[[Example 2: Table Joins]]   
When we use $option, we must use 'sName' with tablenames, if the column is not custom.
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
[[Example 2: Custom Columns]]   
When we use $option, we must use 'sName' with tablenames, if the column is not custom.   
dont use custom columns as first index. 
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

