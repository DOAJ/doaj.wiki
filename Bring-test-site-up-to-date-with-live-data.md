1. Register the backup repo

    ```bash
    curl -XPUT 'http://localhost:9200/_snapshot/doaj_s3' -d '{
        "type": "s3",
        "settings": {
            "bucket": "doaj-es-backups",
            "region": "eu-west-1",
            "access_key": "the access key",
            "secret_key": "the secret key"
        }
    }'
    ```

2. Close the index for writing

    `curl -XPOST 'http://localhost:9200/doaj/_close'`

3. Start the restore (replace timestamp below). View list of backups at _snapshot/doaj_s3/_all and take most recent one.

    `curl -XPOST "http://localhost:9200/_snapshot/doaj_s3/snapshot_YYYY-MM-DD_HHMM/_restore"`

4. Remove the replica shards (which are needed on live, but on test there are only primaries)

    ```bash
    curl -XPUT 'localhost:9200/doaj/_settings' -d '
    {
        "index" : {
            "number_of_replicas" : 0
        }
    }'
    ```

5. Deregister the backup repo

    `curl -XDELETE localhost:9200/_snapshot/doaj_s3`