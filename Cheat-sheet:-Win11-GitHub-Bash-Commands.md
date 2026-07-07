# GitHub Bash Commands (Win 11)
==================================
### Change log
* 07-07-2026: Initial upload

### Repo URLs
* Original OASIS repo URL: [https://github.com/oasis-tcs/dita-committee-notes](https://github.com/oasis-tcs/dita-committee-notes)
* My fork URL: [https://github.com/StanDoherty/dita-committee-notes](https://github.com/StanDoherty/dita-committee-notes)
* My local folder: `D:\dita-committee-notes`

### Git Bash commands

`$ cd /d`

- - - - - - - - -

`$ cd dita-committee-notes`

- - - - - - - - -

`$ git clone https://github.com/StanDoherty/dita-committee-notes.git`

Cloning into 'dita-committee-notes'

...

remote: Enumerating objects: 513, done.

remote: Counting objects: 100% (249/249), done.

remote: Compressing objects: 100% (169/169), done.

remote: Total 513 (delta 109), reused 202 (delta 75), pack-reused 264 (from 1)

Receiving objects: 100% (513/513), 1.27 MiB | 9.71 MiB/s, done.

Resolving deltas: 100% (171/171), done.

Updating files: 100% (133/133), done.

- - - - - - - - -

`$ pwd`

/d/dita-committee-notes

- - - - - - - - -

`$ git status`

On branch master

Your branch is up to date with 'origin/master'.

nothing to commit, working tree clean

- - - - - - - - -

**WRONG**: Do not provision "upstream" as the new repo fork

`$ git remote add upstream https://github.com/StanDoherty/dita-committee-notes.git`

**CORRECT**: Specify the original repo

`$ git remote add upstream https://github.com/oasis-tcs/dita-committee-notes.git`

**ALSO CORRECT**: If you need to update the upstream repo URL.

`$ git remote set-url upstream https://github.com/oasis-tcs/dita-committee-notes.git`

- - - - - - - - -

**Optional**

`$ git status upstream`

On branch master

Your branch is up to date with 'origin/master'.

nothing to commit, working tree clean

- - - - - - - - -

**Optional for now**

`$ git fetch upstream`

- - - - - - - - -

**Optional for now**

`$ git remote -v`

origin  https://github.com/StanDoherty/dita-committee-notes.git (fetch)

origin  https://github.com/StanDoherty/dita-committee-notes.git (push)

upstream        https://github.com/oasis-tcs/dita-committee-notes.git (fetch)

upstream        https://github.com/oasis-tcs/dita-committee-notes.git (push)

- - - - - - - - -

**Next** = create a local branch on my fork.  
