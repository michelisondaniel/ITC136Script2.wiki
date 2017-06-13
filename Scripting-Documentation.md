#Scripting a Git Setup for the Command Line

* The first portion of the scripting is understanding the syntax of our script. 
* A github repository tag always comes in a similar syntax fashion `https://github.com/<username>/<repositoryname>.git` knowing this information allows for us to prompt the user for the two variables we need to establish our clone script, the `username` variable and the `repositoryname` variable.
```

```
* Once we have set the username to a variable and the repository name to a variable we can script them into their corresponding homes `https://github.com/$username/$repository.git`
* Setting the `git config --global user.name <yourusername>` & `git config --global user.email <youremail>` command requires a github user email and a password, Prompt the user for their email. 