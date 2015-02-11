### Pull request flow

> Don't remember where I took this from

When clone a repo, it has a default remote called origin that points to your fork on GitHub, not the original repo it was forked from. To keep track of the original repo, you
need to add another remote named upstream:

Git supports multiple remotes. This is commonly used when forking a repo. A remote is a repo stored on another computer, in this case on GitHub’s server. It is standard practice (and also the default in some cases) to give the name origin to the remote that points to your main offsite repo (for example, your GitHub repo).  

the active directory in the prompt to the newly cloned "Spoon-Knife" directory
```
$ cd Spoon-KnifeChanges
```

Assigns the original repo to a remote called "upstream"
```
$ git remote add upstream git://github.com/octocat/Spoon-Knife.git
$ git fetch upstream
```

#### Fluxo pra pull requests:

- Não faça nada no master!
- Crie um topic branch
- Comite no topic branch
- Sync master:
```
  git fetch upstream
  git rebase upstream/master
```
- Rebase o topic branch
    git checkout topic_branch
    git rebase master
- Crie a pull request.

#### Merging into several branches:

```
$ git checkout releases/1.6
$ git merge myTopicBranch
$ git push
```

#### Merge conflicts

 ```
$ git config --add --global merge.tool kdiff3
$ git config --add --global mergetool.kdiff3.path 'd:programs/KDiff3/kdiff3.exe' 
 ```

(this is relevant only if you work under windows, the first line is enough under linux)

If this config part is done, and the merge operation failed, simply start the merging session:

```
$git mergetool
```

#### Cherry-picking:

```
I would also recommend to use the '-n' flag to forbid git to commit anything so it is easier to revert back the changes.
 
$ git cherry-pick -n fea4dbf
or if you want to use the topic branch you created to fix the PTR:
$ git cherry-pick -n code_review_office_profile 
(this last command says "Apply the tip commit of the mentioned branch" which is the same as in the previous command (check on the git lol capture at the begining of this post)
 
The drawback of this command is that it is not usable in a pull-request procedure.
```

### Git ([extracted from here](http://git-scm.com/book/ch3-2.html))

Dealing with line endings:
```
git config --global core.autocrlf input
```
[https://help.github.com/articles/dealing-with-line-endings](https://help.github.com/articles/dealing-with-line-endings)

To create a branch and switch to it at the same time, you can run the git checkout command with the -b switch:
```
$ git checkout -b hotfix
Switched to a new branch "hotfix"
```

You can run your tests, make sure the hotfix is what you want, and merge it back into your master branch to deploy to production. You do this with the git merge command:

```
$ git checkout master
$ git merge hotfix
Updating f42c576..3a0874c
Fast forward
 README |    1 -
 1 files changed, 0 insertions(+), 1 deletions(-)
```

You can delete it with the -d option to git branch:
```
$ git branch -d hotfix
Deleted branch hotfix (3a0874c).
```

To rebase changes that were applied to <code>master</code>, after checking out <code>hotfix</hotfix>, you can run:
```
$ git merge master
```

Add color to Git terminal output
```
$ git config --global color.ui true
```

Display log in a colorful way
```
$ git log --oneline --graph --decorate --all
```

Avoid merge commits while showing log history
```
$ git lol --no-merges
```

#### Create a remote in a separate directory
```
~/project $ git init
~/project $ git add .
~/project $ git commit -m "first commit"
~/project $ cd ~/Dropbox/git

~/Dropbox/git $ git init --bare project.git
~/Dropbox/git $ cd ~/project

~/project $ git remote add origin ~/Dropbox/git/project.git
~/project $ git push -u origin master

From there, you can just clone ~/Dropbox/git/project.git
```

([extracted from here](http://stackoverflow.com/questions/1960799/using-git-and-dropbox-together-effectively))

#### Patches
For generating the patches from the topmost commits from a specific sha1 hash:
```
git format-patch -<n> <SHA1>
```

The last 10 patches from head in a single patch file:
```
git format-patch -10 HEAD --stdout > 0001-last-10-commits.patch
```

#### Squeezing
How to merge several commits into a single one (squash!)
http://ariejan.net/2011/07/05/git-squash-your-latests-commits-into-one/

http://gitready.com/advanced/2009/02/10/squashing-commits-with-rebase.html

#### Git LOL
```
$ git config --global --add alias.lol "log --graph --decorate --pretty=oneline --abbrev-commit --all"
$ git lol
```

#### Removing things
This command will cause git to untrack your directory and all files under it without actually deleting them:
```
git rm -r --cached <your directory>
```
The -r option causes the removal of all files under your directory.

The --cached option causes the files to only be removed from git's index, not your working copy. By default git rm <file> would delete <file>.

Removing things
```
$ git reset --hard # removes staged and working directory changes
$ git clean -f -d # remove untracked files
```

