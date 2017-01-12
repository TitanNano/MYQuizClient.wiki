# checkout master
The first step in committing to the repository, consists of checking out the master branch.
```
git checkout master
```
To make sure you are up to date with the remote host you should also pull all new updates.
```
git pull --rebase
```
this will get everything nicely up to date.

# create a branch
Next you need to create a branch from the current master.
```
git branch yourname_feature_featurename
```
If you didn't get any errors, you successfully created a branch. In order to use it, you now also need to check it out.
```
git checkout yourname_feature_feature
```

# commit changes
You are now ready to make changes to your projects codebase. Once you are done, you can commit and push them.
```
git add path/to/your/changed/file
```
do this for every file you changed. Once you added everything you can commit it.
```
git commit
```
Git will now ask you to enter a commit message. Here you should state why you made your change. A good practice is, to use your ticket id and title as a reason.
```
 #001 - The title of my ticket

If you need to explain more or want to add some additional notes 
you can write the body of your commit after a free line.
```
# rebase your branch
To make sure your work is based on the latest version of your project, you should rebase your branch before you push it to the remote.
```
git checkout master
git pull
```
If this says your master branch is up to date, you can go back to your branch and proceed with pushing. Should it have pulled some new commits, you also return to your feature branch but then rebase it.
```
git checkout your_branch_name
git rebase master
```

# push your branch
Once you committed everything, you can push it to the remote. The first time you push a new branch you need a special command.
```
git push -u origin name_of_your_branch
```
the next time you want to push to this branch will be shorter.
```
git push
```

# create a Pull-Request
To create a new PR you need to choose your branch from the drop down on GitHub.

![choose branch](http://imgur.com/91bxCd4.png)

Then choose the pull request button on the right.
![create new request](http://imgur.com/dznKnvd.png)

And finally enter your request title and hit the "create pull request" button.
![enter title and create](http://imgur.com/YgfrrUC.png)