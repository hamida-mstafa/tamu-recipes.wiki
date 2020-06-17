# A Rebase-Based Git Branching Model

This is a very simple git workflow. It (and variants) is in use by many people.
It has been used effectively on many teams.



### The gist

1. `master` must always be deployable.
1. **all changes** made through feature branches
1. rebase continually (before beginning work on a feature branch, after pushing to a feature branch) to avoid/resolve conflicts;
1. merge feature branches back into `master` with `--no-ff` flag.

### The workflow

**IMPORTANT PREREQUISITES:**

* With this workflow, only **ONE PERSON OR PAIR** should
work on a feature branch at a time.
* After a rebase onto a feature branch, you will be required to force push to that branch. This is OK
because only one person at a time is working on it.


#### everything is up-to-date in master
`git status` # make sure your working directory is clean

#### discarding all changes you don't want
```
git reset --hard
git clean -df
```

#### checkout master branch
```
git checkout master
git pull origin master
```

Now you have the repo, make changes on master... Write tests and code,
red-green-refactor.  Once you have good changes, green tests, and
haven't broken anything on master, you are ready to commit and push:

**IMPORTANT NOTE: Note the `git pull --rebase` before you push.
  This is so you don't get merge conflicts.
  Remember you should never rebase master itself and force push it,
  like you would a feature branch, but
  that's not what you are doing here.  Here, you are just ensuring
  that your local changes are rebased ONTO master BEFORE you push them,
  and avoiding a possible separate merge-conflict-resolving commit**


#### If your changes are safe (and you ran tests), commit on master:
```
git add -p
git commit -m "message"
```

#### Ensure you are up to date with master
```
git pull --rebase
git push [origin master]
```


#### Use this flow to get on a feature branch, or if you're already on one.


##### let's branch to make changes (omit the -b if the branch already exists)
git checkout -b my-new-feature 

make any more required changes...

 commit your (incremental, atomic) changes
```
git add -p
git commit -m "my changes"
```

 push your changes to the feature branch
git push origin my-new-feature

keep abreast of other changes to master.
rebasing keeps our code working, merging easy, and history clean.
Do this often - at the beginning of every day, and after every
push to the feature branch
```
git fetch origin
git rebase origin/master
```
#### IMPORTANT NOTE: If you have conflicts, always use `git rebase --continue`, never `git rebase  --skip`.

push your branch to GitHub after every commit
`git push --force origin my-new-feature`


**important note:** Note the "force" above in the push.  This is necessary
after a rebase because of the SHAs of the commits changes.  However, if you are
the **ONLY** person/pair working on the feature branch (and you should be!),
then it is fine to force push because nobody else should have changed it.
