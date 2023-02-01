## Preparing the repository
### Cloning repository
````
git clone https://github.com/chalmersteknologkonsulter/RepoName.git
````
Sometimes git will refuse to clone the repository, either not being able to discover the repository or throwing an authorization error. This has to do with the repository's private settings interfering with the public API's calls. To fix this, modify the previous command to include your github account name like this:
````
git clone https://your_username@github.com/chalmersteknologkonsulter/RepoName.git
````

### Configuring repository
Run these commands in the root folder of the repository (/RepoName/)
````
git config --local user.name "Name and Surname"
git config --local user.email "your_anonymous_git_email@users.noreply.github.com"
````
The aformentioned email address helps to keep git-related statistics in a more accurate way without exposing your primary mail address. It can be found by logging into your GitHub account and going to Settings -> Personal settings -> Emails, enabling "Keep my email address private" and using the address mentioned in the option's description.