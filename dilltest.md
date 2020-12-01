
Script documentation for file: dilltest, Updated on:2020-11-23 14:52:04.831857
==============================================================================


This script prototypes the work needed to write code to a markdown document as it is executed. This turns out to be quite difficult to do for arbitrary blocks of code if we try to extract the source code during runtime (attempts include using sys.settrace, dill, etc.); these methods work very well for functions, but not necessarily for a random code block I might want to write to file. For these cases, it seems most efficient to simply open the current file and extract the necessary lines by line number, which are accessible directly through the python builtin 'inspect' module. We have packaged this up into a context manager that can be used to wrap up a given segment of code and do simultaneous documentation and execution. In the future, we may want to extend this functionality to have the write process respect a joblib memory cache. 

We have written a function to insert arbitrary code blocks from arbitrary files. We can see the contents of this file itself:

```python
## testing out the dill module.
import inspect
from script_doc_utils import *
from dill.source import getsourcelines,getsource

def function2():
    """
    comment
    """
    a = 4
```

This code was itself inserted into the document by running the following:

```python
        insert_code_from_file(md,"./dilltest.py",0,10)
        md.new_paragraph("This code was itself inserted into the document by running the following:")
```

The above was accomplished with the help of a custom context manager that wraps code blocks. We can now additionally write code to the document simultaneous to execution by using a custom context manager:

```python
        a = 5
        b = 10
        z = "here" ## inline comments are preserved
        output = function()
```