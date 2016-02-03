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

Situation: Local commits and changes in the working directory.
How to throw away all local commits and changes and reset the local repository to the state of the origin repository?
<br>![images/image007.jpg](images/image007.jpg)