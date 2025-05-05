PyScript can be used to integrate Python and HTML.  PyScript is an open source platform for Python in the browser.  
To implement PyScript, you create the opening and closing ``` <script> ``` tags after the ``` <main> ``` section of the website.  This will look like:

```html
    <script type="py" config='{"packages":["numpy", "matplotlib"]}'>
    """ Python code goes here """
    </script>
```

Here, ``` type="py" ``` signals that Python is being used.  To use imported packages such as numpy and matplotlib, you include those as 
``` config='{"packages":["numpy", "matplotlib"]}' ```.  

Inside of the ``` <script> ``` tags, where the normal Python goes, you still need to import these as usual: 
``` Python 
import numpy
import matplotlib
```