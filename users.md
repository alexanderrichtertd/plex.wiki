> **Singleton**: Just one object of this class will be created.   

```python
def setup(user_id=os.getenv('username'))

def create(user_id=os.getenv('username'), name=os.getenv('username'), 
           settings = {}, rights = 'artist')

def __call__(self)


#************************
# VARIABLES
@property
def id()

@property
def initial()

@property
def name()

@property
def rights()


#************************
# EXTRAS
@property
def data_path()

@property
def user_path()

@property
def local_path()

@property
def is_admin()


#************************
# FUNCTIONS
def read_data()

def write_data(scriptSettings)

def delete_data()

```