When you are going to fix an issue, you need to the following things. Before you do anything, make sure you have forked, cloned, and set your upstream as follows

```bash
git remote add upstream https://github.com/WChrisK/Helion.git

# You can verify this worked with: git remote -v
```

1. Checkout to the latest version of master

```bash
# In case you are not on master
git checkout master

git pull upstream master
```

2. Start a new branch for the issue you are trying to fix.

```bash
git checkout -b cool-feature-name
```

3. Do your coding and add the feature

4. Commit and push your changes

```bash
git commit -m "Added cool new feature (fixes issue #578)"
git push origin cool-feature-name
```

5. Make the pull request from the main repository

6. Eventually after its accepted, you will want to pull the master branch into your master (and then push it to your main branch)

```bash
git checkout master
git pull upstream master
git push origin master
```

7. Delete the branch from your local/remote

```bash
$ git push --delete origin cool-feature-name
$ git branch -d cool-feature-name
```