```bash
# change branch as needed
branch=qt5-embed-no-fluid
git clone https://github.com/lmms/lmms
git remote add jasp00 https://github.com/jasp00/lmms
git fetch jasp00
git checkout "$branch"
git cherry-pick ea386e9
git push origin "$branch"
```