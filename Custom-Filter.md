For additional filtering conditions, the WHERE clause works like CodeIgniter's. So you can do statements like:

### $this->datatables->where();
Sets filtering variable to facilitate custom filters.

```
$this->datatables->where('id', '5');
```
```
$array = array('name' => 'J%', 'status' => 'Single');
$this->db->where($array);
```
```
$this->datatables->where('position !=', 'admin');
```
```
$this->datatables->where('position != "admin"');
```

*Click here for more info: [[http://codeigniter.com/user_guide/database/active_record.html]]