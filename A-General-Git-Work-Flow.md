This article describes a general workflow for using Git with as few hiccups as possible.

## Synchronizing With Master

Before you begin work, it is recommended you first make sure your local repository is aware of any changes on the remote repository:

    git fetch

This will tell Git to go to the remote origin and see if there are any changes. If there are it will make a note of them. When you do git status, you might see something like this:

> \# On branch master

> \# Your branch is behind 'origin/master' by 5 commits, and can be fast-forwarded.

> \#

If you want to bring the remote changes into your local master, you can then execute:

    git merge origin/master

To bring them into your master. Alternatively, you can issue git pull which is equivalent to:

    git fetch && get merge

## Preparing To Do Work

Now that your master is up to date, you can create a local branch you will make all your changes in. I suggest making a helpful name to describe what your goal is in a branch. Branching is cheap and you should do it frequently if your goals change or you want to try something you aren't sure about.

    git checkout -b newbranchname

The above will check out a branch. The -b option indicates you want to create the branch before making it.

Now you can make your changes and test them, committing frequently.

## Putting Changes Back On The Remote Repository

When you are ready to put your changes back into the remote repository, first see if there have been any changes to master since you started working:

    git checkout master
    git pull

If you haven't made any changes in master, this should happen without conflicts. Now, switch back to your branch.

    git checkout newbranchname

If there have been changes in master, when we would merge our branch back into master we would have to resolve conflicts. Instead of trying to resolve them in master, we will resolve them in our local branch. Make sure you have committed before doing this next step. To do this, we will do a rebase, which changes where our branch diverged from master. In our local branch, we issue:

    git rebase master

This does a special type of merge that will figure out what conflicts exist (if any) of your branch against the current master vs. your branch. Once you resolve those conflicts and commit, any merge you do against master you do should have no conflicts. If you've been a good git user though you've made a lot of commits on your local branch. To make it so your merge doesn't cause a million-billion commits to the remote repository, you can do a squash merge:

    git checkout master
    git merge --squash newbranchname

This will group all the changes you've made in new branch and let you group them all the changes into one commit that you will merge into master.

    git push

Hooray!



