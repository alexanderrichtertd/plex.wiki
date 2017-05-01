![dependencies](https://cloud.githubusercontent.com/assets/9514022/25559029/68275e50-2d33-11e7-8e1d-e0526431d035.png)

### PROFILE
To check your scripts and their duration.

```python
from libFunc import getDuration

@getDuration
def function():
   return 1
```
OR

```python
# GET profilehooks
from profilehooks import profile, coverage

@profile
@coverage
def function():
   return 1
```

### LOG
Use logging ([libLog](https://github.com/alexanderrichter/arProject/wiki/libLog)) for informing the user and better debugging.