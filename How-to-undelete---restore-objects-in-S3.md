The s3fs buckets (doaj-sync-production and doaj-sync-test) have versioning enabled. They also have a cleanup rule which deletes objects permanently 365 days after they were first marked as deleted.

Within those 365 days, you can restore any object in those buckets using the AWS S3 web console, AWS SDK or AWS CLI (the CLI exposes this via `aws s3api`, not `aws s3`).

Here's a primer on doing it via the web console:

![image](https://user-images.githubusercontent.com/1190172/28460751-4a202d06-6e0b-11e7-9a3e-9439e366466b.png)
