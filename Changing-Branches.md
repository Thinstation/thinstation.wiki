From time to time, a new thinstation branch emerges. If you want to jump to a thinstation branch that was not a part of your original clone, you can use the following commands to do so.

git fetch origin \<Branch Name\>:\<Branch Name\>  
git checkout \<Branch Name\>  
ex.  
`git fetch origin 5.5-Stable:5.5-Stable`  
`git checkout 5.5-Stable`

You might also need to make sure your working area is compatible with a "Factory Reset". Make sure all your changes are backed-up, then nuke your checkout like this.  
`cd /thinstation`  
`rm -rf *`  
`git checkout -f`