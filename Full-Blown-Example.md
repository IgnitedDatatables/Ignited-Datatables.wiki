This example generates a table like :    
```
╔══════╦════════╦══════════╦═════════════════════╦═══════╗
║ Edit ║ Delete ║ Username ║        Email        ║ Group ║     
╠══════╬════════╬══════════╬═════════════════════╬═══════╣
║ Edit ║ Delete ║   john   ║ johndoe@example.com ║ Admin ║ 
╚══════╩════════╩══════════╩═════════════════════╩═══════╝
```

### Controller setup

```
<?php if(!defined('BASEPATH')) exit('No direct script access allowed');
  class Users extends CI_Controller
  {
    public function __construct()
    {
      parent::__construct();
      $this->load->library('Datatables');
    }

    public function get_admin()
    {		
      $table = 'users';
      $columns = array('id', 'username', 'email');
      $index = 'id';

      // Join Definition: join group name from the user groups table where the user group table's id matches the table user's id
      $joins['user_groups']['columns'] = array('group_name');
      $joins['user_groups']['fk'] = 'users.groupid = user_groups.id';
      $options['joins'] = $joins;

      // Custom Column Definition: add an "Edit" and a "Delete" column
      $custom_columns['edit'] = array('<a href="pages/edit/$1">Edit</a>', array('users.id'));
      $custom_columns['delete'] = array('<a href="pages/delete/$1">Delete</a>', array('users.id'));
      $options['custom_columns'] = $custom_columns;

      // Custom Filter Definition: only show users who belong to the Admin group
      $options['custom_filter'] = 'user_groups.group_name = "Admin"';

      $data['result'] = $this->datatables->generate($table, $columns, $index, $options);
      $this->load->view('ajax', $data);
    }
  }
?>
```


### View setup
You can check [[http://www.datatables.net/examples/]] for more specific information about setting html and javascript.
```
<script type="text/javascript">
  $(document).ready(function (){	
    $('#usertable').dataTable({
      'bProcessing'    : true,
      'bServerSide'    : true,
      'sAjaxSource'    : '<?php echo base_url(); ?>users/get_admin',
      'sPaginationType': 'full_numbers',
      'bAutoWidth'     : false,
      'aoColumns'      : [ 
        { 'sName': 'edit', 'bSortable': false },
        { 'sName': 'delete', 'bSortable': false },
        { 'sName': 'users.id', 'bVisible': false },
        { 'sName': 'users.username' },
        { 'sName': 'users.email' },
        { 'sName': 'user_groups.group_name' },
      ],
      'fnServerData'   : function(sSource, aoData, fnCallback)
      {
        $.ajax({
          'dataType': 'json',
          'type'    : 'POST',
          'url'     : sSource,
          'data'    : aoData,
          'success' : fnCallback
        }); 
      }, 
    });
  });
</script>
<table id="usertable">
  <thead>
    <tr>
      <th width="4%">Edit</th>
      <th width="4%">Delete</th>
      <th width="5%">ID</th>
      <th width="22%">Username</th>    	
      <th width="35%">Email</th>
      <th width="10%">Group</th>
    </tr>  
  </thead>
  <tbody>     
    <tr>      			  			
      <td>loading..</td>   
    </tr>   
  </tbody>
</table>  
```