For additional filtering conditions, the following method is available:

### $this->datatables->where($condition);
Sets filtering variable to facilitate custom filters.
```
$this->datatables->where('tbl_user.position != "admin"');
```