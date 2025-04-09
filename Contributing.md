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

* [Setup a Windows Native Development Platform](Setup-a-Windows-Native-Development-Platform)

## Clone the fork locally

Use your preferred Git tools to your development host to clone the 
GitHub repository of your fork. Create a feature or bug fix branch
from master and switch to this branch.

* [Clone your Fork Locally](Clone-your-Fork-Locally)

## Create a virtual environment in your workspace

A reasonable approach to control the python environment used for 
development is to create a python virtual environment in the root
of your source tree.

A good choice for this is [venv](https://docs.python.org/3/library/venv.html)
At the Power Shell prompt in the base of your source tree issue :
```
python -m venv .venv
```
## Install the python dependencies in your virtual environment

Although you can issue `pip install --e .[test,release]` on the
command line in the source directory of the feature branch on the 
cloned repository on your development host, you may prefer to isolate
the python environment you use for development, at least to the point
of using separate control of the python packages used in developing
Lcapy. 

You can then add the python dependencies that Lcapy uses for development. 
These are listed in `requirements-dev.txt`, which pulls in the a base#
set of requirements for normal use from `requirements.txt` in the source
tree.

### Install the python dependencies
* First we activate the virtual environment. f.e from the PS prompt in the
source tree issue :
```
.\.venv\Scripts\Activate.ps1
```
* Then we use pip (which venv installed in our virtual environment) to
install the python dependencies we need :
```
```
## 
## References
* [Create an account on GitHub](https://docs.github.com/en/get-started/start-your-journey/creating-an-account-on-github)
* [Lcapy upstream GitHub repository](https://github.com/mph-/lcapy)
* [Setup a Windows Native Development Platform](../Setup-a-Windows-Native-Development-Platform)
* [venv](https://github.com/smartnuf/lcapy.git)

## Install On your Development Platform

* Create a virtual environment in your workspace


## References
* [Create an account on GitHub](https://docs.github.com/en/get-started/start-your-journey/creating-an-account-on-github)