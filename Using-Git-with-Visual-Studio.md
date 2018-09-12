# Using Git with Visual Studio

Visual Studio has git integration built in. This means that you don't have to use a different program to use version control. You can do everything* from within Visual Studio.

(* some git commands, you will still have to use a command line)

<br>

## Create Repo

![create project](assets/2018-06-22_LI.jpg)

When you create a new project in Visual Studio, you will be given the option to also create a local git repository to track changes in your project. On the 'New Project' form, there is a tick box towards the bottom right of the form 'Create new Git repository'. _Tick_ this box.

This is the best way to create a git repository when working with Visual Studio. Special files will be created that configure the git repo to work well with Visual Studio. (.gitignore and .gitattributes files)

<br>

## Add Remote

1. To add a remote repository you first need to open the 'Team Explorer' window.

![team explorer](assets/2018-06-25-(9)_LI.jpg)

2. _Click_ the **Home** icon on the Team Explorer menu.
3. _Click_ the **Sync** button on the Home menu.

This will open the syncronisation menu.

![syncronisation](assets/2018-06-25-(11)_LI.jpg)

**DO NOT** click the 'Publish to GitHub' button. I know this is counter-intuitive, but the 'Publish to GitHub' button will create a new repository on GitHub. You want to add a repository that already exists.

_Click_ the 'Publish Git Repo' button instead. This will open a text field.

![publish repo](assets/2018-06-25-(14)_LI.jpg)

Paste (or type) the URL of your remote repository into the text field..

_Click_ the 'Publish' button.

<br>

## Add Files

todo

## Commit

todo

## Push to Remote

todo

