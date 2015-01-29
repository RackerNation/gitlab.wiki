$git init

### Adds the files in the local repository and stages them for commit
$git add .

### Commits the tracked changes and prepares them to be pushed to a remote repository
$git commit -m "Initial commit"

### Sets the new remote
$git remote add origin <url-of-remote-repository>

### Verifies the new remote URL
git remote -v

### setup ssh key for github
steps are here: https://help.github.com/articles/generating-ssh-keys/

### Pushes the changes in your local repository up to the remote repository you specified as the origin
### -u: set the upstream for the first push
$git push -u origin master