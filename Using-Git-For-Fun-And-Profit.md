# What is Git?

Git is a version control software a lot like SVN. It keeps track of revisions of your code to protect you from bad things happening. Git is the VCS solution the Linux kernel uses (and was written for that very purpose!). Git is different from SVN because its repositories are smaller, and the fact that the entire repository is stored locally when you work with it, so you only have to be online to “Push” back to the original repository. Git is also very awesome and is more conducive (In my opinion) to multiple people working on a code base. 

# Getting Started

To begin, make an account on github. I suggest using your university e-mail for simplicity's sake.
 
## Unix Based

Github provides a really good guide on setting up your machine to use git: http://help.github.com/linux-set-up-git/

## Windows Based

If you are on Windows, github has provided a pretty good guide to get started: http://help.github.com/win-set-up-git/
This is includes a pretty straightforward tool for manipulating the repository. Ideally, you should use console commands, I'll cover the basics.

# Development

## TL;DR

Look at these:

* http://book.git-scm.com/3_basic_branching_and_merging.html

* http://progit.org/book/ch1-3.html


First things first, you need to clone the repository to your machine by doing:

    git clone git@github.com:scj7t4/FREEDM.git

Next, lets get comfortable with git. Doing `git branch -a` will list all the branches, both local and remote. The currently checked out branch will be marked with an asterisk. Any branch that begins with remote/origin can't be checked out under normal circumstances.

Git's branching model is very cool. You can make an unlimited number of local branches, and if you need to you can push them to become remote branches. This allows for more experimentation and a higher number of local commits because there is no penalty for making them. If something doesn't work out, you just go back to an older revision, and no one has to know. So, to start with, lets make a new branch off of master for local development:

    git checkout -b partytime

`git checkout` switches the working directory to the specified branch. By using the `-b` flag, we are indicating we want to make a new branch and switch to it. After this, to switch to the partytime branch, all you need to do is `git checkout partytime`. To create a branch without checking it out do `git branch newname`, which will make a new branch from the current HEAD.  If you want to make a new branch based off a branch other than HEAD, add that branch as an additional argument.  For example, to check out a side branch from our github:

    git checkout -b localbranchname origin/remotebranchname

To add a file, you simply do `git add filename`. When you add a file, you stage it for your next commit, which means git takes a snapshot and waits for you to commit. More about that shortly.

Now, lets pretend we've done a little bit of work on our branch and now we want to make a commit. To start with, we can see what we've done by doing `git status`. If you haven't done anything, it looks a lot like this:

    # On branch local-dev
    nothing to commit (working directory clean)

If you've made changes, you'll see something very similar to SVN status. Git splits everything to two sections, changes that you've "staged" to commit and changes that you haven't staged. If a file is tracked, it is only staged to be committed if you add it again. Once you have done `git add` on all the files you have changed, you just need to do `git commit` to make your commit. To prevent having to do `git add` a million times, you can use the shortcut `git commit -a` to stage all the files in tracking for a commit (and then do the commit). Remember, there is no penalty for a local commit, and we can bundle them together for when we do a push, so commit frequently!

Now, lets get the changes we've made locally to the remote repository. We have two options for doing this, if the code we've done can go into our trunk, we can merge it into master, otherwise, we can create a new remote branch. To put the code into the trunk, start by checking out master by doing `git checkout master`. Then, make sure it is up to date by doing `git pull`. Then, we can do a merge by doing `git merge somebranch`. Git will try to do as much of the merge as possible automagically, but if it can't figure something out, it will tell you there is a conflict and ask you to resolve it manually: http://book.git-scm.com/3_basic_branching_and_merging.html has a brief description of this workflow and shows an example of merge conflicts.

Alternatively, you can push your branch to make it a remote branch. This is handy if you want to have something that multiple people working on in parallel to the trunk. To do this simply do `git push origin localbranchname`
