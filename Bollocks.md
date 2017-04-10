Per https://github.com/LMMS/lmms/pull/3489#issuecomment-292976079

To reduce the merge conflicts in the sf2 tug-of-war, we should always leverage the same exact commit when re-enabling it.  This should make PRs easier to automatically merge.


```bash
# change branch as needed
branch=qt5-embed-no-fluid
git clone https://github.com/lmms/lmms

# next two lines can be removed once ea386e9 is merged upstream
git remote add jasp00 https://github.com/jasp00/lmms
git fetch jasp00

git checkout "$branch"
# enables SF2 support
git cherry-pick ea386e9
git push origin "$branch"
```