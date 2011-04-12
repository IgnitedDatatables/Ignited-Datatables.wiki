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
  class Welcome extends CI_Controller
  {
    public function __construct()
    {
      parent::__construct();
    }

    public function listener()
    {		
      $table = 'users';
      $columns = array('id', 'username', 'email');
      $index = 'id';

      // Join Definitions
      $joins['user_groups']['columns'] = array('group_name');
      $joins['user_groups']['fk'] = 'users.groupid = user_groups.id';
      $options['joins'] = $joins;

      // Custom Column Definitions
      $custom_columns['edit'] = array('<a href="pages/edit/$1">Edit</a>', array('users.id'));
      $custom_columns['delete'] = array('<a href="pages/delete/$1">Delete</a>', array('users.id'));
      $options['custom_columns'] = $custom_columns;

      // Custom Filter Definition: Only show users who belong to the Admin group
      $options['custom_filter'] = 'user_groups.group_name = "Admin"';

      $this->load->library('Datatables');
      $data['result'] = $this->datatables->generate($table, $columns, $index);
      $this->load->view('ajax', $data);
    }
  }
?>
```


## View  

```

<script type="text/javascript">

$(document).ready(function () {	
	$('#usertable').dataTable({
		'bProcessing'	 : true,
		'bServerSide'    : true,
		'sAjaxSource'    : '<?php echo base_url(); ?>admin/users/getusers_byajax',
		"sPaginationType": "full_numbers",
		"bAutoWidth": false,
		"aoColumns": [ 
			{ "sName": "edit", "bSortable": false  },
			{ "sName": "delete", "bSortable": false },
			{ "sName": "users.id", "bVisible": false  },
			{ "sName": "users.username" },
			{ "sName": "users.email"},
			{ "sName": "user_groups.group_name" },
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
</tbody></table>  

```

