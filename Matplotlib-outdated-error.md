Matplotlib outdated, causing such trouble

```
/usr/lib/pymodules/python2.7/mpl_toolkits/mplot3d/axes3d.pyc in grid(self, b, **kwargs)
   1254         if len(kwargs) :
   1255             b = True
-> 1256         self._draw_grid = maxes._string_to_bool(b)
   1257 
   1258     def ticklabel_format(self, **kwargs) :

AttributeError: 'module' object has no attribute '_string_to_bool'
```

Solution: update matplotlib with specifiying mplot3d:
```
pip install --upgrade matplotlib[mplot3d]
```

- https://github.com/matplotlib/matplotlib/issues/3537/
- http://stackoverflow.com/a/27393300