For additional filtering conditions, the WHERE clause works like CodeIgniter's. So you can do statements like:

### $this->datatables->where($condition);
Sets filtering variable to facilitate custom filters.
```
$this->datatables->where('tbl_user.position != "admin"');
```
*Click here for more info: [[http://codeigniter.com/user_guide/database/active_record.html]]