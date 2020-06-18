# Welcome to the cmascience wiki!

***


## Steps to rebuild the project and repo (replicability)

### Enabling use of github pages to host documentation

Assuming the project has already been checked out locally

```console
git checkout --orphan gh-pages
```

check if any files are present in the new branch (present from previous checked out branch)
```console
ll
remove any files
git rm -rf .
```

Commit the changes to create the empty branch
``` console
git commit --allow-empty -m "root commit"
git push origin gh-pages
mkdir -p docs/build
touch .nojekyll
touch docs/build/.nojekyll
git add .nojekyll
git add docs/build/.nojekyll
git commit -m "added .nojekyll"
```


Add redirect index at root to point to the docs/build subdir
<meta http-equiv="refresh" content="0; url=https://repo.github.io/folder/index.html">
Replace the nam eof the repo


Add a deploy key 
https://github.com/settings/tokens
and create new secrect DEPLOY_TOKEN, copy above token value into new secret 



