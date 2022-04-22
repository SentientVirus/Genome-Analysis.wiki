OBS! This wiki section shouldn't be included in any project, this is just a section with useful GitHub commands.

What to do when there are changes both in the remote and local repository:
1. Type `i` in the text editor when the git log file opens
2. Write your commit message 
3. Press Ctrl+C, write `:wq` and hit Enter 

To delete files from commit:  
`git reset --soft HEAD~1`

To remove them from add (unstage):  
`git reset HEAD <file>`

Remove last changes to your file(s):  
`git stash`

Stage deletion of file:  
`git rm <file>`

If git refuses to merge unrelated histories, use:  
`git merge --allow-unrelated-histories`