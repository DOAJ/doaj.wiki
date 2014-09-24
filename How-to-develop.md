# Develop a new feature

```
git checkout develop
git pull
git checkout -b 300_incredible_feature  # 300 == issue num
```

Make some awesome changes.

```
git push  # follow the resulting to push your branch up to github
```

Go to drone.io and check your build. You can track its progress in real-time, and you will also get an email.

If the tests pass on Drone, make a pull request against develop on github. Put a link to the Drone build in the text of the pull req.

## Update a pull request

Add some commits locally. Then simply ```git push```. Update the text of the pull req with a link to the new Drone build which will start automatically.

# Merge a pull request

```
git pull
git checkout the_branch_to_merge
```

Check everything is OK. Check that the drone build for that branch was successful. Use github's interface to merge the branch into develop and then delete it.

# Do a hotfix

# Make a release branch