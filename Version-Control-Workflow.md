Quick and simple Git guide: https://rogerdudler.github.io/git-guide/

# Setup
All workflow will be done using git on the Linux/Unix CLI. To check if git is installed, run `git --version`. If it isn't installed, use apt-get or Homebrew to install. If you are unsure how to do this, Google is your best friend :)
* On Ubuntu: `sudo apt-get install git`
* On Mac (Homebrew): `brew install git`
    - You may need to install Homebrew.
Clone this repository by running `git clone https://github.com/park-junha/PlanForGrad` in the directory you wish you clone the repository in.

# Workflow
**Note**: This guide will assume that your remote repository name is `origin`. If it is named something else, replace it with whatever you named it (e.g. `git push -u origin feature/Algorithm` would become `git push -u someOtherCoolName feature/Algorithm`)
### Create new local branch
1. When working on a new feature or bugfix, create a new local branch on your repository from the branch you want to split off of (generally master): `git checkout -b feature/Feature-Name` or `git checkout -b bugfix/Bugfix-Name`
### Save changes on local/remote branches
1. `git status` will highlight untracked or unsaved changes in red and tell you what local branch you are on
2. If needed, navigate to the branch you want to work on by running `git checkout <branch-name>`. Run `git branch` to see all local branches
    a. `git branch -r` will return all remote branches
    b. `git branch -a` will return local and remote branches
3. Use `git add` to add files you wish to track.
    a. You can add a single file with `git add <filename>`
    b. Add everything with `git add *` or `git add .`
    c. Discard changes on a file with `git checkout -- <filename>`
4. When you are sure of your changes, run `git commit -m "Commit Message"`, with a brief summary of your changes
5. Synchronize your changes with the remote repository on GitHub by running `git push -u origin feature/Feature-Name`. Make sure your remote branch's name matches that of the local branch.
### Update a local branch
1. If you want to do work on an existing branch on the remote repository, run `git fetch origin <remote-branch-name>:<local-branch-name>`. The name of the remote branch can be found on GitHub.
2. To update an already existing local branch (e.g. master), run `git checkout <branch-name> && git pull`. Run this if the remote branch of your local branch is updated outside your local machine (i.e. someone made edits to your branch, you used another computer to push to the remote branch, etc.)