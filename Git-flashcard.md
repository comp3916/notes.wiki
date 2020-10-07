To undo the most recent commit without losing the changes to the files themselves (so they can be committed again):

**$ git reset HEAD^**

To change the current branch to point at the same place as origin/master, destroying anything else that might have happened in the current branch previously:

**$ git reset --hard origin/master**

To undo the above git reset operation by recovering the previous HEAD from the reflog:

**$ git reset --hard HEAD@{1}**

To undo the most recent five commits and recommit their changes as a single commit:

**$ git reset --soft HEAD˜5**
**$ git commit**

To undo the most recent commit

**$git revert HEAD**