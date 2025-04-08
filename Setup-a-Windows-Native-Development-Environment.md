# For a Windows 11 host

To develop with native tools on a Windows 11 host, you can use f.e.
[Scoop](https://scoop.sh/) to install some tools:

* Open a PowerShell Terminal and on the command line issue :
```
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
Invoke-RestMethod -Uri https://get.scoop.sh | Invoke-Expression
```



