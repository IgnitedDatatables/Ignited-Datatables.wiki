### Controller setup
You can also make your own custom column definitions using an associative array. You can then pass this array as the optional 4th parameter for our DataTables generator.

You can add custom columns basically like this :   
```
  $custom_columns['delete'] = array('<a href="#">Delete</a>');      
  $options['custom_columns'] = $custom_columns;  
```

an "Edit" and "Delete" example with replacements would be something like:   
```
  $custom_columns['edit'] = array('<a href="pages/edit/$1">Edit</a>', array('pages.id'));    
  $custom_columns['delete'] = array('<a href="pages/delete/$1">Delete</a>', array('pages.id'));     
  $options['custom_columns'] = $custom_columns;	   
```
- the 2nd parameter is an optional array that will replace $1 up to $n with values from tableName.columnName

so for an example with 2 replacements will be something like:
```
  $custom_columns['another'] = array('<a href="user/profile/$1">$2</a>', array('users.id', 'users.username'));`   
  $options['custom_columns'] = $custom_columns;  
```

making it look like: `<a href="user/profile/423">johndoe</a>`

Example:
```   
<?php if(!defined('BASEPATH')) exit('No direct script access allowed');
  class Welcome extends CI_Controller
  {
    public function __construct()
    {
      parent::__construct();
    }

    public function listener()
    {
      $table = 'test';
      $columns = array('id', 'name', 'age', 'gender');
      $index = 'id';

      $custom_columns['edit'] = array('<a href="testpage/edit/$1">Edit</a>', array('test.id'));   
      $custom_columns['delete'] = array('<a href="testpage/delete/$1">Delete</a>', array('test.id'));   
      $options['custom_columns'] = $custom_columns;	 

      $this->load->library('Datatables');
      $data['result'] = $this->datatables->generate($table, $columns, $index, $options);
      $this->load->view('ajax', $data);
    }
  }
?>  

```


### View setup
You can check [[http://www.datatables.net/examples/]] for more specific information about setting html and javascript.

It is recommended to define `{ 'bSortable' : false }` for custom columns.


```   
<div id="dt_example">
  <table id="test" class="display">
    <thead>
      <tr>
        <th>ID</th>
        <th>Name</th>
        <th>Age</th>
        <th>Gender</th>
        <th>Edit</th>
        <th>Delete</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>loading...</td>
      </tr>
    </tbody>
  </table>
</div>
<script type="text/javascript">
  $(document).ready(function()
  {
    $('#test').dataTable
    ({
      'bServerSide'    : true,
      'bAutoWidth'     : false,
      'sPaginationType': 'full_numbers',
      'sAjaxSource'    : '<?=base_url();?>your/ajax/controller/listener',
      'aoColumns'      : 
      [
        {
          'bSearchable': false,
          'bVisible'   : false
        },
        null,
        null,
        null,
        { 'bSortable'   : false },
        { 'bSortable'   : false }
      ],
      'fnServerData': function(sSource, aoData, fnCallback)
      {
        $.ajax
        ({
          'dataType': 'json',
          'type'    : 'POST',
          'url'     : sSource,
          'data'    : aoData,
          'success' : fnCallback
        });
      }
    });
  });
</script>  
```