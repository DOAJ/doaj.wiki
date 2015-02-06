# Set up git flow

```
sudo apt-get install git-flow
cd <doaj repo>
git flow init  # add -f to redo git flow config if you make a mistake or need to update it
```

The branch for "bringing forth production releases" is called ```production```. The branch for next-release development is called ```develop```. Everything else is as per the defaults.

# Develop a new feature

```
git checkout develop
git pull
git checkout -b feature/300_incredible_feature  # 300 == issue num
```

Make some awesome changes.

```
git push  # follow the resulting to push your branch up to github
```

Go to codeship.com and check your build. You can track its progress in real-time, and you will also get an email.

If the tests pass on Codeship, make a pull request against develop on github.

## Update a pull request

Add some commits locally. Then simply ```git push```. Update the text of the pull req with a link to the new Drone build which will start automatically.

# Merge a pull request

```
git pull
git checkout the_branch_to_merge
```

Check everything is OK. Check that the drone build for that branch was successful. Use github's interface to merge the branch into develop and then delete it.