### Controller setup
$options["jointables"] is an array that contains which tables and columns will be added. It is going to "function generate" as 4th segment.

 $join["tablename"]["columns"] = array("column1", "column2");   
 $join["tablename"]["fk"] = "test.id = tablename.id";   
 $join["anothertable"]["columns"] = array("column1", "column2");   
 $join["anothertable"]["fk"] = "test.id = anothertable.id";   
 $options["jointables"] = $join;   
   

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
      $join["anothertable"]["columns"] = array("groupname", "anothercolumn");
      $join["anothertable"]["fk"] = "test.id = anothertable.id";
      $options["jointables"] = $join;
      $this->load->library("Datatables");
      $data['result'] = $this->datatables->generate($table, $columns, $index, $options);
      $this->load->view('ajax', $data);
    }
  }
?>  

```


### View setup
You can check [[http://www.datatables.net/examples/]] for more spesific information about setting html and javascript.

```   
<div id="dt_example">
  <table id="test" class="display">
    <thead>
      <tr>
        <th>ID</th>
        <th>Name</th>
        <th>Age</th>
        <th>Gender</th>
        <th>Group Name</th>
        <th>Another Column</th>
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
        null,
        null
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