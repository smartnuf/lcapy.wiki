# For a Windows 11 Host

To develop with native tools on a Windows 11 host,  some tools:

## Install [Scoop](https://scoop.sh/)

Scoop is a convinent tool to use for installing software on
Windows from the command line.

Open a PowerShell Terminal and on the command line issue :
```
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
Invoke-RestMethod -Uri https://get.scoop.sh | Invoke-Expression
```

## Install [Ghostscript](http://www.ghostscript.com/)
```
scoop bucket add main
scoop install main/ghostscript
```

## Install [MikTeX](https://miktex.org/)

```
scoop install main/miktex
```
This supplies `pdftex` tool and `circuitikz` latex package that
are used for drawing schematics.

### Open the MikTex console, and check for updates

```
miktex
```

Click the `Check for updates` button on the `Updates` tab, 
and then apply the updates. 

## Install [ImageMagick](http://www.imagemagick.org/)

```
scoop install main/imagemagick
```

## Instal Python, if you haven't already

```
scoop install main/python
```

Run the registry command suggested by the installer to allow aps to find python.

## Install [Pipx](https://github.com/pypa/pipx)

```
scoop install main/pipx
```

## Install [JupyterLab](https://jupyter.org/)

```
pipx install jupyterlab
pipx ensurepath
```

## Install [Spyder](https://www.spyder-ide.org/)

```
pipx install spyder
```

## Install [Git](https://git-scm.com/)

```
scoop install main/git
```
Alternatively [TortoiseGit](https://tortoisegit.org/) is useful 
on windows. It is also available from 
[Community Buckets on Scoop](https://scoop.sh/#/apps?q=tortoisegit&o=false)

## Install [GTK3-gvsbuild](https://github.com/wingtk/gvsbuild)

This supplies [GTK3](https://www.gtk.org/), [Cairo](https://www.cairographics.org/), 
[PyGObject](https://pypi.org/project/PyGObject/), and 
[PyCairo](https://pypi.org/project/pycairo/), and all 
their dependencies used to render images when building the docs.

```
$shell = New-Object -ComObject Shell.Application
$downloads = $shell.Namespace('shell:Downloads').Self.Path
cd $downloads
Invoke-WebRequest -Uri "https://github.com/wingtk/gvsbuild/releases/download/2025.4.0/GTK3_Gvsbuild_2025.4.0_x64.zip" -OutFile "GTK3_Gvsbuild_2025.4.0_x64.zip"
Expand-Archive -Path "GTK3_Gvsbuild_2025.4.0_x64.zip" -DestinationPath "C:\gtk"
$env:Path = "C:\gtk\bin;" + $env:Path
$env:LIB = "C:\gtk\lib;" + $env:LIB
$env:INCLUDE = "C:\gtk\include;C:\gtk\include\cairo;C:\gtk\include\glib-2.0;C:\gtk\include\gobject-introspection-1.0;C:\gtk\lib\glib-2.0\include;" + $env:INCLUDE
$env:GI_TYPELIB_PATH="C:\gtk\lib\girepository-1.0" # While https://github.com/wingtk/gvsbuild/issues/1544 persists
```

## Install [PyGObject](https://pypi.org/project/PyGObject/)
```
pip install --force-reinstall (Resolve-Path C:\gtk\wheels\PyGObject*.whl) # while https://gitlab.gnome.org/GNOME/pygobject/-/issues/545 persists
```

## Install [PyCairo](https://pypi.org/project/pycairo/)
```
pip install --force-reinstall (Resolve-Path C:\gtk\wheels\pycairo*.whl) # while https://gitlab.gnome.org/GNOME/pygobject/-/issues/545 persists
```

## Install [make](https://www.gnu.org/software/make/)
```
scoop install make
```

This concludes the installation of tools for a windows native platform. 

## Links
* [Scoop](https://scoop.sh/)
* [Lcapy General Installation Guide](https://lcapy.readthedocs.io/en/latest/install.html).
    * [Ghostscript](http://www.ghostscript.com/)
    * [MikTeX](https://miktex.org/)
    * [CircuiTikZ](https://circuitikz.github.io/circuitikz/) 
    * [ImageMagick](http://www.imagemagick.org/)
* [Pipx](https://github.com/pypa/pipx)
* [Git](https://git-scm.com/)
* [Git Guides](https://github.com/git-guides)
* [Cairo](https://www.cairographics.org/)
* [GTK](https://www.gtk.org/)
* [GTK3-gvsbuild](https://github.com/wingtk/gvsbuild)
* [make](https://www.gnu.org/software/make/)
