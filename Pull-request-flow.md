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

Fluxo pra pull requests:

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

Merging into several branches:

```
$ git checkout releases/1.6
$ git merge myTopicBranch
$ git push
```

Cherry-picking:

```
I would also recommend to use the '-n' flag to forbid git to commit anything so it is easier to revert back the changes.
 
$ git cherry-pick -n fea4dbf
or if you want to use the topic branch you created to fix the PTR:
$ git cherry-pick -n code_review_office_profile 
(this last command says "Apply the tip commit of the mentioned branch" which is the same as in the previous command (check on the git lol capture at the begining of this post)
 
The drawback of this command is that it is not usable in a pull-request procedure.
```