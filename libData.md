Functions to handle data, paths and images.

```python
import libData

#************************
# DATA
DICT get_data(file_name = '', user_id = libUser.getCurrentUser())
# if no file_name: getAllData


#************************
# PATH
STRING get_pipeline_path(end_path)
STRING get_project_path(end_path)
STRING get_img_path(end_path = "btn/default")

```