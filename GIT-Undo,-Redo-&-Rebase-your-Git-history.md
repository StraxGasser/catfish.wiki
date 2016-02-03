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
![images/image002.jpg](images/image002.jpg)

##“Undo” a commit using git reset

>Situation:  undo commits from the history, but not lose the changes made to the files.
How to undo a local commit?

'git log –oneline'<br>
![images/image003.jpg](images/image003.jpg)

**git reset <commit>**

![images/image004.jpg](images/image004.jpg)