# Development process

* Rebase your feature branches against develop as often as possible. Certainly when you push. Consider making a PR at that point if possible - more, smaller PRs are easier to review.

# Code style

* No bare exceptions.  Always specify an exception class, even if it is Exception
* Verify that Save operations succeed before proceeding
* No testing for truthiness.  Explicitly test for the situation you are expecting.
* Validate your inputs - if there is a list of allowed values, or a range, check it before using it
* All code should log its actions
* Inline/method documentation 
* Feature documentation
* Feature should be togglable/possible to disable if possible and it makes sense
* Python 3 syntax wherever possible
* Unit tests - tests should be parameterised wherever viable
* When editing a core resource, be sure you have locked it
* Unicode strings as much as possible
* Format of migration directory names: YYYYMMDD_ISSUENO_NAME
* Logging - all new logs should include a logrotate configuration that ensures they end up on S3 as part of the PR to introduce the new logging