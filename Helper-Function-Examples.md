# Helper Function Examples

Due to the inherently flexible nature of an app written in Python, there will be numerous different possible solutions to making the usage of a utility like keyszer simpler for the end user. New functions can simply be included in the "config" file, which is just another Python file. This page will list some examples. 


## Easily Matching Windows 

*Case Insensitive Match for WM_CLASS and/or WM_NAME*

This function asks for a string or regex pattern to be used to match on WM_CLASS (cls) and/or WM_NAME (nm). Input and window properties are both casefolded so the match becomes case insensitive. 

Returns a function. Cannot be combined with other conditions. Requires both arguments, but one can be "None" (without the quotes). See usage examples below. 

### Function (isWindow): 

```python
def isWindow(cls, nm):
    """
    Return WM_CLASS and WM_NAME match for current window, 
    casefolded for case insensitive matching against the 
    casefolded input arguments.
    
    Accepts regex patterns and literal strings.
    Requires at least one argument, other can be None.

    cls = WM_CLASS
    nm = WM_NAME
    """
    if cls != None:
        cls_rgx = re.compile(cls.casefold())
    if nm != None:
        nm_rgx = re.compile(nm.casefold())
    if cls == None and nm == None:
        raise ValueError("No valid argument given to isWindow")
    
    def cond(ctx):
        if cls != None and nm != None:
            return cls_rgx.search(ctx.wm_class.casefold()) and nm_rgx.search(ctx.wm_name.casefold())
        elif cls == None and nm != None: 
            return nm_rgx.search(ctx.wm_name.casefold())
        elif cls != None and nm == None: 
            return cls_rgx.search(ctx.wm_class.casefold())

    return cond
```

### Usage examples as a "when = " argument: 

```python
}, when = isWindow("^SpaceFM$", "Find Files"))

}, when = isWindow("^SpaceFM$", None))

}, when = isWindow(None, "Find Files"))

}, when = isWindow(cls = "^SpaceFM$", nm = "Find Files"))

}, when = isWindow(nm = "Find Files", cls = "^SpaceFM$"))

}, when = isWindow("DolPhin","SeArch"))
```