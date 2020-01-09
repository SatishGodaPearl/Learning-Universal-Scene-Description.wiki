https://developer.nvidia.com/usd/tutorials

```python
In [26]: stage = Usd.Stage.CreateNew('./hello_usd.usda')

In [27]: stage.Save()

In [28]: !C:/Windows/vim.bat hello_usd.usda

In [32]: stage.Export("hello_usd.usd")
Out[32]: True

In [29]: stage = Usd.Stage.Open('hello_usd.usd')

In [41]: stage
Out[41]: Usd.Stage.Open(rootLayer=Sdf.Find('hello_usd.usd'), sessionLayer=Sdf.Find('anon:0000000000946410:hello_usd-session.usda'), pathResolverContext=Ar.DefaultResolverContext(['z:\\work\\Users\\Satish.Goda\\USD\\usd-win64_py27_release\\learning\\']))

In [42]: stage.GetUsedLayers()
Out[42]:
[Sdf.Find('anon:0000000000946410:hello_usd-session.usda'),
 Sdf.Find('hello_usd.usd')]

In [43]: stage.GetLayerStack()
Out[43]:
[Sdf.Find('anon:0000000000946410:hello_usd-session.usda'),
 Sdf.Find('hello_usd.usd')]

In [60]: stage.GetSessionLayer()
Out[60]: Sdf.Find('anon:0000000000946410:hello_usd-session.usda')

In [61]: stage.GetRootLayer()
Out[61]: Sdf.Find('hello_usd.usd')
```

https://graphics.pixar.com/usd/docs/Hello-World---Creating-Your-First-USD-Stage.html

```python
from pxr import Usd, UsdGeom

stage = Usd.Stage.CreateNew('HelloWorld.usda')

xformPrim = UsdGeom.Xform.Define(stage, '/hello')
spherePrim = UsdGeom.Sphere.Define(stage, '/hello/world')

stage.GetRootLayer().Save()
```

https://graphics.pixar.com/usd/docs/Hello-World-Redux---Using-Generic-Prims.html

```python
from pxr import Usd

stage = Usd.Stage.CreateNew('HelloWorld_using-generic-prims.usda')

xform = Usd.Stage.DefinePrim(stage, '/hello', 'Xform')
sphere = stage.DefinePrim('/hello/world', 'Sphere')

stage.GetRootLayer().Save()
```
