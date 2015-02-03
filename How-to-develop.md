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

# Do a hotfix

Read about hotfixes in git flow: http://danielkummer.github.io/git-flow-cheatsheet/#hotfixes

Since we have public code review, we modify the procedure a bit - one person has to start the hotfix and another finishes it. Both do so locally. Here's how:

## Starting a codefix

The person who wants to make a hotfix does:

    git flow hotfix start 2015-02-03_1136_issue123_fix_blah

(Name the hotfix after whatever it is you're fixing, doesn't have to be an issue num if there isn't an issue for it).

Then publish it for public review:

    git flow hotfix publish 2015-02-03_1136_issue123_fix_blah

Finally, go on github and issue a pull request against **production** based on the branch you just pushed.

## Merging a codefix

If you see a pull request for a hotfix:

    git pull
    git checkout hotfix/2015-02-03_1136_issue123_fix_blah

Test that everything's OK and the desired effect is achieved. Then merge it:

    git flow hotfix finish 2015-02-03_1136_issue123_fix_blah

This will merge it into ```production``` and ```develop```, in that order.

Push all branches. (Checkout production, push, checkout develop, push.)

Push the tags ```git push --tags```.

Close the pull request on github afterwards and delete the hotfix branch from github. Do not use github's UI to merge hotfixes, just use git flow locally.

## But it's really urgent

OK then, just

    git flow hotfix start 2015-02-03_1136_issue123_fix_blah
    # do the fix
    git flow hotfix finish 2015-02-03_1136_issue123_fix_blah
    git checkout production
    git push
    git checkout develop
    git push
    git push --tags

Email emanuil@cottagelabs.com to get it rolled out ASAP. (It is urgent, right?)

# Make a release branch

TODO