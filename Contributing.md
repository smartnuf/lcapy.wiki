How to Contribute
=================

# One way

One way to contribute is to fork the repository on GitHub and make contributions 
through Pull Requests (PR) to the upstream for feature (or bug-fix) branches on
your fork. To do this :

## Create an account on GitHub

If you don't have one already you'l need to 
[Create an account on GitHub](https://docs.github.com/en/get-started/start-your-journey/creating-an-account-on-github)

## Fork the Lcapy upstream GitHub repository

Go to the [Lcapy upstream GitHub repository](https://github.com/mph-/lcapy) click the "Fork" button. 
This creates a copy of the repository under your GitHub account.

## Disable pushes to the master branch

If you keep your fork's master branch in sync with the upstream 
it will be easier to maintain PR and re-base your feature (or bug-fix) 
branches for the purpose. This way, your changes, like any body else's 
make their way to your master branch only by way of fetches of commits 
to the upstream.

You can set up branch protection rules on GitHub to prevent direct 
pushes to the master branch. This ensures that you (and your 
collaborators) can only push changes to feature branches.
* Go to your fork's repository on GitHub.
* Navigate to Settings > Branches.
* Under Branch protection rules, click Add rule.
* Set the branch name pattern to master.

## Setup a development platform

You can use a local machine, with, f.e., a (Linux) Ubuntu, Mac OS, or Windows OS 
with some tools to host a development environment. There are choices here :

### [Windows Native](Setup-a-Windows-Native-Development-Platform)

## [Clone your Fork](Clone-your-Fork-Locally)

Use your preferred Git tools to your development host to clone the 
GitHub repository of your fork on your development platform, and
create and switch to a feature or bug fix branch from master.

## Create a virtual environment in your workspace

You can isolate the python environment you use for development 
from the system-wide installation, at least to the point
of using separate control of the python packages using 
virtual environments. 

A reasonable choice for this is 
[venv](https://docs.python.org/3/library/venv.html)

At the Power Shell prompt in the base of your source tree issue :
```
python -m venv .venv
```

## Install the python dependencies in your virtual environment

### Activate the virtual environment

For example, at the Power Shell prompt in the base 
of your source tree issue :
```
.\.venv\Scripts\Activate.ps1
```

### Install python packages

```
pip install --editable .[test,release,doc]
pip install coverage
pip install ipykernel
ipython kernel install --user --name=lcapy
pip install spyder-kernels
echo "Your python interpreter (f.e. for Spyder preferences) is : "
echo (python -c "import sys; print(sys.executable)")
```

### Deactivate your venv
```
deactivate
```

## References
* [Create an account on GitHub](https://docs.github.com/en/get-started/start-your-journey/creating-an-account-on-github)
* [Lcapy upstream GitHub repository](https://github.com/mph-/lcapy)
* [coverage](https://coverage.readthedocs.io/en/7.8.0/)
* [Setup a Windows Native Development Platform](Setup-a-Windows-Native-Development-Platform)
* [venv](https://github.com/smartnuf/lcapy.git)
* [Lcapy install doc](https://lcapy.readthedocs.io/en/latest/install.html) 
* [Jupyter workign with venv](https://www.geeksforgeeks.org/using-jupyter-notebook-in-virtual-environment/)
* [Spyder working with venv](https://github.com/spyder-ide/spyder/wiki/Working-with-packages-and-environments-in-Spyder#working-with-other-environments-and-python-installations)
