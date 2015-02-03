# Prepare

1. do https://github.com/DOAJ/doaj/wiki/How-to-develop#set-up-git-flow
2. do the hotfix (either the reviewed fix route with a pull request against production, or if very very urgent do it all on your machine): https://github.com/DOAJ/doaj/wiki/How-to-develop#do-a-hotfix

# Merge the hotfix
See this link for shorthand list of commands - read after ```git flow hotfix finish```: https://github.com/DOAJ/doaj/wiki/How-to-develop#but-its-really-urgent

This should make a tag (view all tags with ```git tag -n```) and you should have pushed it with ```git push --tags``` by now.

# Release

Clone the sysadmin repo at https://github.com/CottageLabs/sysadmin

```
cd fabric/doaj
fab update_doaj:branch=production,tag=thehotfixtag
fab reload_webserver
```