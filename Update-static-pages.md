# Release updated static_pages

1. Review that the latest commits in static_pages make sense.

    If you need to, use ```git log -p``` to review the latest commits or go look at the branch on GitHub.

    ```git diff production static_pages``` will show you additions introduced in ```static_pages``` in green - but may not be very useful otherwise as it will have all the recent development work that's in production in red colour.

3. make a hotfix named something like 2015-02-03_1702_static_pages - see https://github.com/DOAJ/doaj/wiki/How-to-develop#but-its-really-urgent .

4. when in the hotfix branch, git merge static_pages . Review that the changes look reasonable by the summary git outputs.

5. Merge the hotfix - https://github.com/DOAJ/doaj/wiki/How-to-create-and-merge-a-hotfix

6. Release the code - https://github.com/DOAJ/doaj/wiki/How-to-deploy-code-to-the-live-server

## Why hotfix

Because git flow hotfix finish <hotfix> makes a tag for you. You need a tag to release the DOAJ codebase.

# Update static pages branch from production

Rebase static pages onto production.

```
git checkout production && git pull
git checkout static_pages && git pull
git rebase -i production
```

Fix any conflicts (i.e. Dom's changes conflict with hotfixes made to production or our releases). ```git status``` will tell you what to do at any time to mark conflicts as resolved after you've edited manually, cancel the rebase, whatever you need.

Finally, push the rebased branch back into github

```
git push --force origin static_pages
```