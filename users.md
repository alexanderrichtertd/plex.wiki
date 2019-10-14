> **Singleton**: Just one object of this class will be created.   

```python
from tank import Tank

Tank().setup(user_id=os.getenv('username'))

Tank().create(user_id=os.getenv('username'),   
              name=os.getenv('username'),   
              settings = {},    
              rights = 'artist')


#************************
# VARIABLES
id
initial
name
rights
is_admin

#************************
# EXTRAS
data_path
data_user_path
stats_path
log_path
sandbox_path

#************************
# FUNCTIONS
write_data(scriptSettings)
delete_data

```