# Production / Live

![Diagram of the current setup](https://cloud.githubusercontent.com/assets/1190172/21721381/09457884-d420-11e6-93a4-c2b25fc49b7c.png)

## The machines

### Gateway

Serves as HTTP and HTTPS termination point for doaj.org and *.doaj.org. Forwards traffic received on the HTTP and HTTPS ports to the application server.

Accepts traffic on port 9200 as well, and forwards it to one of the 3 index machines using the default nginx algorithm (most probably round robin) for load-balancing a section defined with the phrase "upstream [name, e.g. index_servers]".

### Application server

Runs the DOAJ live application under supervisord. Accepts connections on the HTTP port for that purpose.

Sends requests to "gateway:9200" when it wants to talk to the Elasticsearch cluster.

### Index machines

House the Elasticsearch cluster. Accept connections on ports 9200 from the gateway (for HTTP interactions with ES) and 9300 (for intra-cluster communication between the 3 index machines).

## Replication

### The replication repository

Each machine has a replication repository located at /home/cloo/repl . This is also paired with a private git remote on the CL bitbucket account.

Calling repl/replicate.sh will copy the replication repository across all machines, automatically commit and git push to the private git remote. Each time a deployment happens, once it's finished doing everything, it should call `repl/replicate.sh`. The same applies if a manual change needs to be made - e.g. if the Elasticsearch server configuration needs changing, the files in repl/index/elasticsearch/ need to be modified on the gateway machine, and then `repl/replicate.sh` needs to be called manually to propagate the changes to the index machines.

### Structure of the replication repository

The folders under repl/ serve various purposes:

- gateway/ contains files to be used on the gateway machine
- index/ contains files to be used on the index machines
- ips/ contains a few text files, each of which contains 1 or more internal IP addresses on each line. repl/ips/index contains the 3 IP addresses of the 3 index machines for example - and so on. This is used by the repl/replicate.sh script.
- production/ contains the files to be used on production application servers, e.g. the DOAJ live app server. production/doaj/ contains the entire virtual environment of the DOAJ (python libraries and all), production/doaj/src/doaj/ contains the DOAJ git code repository. production/doaj/src/doaj/production.cfg is of particular interest, and is .gitignore-d by the DOAJ code repository it sits within.
- staging/ contains files to be used on staging application servers, same structure as production/
- test/ contains files to be used on test application servers, same structure as production/

A number of these folders need to have certain files present (e.g. supervisor, nginx, AWS S3 configurations), but because these files do not change between machine types (index vs. app server vs gateway), they're reused by symlinks. To illustrate:

    cloo@doaj-gate:~/repl$ ls -l production/s3cmd
    lrwxrwxrwx 1 cloo cloo 16 Mar  6  2015 production/s3cmd -> ../gateway/s3cmd

The s3cmd folder in this case only really exists within repl/gateway/s3cmd - all other machine types just link to that. Of course, where customisation per machine type is needed, you can remove the symlink and put modified files in the same place.

# Test

TODO fill in