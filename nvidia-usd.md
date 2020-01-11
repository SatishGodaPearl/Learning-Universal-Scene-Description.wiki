https://developer.nvidia.com/usd

Installed to 

```
Z:\work\Users\Satish.Goda\USD\usd-win64_py27_release
```

# usdpython.cmd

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

## Usage

```cmd
Z:\work\Users\Satish.Goda\USD\usd-win64_py27_release\bin> usdpython.cmd
```

# usdinit.cmd

Moving the Python command out and create an USD environment initialization batch script.

```cmd
@echo off

pushd %~dp0

set DEPS=%~dp0..\deps
set LIBP=%~dp0..\lib
set PYP=%~dp0..\lib\python
set BINDIR=%~dp0

set EMBREE_DEPS=%DEPS%\embree
set PYTHON_DEPS=%DEPS%\python
set USDVIEW_DEPS=%DEPS%\usdview-deps
set USDVIEW_PYTHON_DEPS=%DEPS%\usdview-deps-python

set PYTHONPATH=%PYP%;%USDVIEW_PYTHON_DEPS%

set PATH=%PYTHON_DEPS%;%LIBP%;%USDVIEW_DEPS%;%EMBREE_DEPS%;%BINDIR%
```

## Note
- Removed [setlocal](https://docs.microsoft.com/en-us/windows-server/administration/windows-commands/setlocal)
- [3 Ways to view command prompt history in Windows](https://www.itechtics.com/view-command-prompt-history-windows/)

## Usage

```cmd
Z:\work\Users\Satish.Goda\USD\usd-win64_py27_release\bin> usdinit.cmd
Z:\work\Users\Satish.Goda\USD\usd-win64_py27_release\bin> python -c "import IPython; IPython.embed()"
```

# usdview.cmd

Added usdNodeGraph and USD-Cookbook plugins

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

set USD_NODEGRAPH_ROOT=%~dp0..\..\usdNodeGraph
set USD_COOKBOOK_ROOT=%~dp0..\..\USD-Cookbook

set PYTHONPATH=%PYP%;%USDVIEW_PYTHON_DEPS%;
set PYTHONPATH=%USD_NODEGRAPH_ROOT%\lib\python;%USD_NODEGRAPH_ROOT%\plugin;%PYTHONPATH%
set PYTHONPATH=%USD_COOKBOOK_ROOT%\plugins;%PYTHONPATH%

set PXR_PLUGINPATH_NAME=%USD_NODEGRAPH_ROOT%\plugin;%PXR_PLUGINPATH_NAME%
set PXR_PLUGINPATH_NAME=%USD_COOKBOOK_ROOT%\plugins\usdview_auto_reloader;%PXR_PLUGINPATH_NAME%

set PATH=%PYTHON_DEPS%;%LIBP%;%USDVIEW_DEPS%;%EMBREE_DEPS%

@python "%~dp0usdview" %*
```
