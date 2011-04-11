### Controller setup
If you want DataTables to fetch data from another table, you can define an array of tablenames containing its columns and foreign key relationships. Like this:

```
 $joins['tablename']['columns'] = array('column1', 'column2');   
 $joins['tablename']['fk'] = 'test.id = tablename.id';   
 $joins['anothertable']['columns'] = array('column1', 'column2');   
 $joins['anothertable']['fk'] = 'test.id = anothertable.id';   
 $options['joins'] = $joins;
```

You can then pass this array as the optional 4th parameter for our DataTables generator.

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

      $joins['tablename']['columns'] = array('column1', 'column2');
      $joins['tablename']['fk'] = 'test.id = tablename.id';
      $joins['anothertable']['columns'] = array('column1', 'column2');
      $joins['anothertable']['fk'] = 'test.id = anothertable.id';
      $options['joins'] = $joins;

      $this->load->library('Datatables');
      $data['result'] = $this->datatables->generate($table, $columns, $index, $options);
      $this->load->view('ajax', $data);
    }
  }
?>  

```


### View setup
You can check [[http://www.datatables.net/examples/]] for more specific information about setting html and javascript.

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