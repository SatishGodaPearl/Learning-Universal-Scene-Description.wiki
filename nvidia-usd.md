https://developer.nvidia.com/usd

Installed to 

Z:\work\Users\Satish.Goda\USD\usd-win64_py27_release

Copied usdview.cmd to usdpython.cmd and edited the last time to launch Python and embed IPython interpreter.

```cmd
@echo off
setlocal
pushd %~dp0

set DEPS=%~dp0..\deps
set LIBP=%~dp0..\lib
set PYP=%~dp0..\lib\python

set EMBREE_DEPS=%DEPS%\embree
set PYTHON_DEPS=%DEPS%\python
set USDVIEW_DEPS=%DEPS%\usdview-deps
set USDVIEW_PYTHON_DEPS=%DEPS%\usdview-deps-python

set PYTHONPATH=%PYP%;%USDVIEW_PYTHON_DEPS%

set PATH=%PYTHON_DEPS%;%LIBP%;%USDVIEW_DEPS%;%EMBREE_DEPS%

@python -c "import IPython; IPython.embed()"
```