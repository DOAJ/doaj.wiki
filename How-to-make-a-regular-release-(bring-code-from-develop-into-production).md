# Make a release

## Prepare

Prepare git flow as per https://github.com/DOAJ/doaj/wiki/How-to-develop#set-up-git-flow

Then

```
git checkout production
git pull
git checkout develop
git pull
```

Check develop branch is working as you want it to.

Read http://danielkummer.github.io/git-flow-cheatsheet/#release (just 30-60 seconds) to get an idea of what releases are in git flow from the original docs.

## Make a release branch

Change timestamp and name of release as appropriate. This will become the name of the tag later.

```
git flow release start 2015-02-06_1639_name_of_release
```

At this point it's probably useful to increment the version number of the DOAJ in ```settings.py``` and ```setup.py```. This will be committed to the release branch.

Finish the release with:
```
git flow release finish 2015-02-06_1639_name_of_release
git checkout develop
git push
git checkout production
git push
git push --tags
```

This creates the tag necessary for development.

See the how to deploy / release page on information for how to actually put your new release on the live servers.