```python
# first run the interpreter, then the code below goes into that
# $ DOAJENV=production python

from portality import models
# pick the appropriate import for the type of job you're about to re-enqueue
from portality.tasks.ingestarticles import IngestArticlesBackgroundTask

# change the filters as appropriate
# you can safely do this procedure to jobs in status "queued" and "processing", possibly other statuses too.
jobs = models.BackgroundJob.q2obj(q='status:processing AND created_date:[2017-03-21 TO 2017-03-22]')
# verify the number is what you expect - check against the Background Jobs UI on the Admin part of the site
print len(jobs)

# if # of jobs looks ok - check background jobs tab first - then do the below
for job in jobs:
    IngestArticlesBackgroundTask.submit(job)
```