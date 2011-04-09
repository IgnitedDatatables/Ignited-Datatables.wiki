### Controller setup
$options["custom_columns"] is an array that contains definations for custom columns. It is going to "function generate" as 4th segment.

You can add custom columns basicly like this :   
  `$custom_columns["delete"] = array("<a href='#'>Delete</a>");`      
  `$options["custom_columns"] = $custom_columns;`  

to add "Edit" and "Delete" links with some values from the table (for example from id column) :   
  `$custom_columns["edit"] = array("<a href='pages/edit/$1'>Edit</a>",array("id"));`    
  `$custom_columns["delete"] = array("<a href='pages/delete/$1'>Delete</a>",array("id"));`     
  `$options["custom_columns"] = $custom_columns;`	   

to add another custom column with 2var : (it returns like: `<a href='user/profile/423'>User_423</a>` )                 
  `$custom_columns["another"] = array("<a href='user/profile/$1'>$2</a>",array("id", "username"));`   
  `$options["custom_columns"] = $custom_columns;`  
   

Example:
```   
<?php if(!defined("BASEPATH")) exit("No direct script access allowed");
  class Welcome extends Controller
  {
    public function __construct()
    {
      parent::__construct();
    }
    public function listener()
    {
      $table = "test";
      $columns = array("id", "name", "age", "gender");
      $index = "id";
      $custom_columns["edit"] = array("<a href='pages/edit/$1'>Edit</a>",array("id"));   
      $custom_columns["delete"] = array("<a href='pages/delete/$1'>Delete</a>",array("id"));   
      $options["custom_columns"] = $custom_columns;	 
      $this->load->library("Datatables");
      $data['result'] = $this->datatables->generate($table, $columns, $index, $options);
      $this->load->view('ajax', $data);
    }
  }
?>  

```


### View setup
You can check [[http://www.datatables.net/examples/]] for more spesific information about setting html and javascript.

It is recommended that defining as { 'bSortable' : false } for custom columns in order to prevent errors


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