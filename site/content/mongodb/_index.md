---
title: mongodb
---

## Overview



{{< panel style="danger" >}}
Jsonnet source code is available at [github.com/grafana/jsonnet-libs](https://github.com/grafana/jsonnet-libs/tree/master/mongodb-mixin)
{{< /panel >}}

## Alerts

{{< panel style="warning" >}}
Complete list of pregenerated alerts is available [here](https://github.com/monitoring-mixins/website/blob/master/assets/mongodb/alerts.yaml).
{{< /panel >}}

### MongodbAlerts

##### MongodbDown

{{< code lang="yaml" >}}
alert: MongodbDown
annotations:
  description: MongoDB instance {{ $labels.instance }} is down.
  summary: MongoDB instance is down.
expr: (mongodb_up{}) == 0
for: 5m
labels:
  severity: critical
{{< /code >}}
 
##### MongodbReplicaMemberUnhealthy

{{< code lang="yaml" >}}
alert: MongodbReplicaMemberUnhealthy
annotations:
  description: MongoDB replica set member {{ $labels.member_idx }} of {{ $labels.rs_nm
    }} is unhealthy.
  summary: MongoDB replica member is unhealthy.
expr: (min by (job,mongodb_cluster,member_idx,rs_nm) (mongodb_rs_members_health{}))
  == 0
for: 5m
labels:
  severity: critical
{{< /code >}}
 
##### MongodbReplicationLag

{{< code lang="yaml" >}}
alert: MongodbReplicationLag
annotations:
  description: MongoDB replication lag is more than 60s (instance {{ $labels.instance
    }}).
  summary: MongoDB replication lag is exceeding the threshold.
expr: (mongodb_mongod_replset_member_replication_lag{state="SECONDARY", self="1",
  }) > 60
for: 5m
labels:
  severity: critical
{{< /code >}}
 
##### MongodbReplicationHeadroom

{{< code lang="yaml" >}}
alert: MongodbReplicationHeadroom
annotations:
  description: The oplog window of replica set {{ $labels.set }} in {{ $labels.mongodb_cluster
    }} is shorter than the time its furthest-behind secondary is behind the primary.
  summary: MongoDB replication headroom has run out.
expr: |-
  (avg by (job,mongodb_cluster,set) (
    (
      (mongodb_mongod_replset_oplog_head_timestamp{} - mongodb_mongod_replset_oplog_tail_timestamp{})
      - on (job,mongodb_cluster,service_name,instance) (
        avg by (job,mongodb_cluster,service_name,instance) (mongodb_rs_members_optimeDate{member_state="PRIMARY", })
        - min by (job,mongodb_cluster,service_name,instance) (mongodb_rs_members_optimeDate{member_state="SECONDARY", })
      ) / 1000
    )
    * on (job,mongodb_cluster,service_name,instance) group_left (set)
    group by (job,mongodb_cluster,service_name,instance, set) (mongodb_mongod_replset_my_state{})
  )
  ) <= 0
for: 5m
labels:
  severity: critical
{{< /code >}}
 
##### MongodbNumberCursorsOpen

{{< code lang="yaml" >}}
alert: MongodbNumberCursorsOpen
annotations:
  description: Too many cursors opened by MongoDB for clients (> 10000) on {{ $labels.instance
    }}.
  summary: MongoDB number of cursors open too high.
expr: (mongodb_mongod_metrics_cursor_open{state="total", }) > 10000
for: 2m
labels:
  severity: warning
{{< /code >}}
 
##### MongodbCursorsTimeouts

{{< code lang="yaml" >}}
alert: MongodbCursorsTimeouts
annotations:
  description: More than 100 cursors a minute are timing out on {{ $labels.instance
    }}.
  summary: MongoDB cursors timeouts are exceeding the threshold.
expr: |-
  (
    rate(mongodb_mongod_metrics_cursor_timed_out_total{}[5m])
   * 60) > 100
for: 2m
labels:
  severity: warning
{{< /code >}}
 
##### MongodbTooManyConnections

{{< code lang="yaml" >}}
alert: MongodbTooManyConnections
annotations:
  description: Too many connections to MongoDB instance {{ $labels.instance }} (>
    80%).
  summary: MongoDB has too many connections.
expr: |-
  (100 * sum by (job,mongodb_cluster,service_name,instance) (mongodb_connections{state="current", })
  / sum by (job,mongodb_cluster,service_name,instance) (mongodb_connections{state=~"current|available", })
  ) > 80
for: 2m
labels:
  severity: warning
{{< /code >}}
 
##### MongodbReadRequestsQueueingUp

{{< code lang="yaml" >}}
alert: MongodbReadRequestsQueueingUp
annotations:
  description: MongoDB read requests are queueing up on {{ $labels.instance }}.
  summary: MongoDB read requests are queueing up.
expr: (delta(mongodb_mongod_global_lock_current_queue{type="reader", }[5m])) > 0
for: 5m
labels:
  severity: warning
{{< /code >}}
 
##### MongodbWriteRequestsQueueingUp

{{< code lang="yaml" >}}
alert: MongodbWriteRequestsQueueingUp
annotations:
  description: MongoDB write requests are queueing up on {{ $labels.instance }}.
  summary: MongoDB write requests are queueing up.
expr: (delta(mongodb_mongod_global_lock_current_queue{type="writer", }[5m])) > 0
for: 5m
labels:
  severity: warning
{{< /code >}}
 
## Dashboards
Following dashboards are generated from mixins and hosted on github:


- [mongodb-cluster](https://github.com/monitoring-mixins/website/blob/master/assets/mongodb/dashboards/mongodb-cluster.json)
- [mongodb-instance](https://github.com/monitoring-mixins/website/blob/master/assets/mongodb/dashboards/mongodb-instance.json)
- [mongodb-logs](https://github.com/monitoring-mixins/website/blob/master/assets/mongodb/dashboards/mongodb-logs.json)
- [mongodb-overview](https://github.com/monitoring-mixins/website/blob/master/assets/mongodb/dashboards/mongodb-overview.json)
- [mongodb-replicaset](https://github.com/monitoring-mixins/website/blob/master/assets/mongodb/dashboards/mongodb-replicaset.json)
