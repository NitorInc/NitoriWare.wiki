# Preamble

This Microgame coder intro is designed to give new programmers who signed up for the collab a chance to learn everything they'll need to know about making microgames. There are 3 parts, including an in-depth tutorial where you'll make a simple microgame called ReimuDodge.

**Confused?** If you've managed to just stumble in here and haven't signed up for the programming collab but are interested, please sign up [here](http://bit.do/nitorinccollab) first (signup is noncommittal).

**And before you begin,** make sure you have requested to be signed up for the ReimuDodge Team on the [Discord server](https://discord.gg/Fua4bgj), or, if you're not on Discord, notify us that you'll be attempting the tutorial.

_If you think there's anything in this guide we could explain better or add, just let us know!_

****

# Git

_(if you already know Git you can skip to the [[next part|Coder-Intro-Part-2:-Unity]]. Just make sure you read the checklist at the start!)_

For those unfamiliar with Git, it is a version control tool which allows groups to easily collaborate on software projects. It's essential that you get to grips with using it if you want to code a microgame.

## GitHub

GitHub is a handy site for storing Git repositories. It's what we use to keep NitoriWare secure and public. If you don't already have one, make a GitHub account [here](https://github.com/join?source=header-home).

## Getting Git

Git itself needs to be installed in some form on your computer. You have a couple of options here:

* **Command line client:**
Git is available for Windows, Mac and Linux and can be downloaded from the [Git website](https://git-scm.com/downloads). It will allow you to open up Git command line terminals anywhere on your computer using the context menu.

* **Desktop client:**
GitHub provides a very handy [desktop client](https://desktop.github.com/) which can be much simpler to use than the command line. For the purposes of this tutorial you are welcome to just use the desktop client. However, please make sure you read the [[section on keeping your fork up to date|Coder-Intro-Extra:-Useful-stuff#keeping-your-fork-up-to-date]] in the Extra section, since there are some limitations to the program.

### Learning Git
This tutorial is very helpful if you want to learn how the various git commands work: [try.github.io](https://try.github.io/)

If you get stuck with anything, don't hesitate to ask for help. Git can be pretty frustrating and unintuitive and it's very likely that others will have run into the same problem before.

## Getting started

### 1. Fork NitorInc/NitoriWare

On GitHub, fork the [NitoriWare repository](https://github.com/NitorInc/NitoriWare) by pressing the "Fork" button in the top right hand corner of the page. If you're not sure what this is doing, feel free to read up about forks [here](https://help.github.com/articles/fork-a-repo/). For now, we'll assume it went OK and you're ready to move on.

What you should have now is a copy of the project under your own GitHub username. The URL should look like this: 

`https://github.com/YOUR-USERNAME/NitoriWare`

This is what you'll be working with when coding your game. However, while you can make small modifications to the project on GitHub itself, in order to add microgame code you're going to need to clone this repository using Git.

### 2. Clone your repository

Now that you have a Git client (either the desktop program or a command line), you can go ahead and clone (Git speak for download) NitoriWare to your computer. Go to the GitHub page you were at earlier (making sure it is your own fork of the project and not NitorInc/NitoriWare) and then press the green "Clone or download" button in the middle right of the page.

You should see a pop-out that says "Clone with HTTPS" and a URL. Copy that URL into to "File > Clone repository..." for the desktop client, or type: `git clone https://github.com/<username>/NitoriWare.git` if you're on the command line (making sure you've opened Git bash in the directory you want to keep your code in).

Now you'll have a folder containing all of the NitoriWare code. This is, in fact, a Unity project. But before we open it up, lets create a branch for our changes.

### 3. Create a branch

We're now going to create a branch in our repository. This will let us add our own changes without affecting the main repository branch.

In preparation for the [[ReimuDodge microgame coding tutorial|ReimuDodge-Tutorial-Part-1]], we'll call this branch after the NitorInc convention for new game branches: **"Microgame/ReimuDodge/basic-functionality"**

#### On GitHub Desktop
Make sure your current repository is NitoriWare and select `Branch > New branch...` and call it **"Microgame/ReimuDodge/basic-functionality"**. Then, just click the "Publish branch" button and the new branch will be copied to GitHub and automatically set up for pushing new commits.

#### On the command line
Making sure your Git command line client is open inside your project folder, type:

```git checkout -b Microgame/ReimuDodge/basic-functionality```

The "-b" options tells Git that we want a new local branch and "checkout" switches your repo to the new branch. Now we need to push this branch to your repository on GitHub using:

```git push -u origin Microgame/ReimuDodge/basic-functionality```

This does two things: First, it sends information about the new branch to "origin", or your GitHub repository (try doing `git remote -v` to see). Secondly, the "-u" options tells your local Git client that, from now on, any commits to the basic-functionality branch should be pushed to the same branch on GitHub.

That's it. Now you should be able to see your branch by going to your fork on GitHub and clicking the "Branch" drop-down on the left (the default branch is "develop").

_Side note: Switching between branches can be confusing. Just remember that it's generally a good idea to commit **and push** all of your current changes before moving branches._

# Footnote

If you're still not sure how this Git magic works, or you'd just like a more comprehensive break-down of what's going on, take a look at this tutorial series:

[Introduction to Git - Core Concepts](http://youtu.be/uR6G2v_WsRA)

[Introduction to Git - Branching and Merging](http://youtu.be/FyAAIHHClqI)

[Introduction to Git - Remotes](http://youtu.be/Gg4bLk8cGNo) (Relevant for working with forks)

## Next up, [[Unity >|Coder-Intro-Part-2:-Unity]]
