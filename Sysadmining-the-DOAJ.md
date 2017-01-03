## Upgrading Index Machines

To reboot or update all index machines in turn:

1. Keep an eye on cluster state and shard allocation with the [marvel dashboard](https://monitordoaj.cottagelabs.com/_plugin/marvel) - before you start, ensure the cluster is in green state, and that each active shard has a replica on a different machine.

1. SSH into ```doaj-gate``` which is the access point for the cluster. Use the following command to disable shard reallocation:
    ```
    curl -XPUT -s "http://gateway:9200/_cluster/settings" -d '{
        "transient" : {
            "cluster.routing.allocation.enable" : "none"
        }
    }'
    ```
    You should see the following response:
    ```
    {"acknowledged":true,"persistent":{},"transient":{"cluster":{"routing":{"allocation":{"enable":"none"}}}}}
    ```

1. Prevent new data from being routed to the machine we are taking offline temporarily, by commenting out its IP address in the ```upstream index``` section of ```/etc/nginx/sites-enabled/gateway``` and reloading ```nginx``` with:
    ```nginx -t && sudo nginx -s reload```

1. You are now free to SSH into the machine you are maintaining, stop its ```elasticsearch``` service, perform upgrades, restart the machine, etc.

1. When you've finished on the index machine, check that its ```elasticsearch``` is running again, then re-enable shard allocation on ```doaj-gate```:
    ```
    curl -XPUT -s "http://gateway:9200/_cluster/settings" -d '{
        "transient" : {
            "cluster.routing.allocation.enable" : "all"
        }
    }'
    ```

And un-comment the IP address in ```/etc/nginx/sites-enabled/gateway```, and reload ```nginx``` again.

**Before repeating the procedure for another machine in the cluster, ensure the cluster is once again in green state!**