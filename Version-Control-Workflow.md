Refer to https://medium.com/singlestone/a-git-workflow-using-rebase-1b1210de83e5 for a more detailed guide.

# Git CLI Installation
All workflow will be done using git on the Linux/Unix CLI. 

To check if git is installed, run `git --version`. If it isn't installed, follow the steps below. You can find information on Git [here](https://git-scm.com/).
## Ubuntu / Debian
Run `sudo apt-get update && sudo apt-get install git`
## MacOS
Make sure you have Homebrew installed. 
When you do, run: `brew install git`

If you do not have Homebrew, install Homebrew by running:
`ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`
## Windows
Click [here](https://docs.microsoft.com/en-us/windows/wsl/install-win10) to enable the Windows Subsystem for Linux. Choose a Linux distro (perhaps Ubuntu), and then refer to above to install.

# Workflow
This workflow will follow a procedure using `git rebase`. Contributers will fork the repository and each work in their own fork. All pushes to and rebases of local branches will be done in individual forks, and only fully rebased branches ready to be merged to master will be pushed to the original repository.
## Getting started
You will need to fork this repository to your own GitHub and then clone the forked copy on your machine. 
### Setup procedure
1. Fork this repository to your private user namespace using the GitHub UI.
2. Navigate to the directory of your choice through the Unix CLI. (e.g. `cd ~/Documents` to clone in your Documents folder)
3. Clone the forked repository to your local machine by running `git clone https://github.com/<your-namespace>/PlanForGrad`. Git will by default set a remote to the forked repository called `origin`.
4. Set another remote to the original repository with `git remote add upstream https://github.com/park-junha/PlanForGrad`.
### Verification
Run `git remote -v` to see all remotes. If you see a fetch and push to origin (remote to your forked repository) and a fetch and push to upstream (remote to this repository), you're all set.
## Workflow
Once your local repository is all set up, we can begin workflow.
### Verify master is up to date
Before beginning work on a new feature or issue, make sure your forked master is up to date with the upstream master.
1. Run `git fetch upstream` to fetch all updates on the whole project
2. Run `git checkout master && git merge upstream/master` to make sure your local master is up to date.
### Create a local branch
Each new feature, bugfix, etc. will be done in a new local branch. Each commit to the branch will only be pushed to the forked repository.
1. Create a new local branch on your repository: `git checkout -b feature/Feature-Name` or `git checkout -b bugfix/Bugfix-Name`
2. Run `git status` to highlight untracked or unsaved changes in red and tell you what local branch you are on
3. Use `git add` to add files you wish to track.
    - You can add a single file with `git add <filename>`
    - Add everything with `git add *` or `git add .`
    - Discard changes on a file with `git checkout -- <filename>`
4. When you are sure of your changes, run `git commit -m "Commit Message"`, with a brief summary of your changes
5. Synchronize your changes with the remote repository on GitHub by running `git push -u origin feature/Feature-Name`.
### Finalize changes
Once you are ready to finalize your branch to the master copy of the project, you will squash your branch's commit history to 1 commit, rebase the branch, and then open a pull request.
1. First, make sure your local master is up to date by running `git fetch upstream`. Your local upstream/master will now contain any new commits added to the original repository's master branch.
2. Run `git rebase -i upstream/master` to start the rebase process. An editor will open a log of commits.
3. Squash all commits to 1 commit. `pick` only the first commit and `squash` every other commit. Save and exit the editor.
4. You may need to fix some merge conflicts. Simply run `git status` to see which files need to be manually fixed and then add them with `git add`. Finish with `git rebase --continue`
5. Another editor will appear asking for a commit message for your new single, consolidated commit. Write a description of the branch's work as a whole, save, and exit the editor.
6. Push to your forked repository by running `git push -u origin feature/Feature-Name`, or `git push --force origin feature/Feature-Name` if you've already pushed to the fork previously.
7. Open a Pull Request using GitHub's UI to notify the maintainer of the original repository that your rebased branch is ready to be merged.
8. Once the branch on the fork is merged into the original repository's master branch, the local branches on both the repository and its fork can be deleted.
### Questions
If you need help with any of these, contact jpark3@scu.edu