## Reference
- http://firstaidgit.io/#/
- http://ohshitgit.com/
- https://github.com/git-tips/tips


## Initializing
```
git init
```
or
```
git clone <url>
```

Later add remote if `git init` was used
```
> git remote add origin [git@github.com](mailto:git@github.com):username/Hello-World.git
> git branch --set-upstream master origin/master
> git pull -u origin master
```

## Merging
Keep all of a file (ours or theirs) during a conflict
```
> git checkout --ours filename.ext
> git checkout --theirs filename.ext
```
> then `git add` the files

## Reset

### Unstage: remove files from index (tracking)
```
git reset HEAD
```

### Remove (delete) current changes since last commit
```
git reset --hard HEAD
```

### Uncommit: go back before last commit, with files in uncommitted state
```
git reset --soft HEAD^
```

### Remove (delete) last commit (helpful to remove last merge commit)
```
git reset --hard HEAD^
```
> Commit(s) should not be pushed, otherwise use `revert` to generate a reversion commit

## Delete branch
```
git branch -D bugfix
```

Delete branch from remote
```
git push origin --delete <branchName>
```

## Tagging

### Delete a tag
```
git tag -d release01
git push origin :refs/tags/release01
```

### Find what tag/release a commit is included with
```
git describe --contains <sha1>
```

## Ignore file / directory
Add file or directory name to `.gitignore` at root of repo, or to global `.gitignore` file

If file or directory was already added to the repo, remove using:
```
git rm --cached filename
```

To apply the .gitignore to the entire repo, first commit any outstanding changes, then run
```
git rm -r --cached .
git add .
git commit -m “Apply .gitignore by removing/readding all files”
```

## Merging
```
git merge --squash feature1
```
- Squash all commits of `feature1` into a single commit
- Loses relationship of `feature1` commits
- http://www.youtube.com/watch?v=7FlR3qZV_h0

### Guarantee a merge commit is created (no fast fowarding)
```
git merge --no-ff feature1
```

## Workflow
- http://notes.envato.com/developers/rebasing-merge-commits-in-git/
- http://nvie.com/posts/a-successful-git-branching-model/
- http://schacon.github.io/git/gitworkflows.html
- http://git-scm.com/book/ch5-2.html
- http://www.jarrodspillers.com/2009/08/19/git-merge-vs-git-rebase-avoiding-rebase-hell/

### Create feature branch
```
[master] git checkout -b feature1
```

Pull changes from origin/master into master

```
[master] git fetch 
[master] git rebase -p origin/master
```

Pull changes from master into feature
```
[feature1] git rebase master
```

Merge feature branch into master
```
[master] git merge --no-ff feature1
```

Delete feature branch when done
```
[master] git branch -d feature1
```

## Tips
### Clone only a specific branch
```
git clone -b <branch> <remote_repo>
```

## Merge commit message
```
git fmt-merge-msg --log <.git/FETCH_HEAD
```
- https://stackoverflow.com/questions/3148863/how-can-i-customize-gits-merge-commit-message/21280037
