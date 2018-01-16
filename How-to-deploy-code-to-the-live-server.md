# Dependencies

Clone the sysadmin repo at https://github.com/CottageLabs/sysadmin

You also need fabric installed:

```
sudo apt-get install fabric
```

When you have cloned the sysadmin repo, you may need to modify the fabfile.py in fabric/doaj, and replace "~/.ssh/cl" with the path to your ssh key.

# Prepare

1. do https://github.com/DOAJ/doaj/wiki/How-to-develop#set-up-git-flow
2. You might have done a hotfix or release - either way you should have a specific tag you can deploy. Remember to push tags up to central repo with ```git push --tags```.

# Release


Then:

```
cd fabric/doaj
fab update_doaj:branch=production,tag=thehotfixtag
fab reload_webserver
```

Alternatively, the above steps can also be achieved in one command with:
```
fab deploy_live:tag=thehotfixtag
```

Note that the full release process can take up to 15 minutes