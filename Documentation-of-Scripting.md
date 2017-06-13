## Scripting a Git Setup for the Command Line

[This website was used during the creation of these scripts.](http://tldp.org/LDP/Bash-Beginners-Guide/html/sect_08_02.html)

* The first portion of the scripting is understanding the syntax of our script. 
* A github repository tag always comes in a similar syntax fashion `https://github.com/<username>/<repositoryname>.git` knowing this information allows for us to prompt the user for the two variables we need to establish our clone script, the `username` variable and the `repositoryname` variable.

* We have two scripts happening:
    * One of which is works on a `case` based function. This allows for us to look at different situations regarding what information the system already has about the current git user. They may have already configured their `git config -global` settings, hence we have a case where this is known and it will just prompt for the repository name.
    * The other script we have is more straight forward but less applicable towards collaborating with other users and their repositories, but it functions and looks like this: (In order to clone into another users repository you would simply need to enter their username instead of yours.)

``` 
#!/bin/bash

echo "please enter your username"
read  username

echo "please enter your email"
read email

echo "please enter your repo name"
read repo

$(git config --global user.name "$username")

$(git config --global user.email "$email")

$(git clone https://github.com/$username/$repo.git)

```
* Once we have set the username to a variable and the repository name to a variable we can script them into their corresponding homes `https://github.com/$username/$repository.git`
* Setting the `git config --global user.name <yourusername>` & `git config --global user.email <youremail>` command requires a github user email and a password. 

* We are combining the functionality of Joe's script with the usability of Ron's which gives us a final product that looks like this: [The Working Version of our Git Script](https://github.com/michelisondaniel/ITC136Script2/blob/master/gitsetup)

Success! Repository has been cloned in and settings have been applied to the local system for the current user.
