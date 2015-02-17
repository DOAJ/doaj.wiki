# Release updated static_pages that @dommitchell edits

1. Review that the latest commits in static_pages make sense.

    If you need to, use ```git log -p``` to review the latest commits or go look at the branch on GitHub.

    ```git diff production static_pages``` will show you additions introduced in ```static_pages``` in green - but may not be very useful otherwise as it will have all the recent development work that's in production in red colour.

2. make a hotfix named something like 2015-02-03_1702_static_pages - see https://github.com/DOAJ/doaj/wiki/How-to-develop#but-its-really-urgent .

3. when in the hotfix branch, git merge static_pages . Review that the changes look reasonable by the summary git outputs.

4. finish it and release it - https://github.com/DOAJ/doaj/wiki/How-to-release-a-hotfix

## Why hotfix

Because git flow hotfix finish <hotfix> makes a tag for you. You need a tag to release the DOAJ codebase.