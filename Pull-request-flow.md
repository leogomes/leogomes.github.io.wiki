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

Use gitk for UI.

Fluxo pra pull requests:

- Não faça nada no master!
- Crie um topic branch
- Comite no topic branch
- Sync master:
	git fetch upstream
    git rebase upstream/master
- Rebase o topic branch
    git checkout topic_branch
    git rebase master
- Crie a pull request.