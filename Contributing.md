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

* [Clone your Fork Locally](Clone-your-Fork-Locally)

## Install On your Development Platform

* Create a virtual environment in your workspace


## References
* [Create an account on GitHub](https://docs.github.com/en/get-started/start-your-journey/creating-an-account-on-github)