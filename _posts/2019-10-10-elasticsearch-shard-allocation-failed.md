---
layout: post
title: "Elasticsearch: Shard Allocation Failed"
date: 2019-10-10 12:55
last_modified_at: 2026-12-31 18:00
---

Elasticsearch is great, can handle (data) node failures really well depending 
on your index settings, replication etc... mostly automagically!

However sometimes when you have a network blip, or hardware issues you can run 
into problems and it only sort of recovers.

**TL;DR:** run the `allocation/explain` command to find out what's wrong, fix it, 
then run the `reroute?retry_failed` command.

Here's some helpful-ish commands you can run, in the order I'd run them:

* ```bash
curl -s -XGET 'localhost:9200/_cluster/health?pretty'
```
Tells you the state of your cluster, it should be green and you should have no 
unassigned shards.



* ```bash
curl -s -XGET 'localhost:9200/_cluster/allocation/explain?pretty'
```
Tells you why a shard allocation has failed. You need to sort the underlying 
issues that this highlights.



* ```bash
curl -H 'Content-Type: application/json' -XPUT localhost:9200/_cluster/settings -d '{ "persistent" :{ "cluster.routing.allocation.node_concurrent_recoveries" : 16 } }'
```
This makes recoveries go faster by letting the cluster do more recoveries 
simultaneously. The default is 2, and higher means more load on your nodes, so set 
it back once you're done by running the same command with `null` instead of `16`.

  This used to say `transient` instead of `persistent`, but Elastic no longer 
recommend using transient settings.



* ```bash
curl -H 'Content-Type: application/json' -XPOST 'localhost:9200/_cluster/reroute?retry_failed&pretty'
```
If you’ve sorted all your issues but there’s still unassigned shards for some 
reason it could be that you’ve hit the `index.allocation.max_retries` limit (default: 5) and you 
need to manually kick it into action.
