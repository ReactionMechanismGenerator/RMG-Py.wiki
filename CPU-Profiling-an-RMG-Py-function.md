# CPU-Profiling a specific RMG-Py function

RMG-Py contains a function `rmgpy.tools.profile.profilefn` that allows to run a CPU profiling study of a specific component of RMG-Py.

Search the function that you want to profile. 
* Add a global import of the profilefn function in the module that contains the function to be profiled.
* Add the `@profilefn` decorator above the function name.
* Run the simulation, e.g. `python rmg.py input.py`

```
from rmgpy.tools.profile import profilefn
@profilefn
def func(...):
   ...
```

At the end of the simulation, 5 files will be generated in the folder that contains the module of the profiled function:
* func.log
* func.profile
* func.profile.dot
* func.profile.dot.pdf
* func.profile.dot.ps2

*Warning*

If `func` is called multiple times, than the profiling study will be repeated for each iteration separately. In the next iteration, the results of the previous iteration will be overridden. Hence, at the end of the simulation, only the files of the last profiling study will be available.