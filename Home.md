Welcome to the cmascience wiki!

Steps to rebuild the project and repo (replicability)

Enabling use of github pages to host documentation

Assuming the project has already been checked out locally


git checkout --orphan gh-pages
check if any files are present in the new branch (present from previous checked out branch)
ll
remove any files
git rm -rf .
Commit the changes to create the empty branch
git commit --allow-empty -m "root commit"
git push origin gh-pages
touch .nojekyll
git add .nojekyll
git commit -m "added .nojekyll"




