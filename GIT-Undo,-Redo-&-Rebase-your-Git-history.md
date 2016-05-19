>Topics to be reviewed:

* Reset    
   deleting commits
 * --hard
 * --soft
 * --mixed
* Reflog    
    How to recover changes after changing “history”
* Revert   
    Undo commits by applying reversing changes
* Rebase

##GIT commit –amend

Let’s do some changes an commit them.
![images/image001.jpg](images/image001.jpg)

Made a commit but I am not happy with the commit message.  Here’s how to change an existing commit message. 
<br>![images/image002.jpg](images/image002.jpg)

##“Undo” a commit using git reset

>Situation:  undo commits from the history, but not lose the changes made to the files.
How to undo a local commit?

`git log –oneline`
<br>![images/image003.jpg](images/image003.jpg)

**`git reset <commit>`**
<br>![images/image004.jpg](images/image004.jpg)

This corresponds to the third form of reset listed on the man page, which sets the current branch head (HEAD) to <commit>.

 
After reset the commits in the log are gone, but the working directory has not changed.

`git log –oneline`
<br>![images/image004.jpg](images/image005.jpg)

`git status`
<br>![images/image006.jpg](images/image006.jpg)
You may reset several commits and may re-commit all changes at once in a single commit.


##Git reset --hard

>Situation: Local commits and changes in the working directory.

How to throw away all local commits and changes and reset the local repository to the state of the origin repository?
<br>![images/image007.jpg](images/image007.jpg)


##Git reflog

>Situation: Commits were reset –hard. So the work is removed from the log and your working directory.

`Git log --all --decorate –online`
<br>![images/image008.jpg](images/image008.jpg)

Do a `Git reset –hard`.

Now, the two topmost commits are removed from the history:

`Git log --all --decorate –online`
<br>![images/image009.jpg](images/image009.jpg)

But the reflog shows what was done:

**`Git reflog`**
<br>![images/image010.jpg](images/image010.jpg)

##When not to use reset

Never reset commits which are on a remote repository.

>Situation:  The changes introduced by the last commit should not be in the remote repository.

`Git log --online --decorate`
<br>![images/image011.jpg](images/image011.jpg)

>Reason: Other developers get problems when finding a commit their work is potentially based on has been removed.

##Git revert

Reverts the effects of commits by doing the inverse to the commits changes.
Revert does that by creating new commits and does not manipulate the history.

>Situation: The effects of some commits should be reverted from HEAD, such as if they were never made. The commits are on a remote repository, so you cannot use git reset.

**`Git revert <commit ref>`**
<br>![images/image012.jpg](images/image012.jpg)

Revert Creates a new commit and presents an editor of a auto generated commit message.

Notice, the commit to be reverted  `49b368c` is not touched, but the new commit created by git revert makes it appear it had never happened.


##Git rebase
(Forward-port local commits to the updated upstream head.  Rebase can be used to rebase the branch-point.)

>Intention here: Re-write or overwrite the local history that has not yet been shared with others.  Use the symbolic name origin/master to refer to the reference point to where the local changes start.
    
>Situation:
Several individual commits of files featuresx.txt have been made locally. Origin is at cec5805, so the local branch is seven commits ahead.

`Git log --oneline`
<br>![images/image013.jpg](images/image013.jpg)

**`git rebase –i  origin/master`**

The current branch is reset to `<upstream>`.  This has the exact same effect as git `reset --hard <upstream>`.

The commits that were previously saved into the temporary area are then reapplied to the current branch, one by one, in order.

The –i option is for interactively choosing the commits to be re-applied. A text file is shown listing the commits allowing annotating every commit with one of the following commands.
<br>![images/image011.jpg](images/image014.jpg)
<br>![images/image012.jpg](images/image015.jpg)

Command squash collapses all marked commits into one.