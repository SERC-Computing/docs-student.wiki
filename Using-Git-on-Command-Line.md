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
git add filename
```

## Commit

```bash
git commit -m "comment on what your are committing"
```

## Add Remote

```bash
git remote add origin URL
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

![git bash](assets/gitbash-image9.png)