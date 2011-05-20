You can also make your own custom column definitions via the following syntax:

### $this->datatables->add_column($column, $content, [$match_replacement]);
Sets additional column variables to facilitate custom columns.  
*match_replacement is optional only needed if you have $1 to $n matches in your content pattern
```
$this->datatables->add_column('edit', '<a href="profiles/edit/$1">EDIT</a>', array('profiles.id'));
```