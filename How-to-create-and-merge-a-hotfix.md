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

Push all branches.

    git checkout develop
    git push  # if it's a particularly complex fix you want to see on the test server first, stop here and wait for the build to deploy it, then double-check it on Test
    git checkout production
    git push

Push the tags ```git push --tags```. You must push both the individual branches and push the tags separately, --tags *only* does tags.

If you're having trouble pushing branches due to obsolete local branches, delete the local ones (so they're left on github only) or run this ```git config --global push.default simple```.

Using git flow to finish the hotfix should automatically close the pull request on github and delete the hotfix branch from github. Do not use github's UI to merge hotfixes, just use git flow locally.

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