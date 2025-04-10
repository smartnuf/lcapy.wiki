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

## Install the [GTK+3 Runtime](https://github.com/tschoonj/GTK-for-Windows-Runtime-Environment-Installer)

This will supply [cairo](https://www.cairographics.org/) 
for rendering images when building the docs.

```
$shell = New-Object -ComObject Shell.Application
$downloads = $shell.Namespace('shell:Downloads').Self.Path
cd $downloads
Invoke-WebRequest -Uri "https://github.com/tschoonj/GTK-for-Windows-Runtime-Environment-Installer/releases/download/2022-01-04/gtk3-runtime-3.24.31-2022-01-04-ts-win64.exe" -OutFile "gtk3-runtime-3.24.31-2022-01-04-ts-win64.exe"
.\gtk3-runtime-3.24.31-2022-01-04-ts-win64.exe

```
The default options of the GTK installer dialogue are fine.

## Install [PyCairo](https://pypi.org/project/pycairo/) -- the python bindings for Cairo
```
pip install pycairo
```

## Install [make](https://www.gnu.org/software/make/)
```
scoop install make
```

## Install `gcc`, `pkg-config`, and `cmake`
This are needed to `pip install PyGObject`, which is needed for
the GTK backend for `cairo` to make doc.
```
scoop install main/gcc main/cmake main/pkg-config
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
* [GTK+3 Runtime](https://github.com/tschoonj/GTK-for-Windows-Runtime-Environment-Installer)
* [make](https://www.gnu.org/software/make/)
* [coverage.py](https://coverage.readthedocs.io/en/7.8.0/)
* [venv](https://packaging.python.org/en/latest/guides/installing-using-pip-and-virtual-environments/)
