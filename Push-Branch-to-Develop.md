On your feature branch, ensure that you push your latest commits. Then enter in the following to switch between your feature to develop branch.
Make sure you have the latest version of develop

		`git checkout develop`

To ensure that your up to date with the latest versions, enter the following:

		`git pull`

Go back to the feature:

		`git checkout feature <feature name>`

Now we need to make sure is based on the latest developed  code

		`git rebase -i origin/develop`

Now switch to the develop branch so we can get the feature to this branch

		`git checkout develop`

Now you need to merge:

		`git merge feature<then the rest of the info>`

Now you need to check the log:

		`git log`

Now to ensure its right, check the difference:

		`git show`
  

Once your happy, git push

		`git push origin develop`


REMEMBER - If you want to change the branch, be on the branch
