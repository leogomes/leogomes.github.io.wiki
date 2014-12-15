### Setup Sublime
* Add [package control](http://wbond.net/sublime_packages/package_control)
* Add plugins: alignment, HTML5, SublimeCodeIntel, WordHighlight, JSFormat

### Heroku ([General instructions](https://devcenter.heroku.com/articles/nodejs))

```
heroku login
```

```
git push heroku master
```

```
heroku logs
```

```
heroku config:add NODE_ENV=production
```

```
foreman start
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

Create a remote in a separate directory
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

For generating the patches from the topmost commits from a specific sha1 hash:
```
git format-patch -<n> <SHA1>
```

The last 10 patches from head in a single patch file:
```
git format-patch -10 HEAD --stdout > 0001-last-10-commits.patch
```
How to merge several commits into a single one (squash!)
http://ariejan.net/2011/07/05/git-squash-your-latests-commits-into-one/

This command will cause git to untrack your directory and all files under it without actually deleting them:
```
git rm -r --cached <your directory>
```
The -r option causes the removal of all files under your directory.

The --cached option causes the files to only be removed from git's index, not your working copy. By default git rm <file> would delete <file>.

Git LOL
```
$ git config --global --add alias.lol "log --graph --decorate --pretty=oneline --abbrev-commit --all"
$ git lol
```

Removing things
```
$ git reset --hard # removes staged and working directory changes
$ git clean -f -d # remove untracked files
```

Squeezing commits
http://gitready.com/advanced/2009/02/10/squashing-commits-with-rebase.html


### Node.js

Install <code>nodemon</code> to automagically restart node:
```
npm install nodemon -g
```
```
nodemon app.js [3000]
```

To debug: [node-inspector](https://github.com/dannycoates/node-inspector)

Launch in the background
```
$ node-inspector &
```
To launch it using an alternative port
```
$ node-inspector --web-port=44202
```

Then, [click here.](http://127.0.0.1:8080/debug?port=5858) <br />

To kill it later on, run:
```
$ ps -ef | grep 'node-inspector'
```

Launch your application with:
```
$ node --debug your/node/program.js
```
To wait for the debugger use:
```
$ node --debug-brk your/node/program.js
```
### Java Decompiler

http://java.decompiler.free.fr/?q=jdgui

### Cygwin

https://github.com/cfg/apt-cyg

### Shell

How to know which linux version and architecure (64vs32bits) when in SSH:
```
$ uname -a
Linux machinename 2.6.32.23-0.3-default #1 SMP 2010-10-07 14:57:45 +0200 x86_64 x86_64 x86_64 GNU/Linux
```

Run in background and redirect output to file
```
$ some_cmd > some_file 2>&1 &
```