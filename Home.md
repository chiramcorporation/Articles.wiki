# Welcome to the Articles wiki! #
## How to push Fresh project source files into a Remote Git project? ##
Run the below commands at the Project Root folder

==> git init  
==> git add *.*  
==> git commit -m [YOUR COMMIT MESSAGE]  
==> git branch -M main  
==> git remote add origin [YOUR GIT REPO URL(.git)]  
==> git push -u origin main

Run the Below Command to push entire repository and all Branches

==> git push REMOTE_URL --mirror