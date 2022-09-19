Due to the inherently flexible nature of an app written in Python, there will be numerous different possible solutions to making the usage of a utility like keyszer simpler for the end user. New functions can simply be included in the "config" file, which is just another Python file. This page will list some examples. 


## Easily Matching Windows 

*Case Insensitive or Case Sensitive Matching for WM_CLASS and/or WM_NAME*

This function asks for a string or regex pattern to be used to match on WM_CLASS (cls) and/or WM_NAME (nm). By default, input and window properties are both casefolded so the match becomes case insensitive. Pass the optional "case" parameter as 's' to make matching case sensitive. 

Returns a function. Cannot be combined with other conditions. Requires either the "cls" or "nm" arguments, but one can be "None" (without the quotes). See usage examples below. 

### Function (isWindow): 

```python
def isWindow(cls, nm, case='i'):
    """
    Return WM_CLASS and/or WM_NAME match for current window.
    Default is case insensitive matching. Case param is optional.
    
    Accepts regex patterns and literal strings.
    Requires either "cls" or "nm" parameter, other can be None.

    cls = WM_CLASS | nm = WM_NAME | case = 'i' or 's'
    """
    if case != 'i' and case != 's':
        print(f"(DD) ###  isWindow case parameter invalid: Use 'i' or 's'  ###")
        return

    if case == 'i':
        if cls == None and nm == None:
            raise ValueError("No valid argument given to isWindow")
        if cls != None:
            cls_rgx = re.compile(cls.casefold())
        if nm != None:
            nm_rgx = re.compile(nm.casefold())
        
        def cond(ctx):
            if cls != None and nm != None:
                return cls_rgx.search(ctx.wm_class.casefold()) and nm_rgx.search(ctx.wm_name.casefold())
            elif cls == None and nm != None: 
                return nm_rgx.search(ctx.wm_name.casefold())
            elif cls != None and nm == None: 
                return cls_rgx.search(ctx.wm_class.casefold())

    if case == 's':
        if cls == None and nm == None:
            raise ValueError("No valid argument given to isWindow")
        if cls != None:
            cls_rgx = re.compile(cls)
        if nm != None:
            nm_rgx = re.compile(nm)
        
        def cond(ctx):
            if cls != None and nm != None:
                return cls_rgx.search(ctx.wm_class) and nm_rgx.search(ctx.wm_name)
            elif cls == None and nm != None: 
                return nm_rgx.search(ctx.wm_name)
            elif cls != None and nm == None: 
                return cls_rgx.search(ctx.wm_class)

    return cond
```

### Usage examples as a "when = " argument: 

```python
# Flagging WM_NAME as inverse "not" match with (?!pattern) syntax.
# Matches all windows of Transmission-gtk app except the main app window. 
}, when = isWindow("^Transmission-gtk$", "(?!^Transmission$)"))

# WM_CLASS is "SpaceFM", WM_NAME is "Find Files". Case insensitive (default).
}, when = isWindow("^SpaceFM$", "^Find Files$"))

# WM_CLASS is "SpaceFM, no WM_NAME provided. Case insensitive (default).
}, when = isWindow("^SpaceFM$", None))

# WM_CLASS is not provided, WM_NAME is "Find Files". Case insensitive (default).
}, when = isWindow(None, "Find Files"))

# Using named parameters in default order.
}, when = isWindow(cls = "^SpaceFM$", nm = "Find Files"))

# Using named parameters in non-default order.
}, when = isWindow(nm = "Find Files", cls = "^SpaceFM$"))

# Including the optional "case" parameter. Case insensitive (default).
}, when = isWindow("DolPhin","SeArch", 'i')

# Setting the option "case" parameter to case sensitive matching. 
}, when = isWindow("Dolphin","Search", 's')  # case sensitive matching
```
