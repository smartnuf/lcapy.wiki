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

## Disable pushes to the main branch

If you keep your fork's master branch in sync with the upstream 
it will be easier to maintain PR and re-base your feature (or bug-fix) 
branches for the purpose. This way, your changes, like any body else's 
make their way to your master branch only by way of fetches of commits 
to the upstream.

You can set up branch protection rules on GitHub to prevent direct 
pushes to the master branch. This ensures that you (and your collaborators can only push changes to feature branches.
Go to your fork's repository on GitHub.
Navigate to Settings > Branches.
Under Branch protection rules, click Add rule.
Set the branch name pattern to main.
Check the options to Require pull request reviews before merging and Restrict who can push to matching branches.
***


## Setup a development platform

You can use a local machine, with, f.e., a (Linux) Ubuntu, Mac OS, or Windows OS 
with some tools to host a development environment.

### For a Windows 11 host

To develop with native tools on a Windows 11 host, you can use f.e.
[Scoop](https://scoop.sh/) to install some tools:

* Open a PowerShell Terminal and on the command line issue
* ```
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
Invoke-RestMethod -Uri https://get.scoop.sh | Invoke-Expression
```
``
to install the tools you need.
## Clone the fork locally

Install On your development

## References
* [Create an account on GitHub](https://docs.github.com/en/get-started/start-your-journey/creating-an-account-on-github)