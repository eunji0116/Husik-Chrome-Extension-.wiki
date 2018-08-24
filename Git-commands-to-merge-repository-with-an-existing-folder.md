## Following git commands are needed to upload your computer's project folder to Github

When you want to upload your existing folder into a new github repo, look at this [page](https://help.github.com/articles/adding-an-existing-project-to-github-using-the-command-line/). 

Later, if you want to update your repo with the folder
```
git init 
git pull
git add .
git commit -m "update"
git push -u origin master
```

If you want to change your repo to a new repo.
```
git remote set-url origin <new remote repository URL>
git commit -m "initial commit"
git push origin master
```
