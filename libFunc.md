Helps with common functions.

```python
import libFunc

# @BRIEF  creates or add enviroment variable
#
# @PARAM  STRING var, STRING content
STRING addEnvnVar(var, content)


# @BRIEF  gets the help link
#
# @PARAM  STRING title.
VOID getHelp(title="")


# @BRIEF  gives back the time iterations of processes
#
# @PARAM  func func. tested function
#         iter int. iterations
#         data str. test parameter for func
STRING getProcessTime(DEF func, INT iter, PARAMETER data)