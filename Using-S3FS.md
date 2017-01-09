1. Add the equivalent lines to your dev.cfg files:

  ```python
  S3FS_BUCKET="doaj-test-sync"
  S3FS_CREDS_PATH="/home/emanuil/cl/doaj/src/doaj/.s3fs-credentials"
  S3FS_MOUNT_DIR="/home/emanuil/cl/doaj/s3fs"
  ```

  Change the bucket name to an empty one that you create yourself if you don't want all of the test server's S3FS files synced to your computer.

2. Create a .s3fs-credentials file of the form `YOUR_AWS_ACCESS_KEY:YOUR_AWS_SECRET_KEY` on 1 line. Put it in the root of your DOAJ repo. Ask @emanuil-tolev if you don't have your CL S3 keys, he'll help you generate new ones (and might be able to do it yourself via AWS IAM).

3. Make sure the directory you put into the S3FS_MOUNT_DIR variable exists and is empty.
4. Run `deploy/install_s3fs.sh`
5. Run `python deploy/mount_s3fs.sh`