Git is a distributed revision control system. Unlike Subversion and 
others, there is no main-repository. Every developer has an equivalent 
copy of the projects source code and its history.

## Getting started

Most probably you figured the clone part out by yourself:

<code>$ git clone git://github.com/performous/performous.git</code>

This will create a clone of the repository on your local harddisk with 
branch "master" checked out by default.

If this is the first time you are using Git, be also sure to set your name and email before committing:

<code>$ git config --global user.name "My Name"</code>

<code>$ git config --global user.email "myemail@example.com"</code>

## Hacking

To update your working copy do a simple:

<code>$ git pull</code>

Discover and investigate changes others made:

<code>$ git log</code>

<code>$ git show <commit-hash>		(omit <commit-hash> to see latest)</code>

Note that only a few characters (of 40) from the commit hash id is needed.

Discovering and investigating your changes isn't any different than 
subversion:

<code>$ git status</code>

<code>$ git diff <file>				(omit <file> to see all changes)</code>

It is useful to examine <code>git status</code> and <code>git diff</code>
before each commit (and possibly after adding new files) to make sure
there are no unwanted changes. <code>Git status</code> also gives hints
about possible actions to take next.

Committing changes in git usually takes two steps. First add the files 
you want to commit:

<code>$ git add <files></code>

Next create a new commit. This will invoke a text editor which allows 
you to enter a commit message and have a last glance at what changed:

<code>$ git commit</code>

You can also pass -a parameter to add all your changes (and bypass the
git-add stage). This is what most users will probably usually do, but
using <code>git add</code> is still required if you are adding new files.

These operations won't interact with the main repository
in any way and no internet connection is needed. All that is altered is
your local repository.

If you are not sure what you should do next, git status usually provides
some good suggestions.

## Sharing

When you become a developer of performous, you'll probably already have
a clone of the performous repository. To be able to push, you need to
change the project url with this command (substitute your username there,
without the angle brackets):

<code>$ git config remote.origin.pushurl https://<GitHub username>@github.com/performous/performous.git</code>

To push your changes into the internet simply do:

<code>$ git push</code>

## Branching

Doing development happens usually on private branches, only existing in 
your own repository and invisible to others. You can create a new branch 
with the following command:

<code>$ git checkout -b <new-branch></code>

It will take all your changes to a new branch, and you can continue 
working. If you want to switch branches, you can do this by typing

<code>$ git checkout <branch></code>

No internet access is required, but you must have a "clean" working
directory, i.e. changes must be committed.

For sharing your work with other developers it's best to bring your 
changes back to master. This can either be done with a merge, or with a 
rebase:

<code>$ git checkout master</code>

<code>$ git merge <your-branch></code>

This will create a new commit which records the merge. To avoid 
cluttering history with merge commits it's sometimes good to rebase your 
work. This results in nicer, more linear history, but is also a 
dangerous task, as this commands rewrites history (and in the worst case 
can destroy **your local** repository):

<code>$ git rebase master</code>

In other words, the command above will make your local branch look as if you just had branched from master, then made your changes on top of that.
If you want a more detailed explanation of what rebasing does (compared to merging) the following article might provide the light you look for: [git merge vs git rebase](http://www.jarrodspillers.com/2009/08/19/git-merge-vs-git-rebase-avoiding-rebase-hell/)

### Upstream

Working with github you often has to sync your local master branch with the upsteam master branch.

<code>
$ git switch master
$ git fetch upstream # requires 'git remote add upstream git@github.com:performous/performous.git'
$ git merge upstream/master
$ git push
</code><br>

Now you should do a rebase onto master for all your pending feature branches.

## Tricks

If you have already learned the basics of Git, you may find the following
things useful.

### Stash

If you e.g. need to do a hot-fix or switch branch, but you are in a middle
of some hacking you don't want to commit just yet, you can use stash to
put your changes aside, "under the carpet":

<code>$ git stash</code>

When you are ready to continue, just type:

<code>$ git stash pop</code>

If you want to keep the stuff in the stash, use 'apply' instead of 'pop'.
You can have multiple things stashed away at once.

### Bisect

If you find a bug and don't know when it was introduced, git bisect is handy.
It will give you commits to test using binary search, allowing for a quick
pin-pointing of the dirty commit.

<code>$ git bisect start HEAD bugfree-commit-id</code>

The command above assumes that the current commit is buggy and the bugfree-commit-id
is a working one from the history. Git gives you a commit to test and you tell it
if it was good or bad:

<code>$ git bisect good</code>

<code>$ git bisect bad</code>

When the search is ready, you get the first dirty commit and it shouldn't be too hard to see where the bug is. To quit bisecting, use:

<code>$ git bisect reset</code>

### Cherry-pick

If you e.g. committed to a wrong branch and don't want to merge the whole
branch, you can cherry-pick (merge) just the one commit:

<code>$ git cherry-pick <commit-hash></code>

### Rebase explained
So for starters;
With rebasing you put your changes on top of another branch, this ensures that you will always test with the latest version
You can easily rebase with <code>git fetch origin</code> & <code>git rebase -i origin/master</code>. This rebases your changes upon remote master. The <code>-i</code> is for interactive mode. This opens up an editor where you can pick different modes per commit. The ones im using most: <code>fixup</code>, <code>pick</code>, <code>drop</code>

<code>Fixup</code>: squashes the current commit into the previous one and removes the current commit.
<code>Pick</code>: keeps the commit
<code>Drop</code>: drops the commit

You can also reorder commits by moving the entire line to another line

If merge conflicts occcur, solve them in your favorite editor