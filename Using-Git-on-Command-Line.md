# Using Git on the Command Line

Using git on a command line, such as bash or powershell.

If you create an empty repository on GitHub, you will be presented with most of the command line instructions you need to start using git with your project.

![empty repo](assets/2018-06-25-(7).jpg)

<br>

## Getting Started

First, you need to open a command-line shell, such as powershell, or Git Bash (shown below).

![git bash](assets/gitbash-image3.png)

Then you need to navigate to the folder where you want to create your git repository.

| Useful Commands | | |
| --- | --- | --- |
| cd [path] | change directory | change the current working directory |
| mkdir [directory name] | make directory | makes a new folder in the current working directory |

## Create Repo

```bash
git init
```

## Add Files

```bash
git add [filename]
```

## Commit

```bash
git commit -m "comment on what your are committing"
```

## Add Remote

```bash
git remote add origin [URL]
```

You can find the remote URL on GitHub by clicking the 'Clone or download' button on the projects page.

![clone url](assets/AcceptAssignment033-https___github.com_SERC-Computing-_LI.jpg)

## Push to Remote

```bash
git push origin -u --all
```

<br>
<br>

## Other Useful Commands

```bash
git status
```
This will show a summary of the current status of the repo, what files have changed since the last commit, and if there are any untracked files.


```bash
git log --graph
```
This will show a list of all the commits, starting with the most recent.

```bash
git branch -a
```
`git branch` will show all the local branches in the current git repo. `git branch -a` will show all the branches, including remote branches.

```bash
git branch [new-branch-name]
```
To create anew branch, type 'git branch' followed by the new branch name. eg: `git branch feature-dev`

```bash
git checkout [branch-name]
```
To switch to a branch, use the 'checkout' command. This will change the code in the working tree to that in the branch. (You can also use `git checkout` with commit ids and tag names.)

```bash
git checkout -b [new-branch-name]
```
To create a new branch and switch to that branch out in one command, you can use the '-b' switch with the checkout command to create a new branch as you check it out.

```bash
git branch feedback --orphan
```
To create a detached branch (one that has no parent commits) you can use the '--orphan' switch with the branch command.

![git bash](assets/gitbash-image9.png)
