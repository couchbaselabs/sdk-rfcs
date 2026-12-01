# Meta

* RFC Name: Enhanced Supportability
* RFC ID: 86
* Start-Date: 2026-12-01
* Owners: Graham Pople
* Current Status: DRAFT

# Summary and Motivation

This work improves the supportability of the SDKs, so that issues may be more swiftly triaged by Couchbase, leading to a better experience for users.

It addresses specific requests from the support team, and also integrates lessons learnt over the years across the SDKs, so that all SDKs are benefiting from the knowledge.

# General Design

Core design aims:

* A user's logs always contain enough context to triage common issues, without needing to reproduce them with extra logging enabled, and without third-party dependencies such as an OpenTelemetry/Prometheus/APM setup being available.
  * A particular note here is that reproducing an issue with fuller logging is often a difficult request for users, for a multitude of reasons. 
* Be descriptive rather than prescriptive.  The objective here is explicitly _not_ to make every SDK output identical character-level logging.      

## Log levels

This RFC assumes that SDK logging is available at INFO by default, and is designed around that.

## Warning that SDK logging is disabled 

This is unavoidably platform-specific, so this section will detail the user-facing requirement rather than implementation specifics.

The key requirement here is that an SDK should aim to tell the user if they do not have SDK logging going into their application logs.

This is within reasonable bounds: we will not aim to determine if the application has enabled application logging in general.  
We will not aim to determine if the user has explicitly disable SDK logging from appearing in their application logging.

The goal is more to help users know that SDK logging exists, and ideally, guide them towards enabling it.

In many SDKs the logging TODO

## Key events

These are the events that every SDK logs, so that the same situation produces equivalent information regardless of SDK.

Each event is defined by what happened, the level it is logged at, and the facts the log line must contain.
The wording and layout are up to each SDK.  The examples are a suggested style only.

### Topology changes

Configs are logged as early as possible on receipt: as soon as the SDK has parsed a config and established that it is newer than the latest config it has received, and before acting on it.
This is so that the logs reflect what the server sent, even if an SDK bug later causes the config to be mishandled or dropped.

The first config seen for the cluster, and for each bucket, is logged at INFO.

For each subsequent newer config, the SDK determines which of the categories below changed from the latest config received.

| Category | Config | Compares | Meaningful |
|---|---|---|---|
| `NODES` | Both | `nodesExt`: node hostnames, services, ports, alternate addresses and server groups.  Ignores `thisNode`, which differs depending on which node sent the config. | Yes |
| `CLUSTER_CAPABILITIES` | Both | `clusterCapabilities` | Yes |
| `CLUSTER_IDENTITY` | Cluster-level | `clusterUUID` and `clusterName` | Yes |
| `BUCKET_CAPABILITIES` | Bucket | `bucketCapabilities` | Yes |
| `LOCATOR` | Bucket | `nodeLocator` | Yes |
| `BUCKET_TYPE` | Bucket | `bucketType` | Yes |
| `FAST_FORWARD_MAP` | Bucket | Whether `vBucketServerMap.vBucketMapForward` is present | Yes |
| `NUM_REPLICAS` | Bucket | `vBucketServerMap.numReplicas` | Yes |
| `NUM_PARTITIONS` | Bucket | The length of `vBucketServerMap.vBucketMap` | Yes |
| `PARTITION_MAP` | Bucket | The contents of `vBucketServerMap.vBucketMap` | No: very frequent during rebalances |
| `COLLECTIONS_MANIFEST` | Bucket | `collectionsManifestUid` | No: changes on every scope or collection create or drop |

A change is meaningful if any meaningful category changed.
The start and end of a rebalance are still logged at INFO, as the fast-forward map appears and disappears.
A new config with no change in any category is not meaningful either.  This explicitly excludes future unknown config additions from causing log spam.

If the change is meaningful it is logged at INFO.  (Per earlier, this is on the assumption that default SDK logging includes INFO and above, not DEBUG).
Optional: If the change is not meaningful it is logged at DEBUG.  (Left optional as some SDKs do this already, but the logging is heavy and the usefulness of these mid-rebalance updates has not been established).

The log line must contain:

* Which config it is: cluster-level, or the bucket name (subject to the SDK's usual log redaction for user data).
* The previous and new revisions, as `epoch.rev`.
* The changed categories.
* The full config, as raw JSON as received from the server, subject to the SDK's usual log redaction for system-level data.

It may optionally contain where the config came from, where the SDK knows it: which node sent it, and how (for example a server push, a poll, or an HTTP streaming connection).
This helps identify a node that is serving an unexpected config.
The node should be log redacted at system level.

The config is logged in full: even though it can be large for buckets with many partitions, it can be vital diagnostic information, meaningful changes are rare, and the information is considerably harder to extract from the server logs.

Logging a topology change must never fail or affect the handling of the config.

Example:

```
INFO Saw cluster-level config for the first time, at revision 1.4512, from 10.0.0.12:11210 (poll): {"rev":4512,"revEpoch":1,"nodesExt":[...],...}
INFO Saw config for bucket [travel-sample] for the first time, at revision 1.4513, from 10.0.0.12:11210 (poll): {"rev":4513,"revEpoch":1,"name":"travel-sample",...}
INFO Change to config for bucket [travel-sample] (revision 1.4513 -> 1.4520) [NODES, FAST_FORWARD_MAP] from 10.0.0.13:11210 (push): {...}
DEBUG Change to config for bucket [travel-sample] (revision 1.4520 -> 1.4521) [PARTITION_MAP] from 10.0.0.12:11210 (push): {...}
INFO Change to config for bucket [travel-sample] (revision 1.4580 -> 1.4581) [FAST_FORWARD_MAP, PARTITION_MAP] from 10.0.0.14:11210 (push): {...}
INFO Change to config for bucket [old-memcached] (revision 1.4590 -> 1.4591) [NODES] from 10.0.0.12:8091 (HTTP streaming): {...}
INFO Change to cluster-level config (revision 1.4600 -> 1.4601) [CLUSTER_CAPABILITIES] from 10.0.0.13:11210 (poll): {...}
```

#### Ignored configs

Configs the SDK receives that are not newer than the latest config received, or that cannot be parsed, are logged as follows:

* Same revision as the latest config: not logged.  Every node pushes the same config, so this is constant noise.
* Older revision than the latest config: DEBUG, including both revisions and the node it came from.
* Config could not be parsed: WARN, including the node it came from and the received config, truncated to the first 4KB to avoid any issues with extremely malformed inputs, and subject to the SDK's usual log redaction at system level.

Example:

```
DEBUG Ignored config for bucket [travel-sample] from 10.0.0.13:11210: revision 1.4519 is older than current 1.4520
WARN Ignored config for bucket [travel-sample] from 10.0.0.13:11210, as it could not be parsed (Unexpected end of JSON input at offset 18233): {"rev":4521,...
```

## Periodic stats

The SDK collects a compact summary of its operations, connections, internal pressure and process resources, and logs it at INFO once per interval.

We will ultimately aim to output similar stats alongside the typical SDK metrics via OpenTelemetry.  
However, real-world experience has shown that many users are not capturing these metrics, and we cannot mandate it.  
This feature aims to provide the metrics that we need, in the place that more commonly is available: INFO level SDK logs.

Key design concerns:

* It will be on by default, and the user has an opt-out.
* Performance impact must be minimal.  If a particular stat is expensive on a given platform, it is better to drop that stat.
* It provides some flexibility for platform-and-SDK-specific stats, such as GC on JVM. 
* We aim to log at a volume and frequency that will not be regarded as excessive by most, while also providing the granularity required for debugging.  This balance is struck via the 'breakdown triggers', defined below.
* Descriptive rather than prescriptive.  A suggested style is provided, but SDKs should adjust to match their typical output.  Additionally, not every SDK will be able to provide every suggested field, and some SDKs will wish to add additional fields.

### Output

One line per service that had any activity (operations or connection activity) in the interval, followed by `net` and `sys` lines, which are always present.
Each line always has the same fields (except `retry`, which is omitted if there were no retries), so they are easy to grep and compare:

```
kv    n=1.2M err=0 srv/app ms p50=0.1/0.4 p99=0.4/2.1 max=6/31@14:03:12 · conn attempts=0 ok=0 fail=0 dropped=0 closed=0
query n=8.1k err=0 ms p50=12 p99=95 max=410@14:01:40 · conn attempts=12 ok=12 fail=0 dropped=0 closed=12(idle=12)
net   inflight max=1.1k(retry_wait=0 io_queued=2) · out_buf max=48KB
sys   cpu proc avg=22% max=41% host avg=35% max=60% · heap avg=1.1GB max=1.6GB/2GB after_gc=0.9GB · rss max=2.3GB/3GB · gc n=31 total=420ms max=38ms@14:02:55
```

The fields capture stats over the last window (5 minutes by default):

* Service lines are labelled with the service identifiers from [RFC 0067](0067-extended-sdk-observability-rto-v2.md): `kv`, `query`, `search`, `analytics`, `views`, `management`, `eventing`.  While this sounds excessively, in many cases we will only see zero or one HTTP lines.
  Each has: op count; errors, split by error name when non-zero; latency p50/p99/max, with the time the max was first reached.
  KV shows server-reported duration alongside application-observed latency (`srv/app`).
  `conn`: connection attempts, successes, failures (split by category when non-zero), unexpected drops from the server-side, and closes the SDK initiated (with idle closes for HTTP services, whose connections are much more transient than KV's).
* `net`: the most SDK-specific line.  The aim here is to show useful internals.  The sample line here shows retries by retry reason (non-zero only); peak in-flight ops, and how many of those were waiting on a retry backoff or queued for an IO thread; and peak bytes buffered for writing across all connections.
* `sys`: process and host CPU; heap; resident memory (with container limit where available).  And a platform-specific GC.

When non-zero, the categories look like this:

```
kv    n=1.1M err=6(UnambiguousTimeout=3 AmbiguousTimeout=1 RequestCanceled=2) srv/app ms p50=0.1/0.4 p99=0.4/3.1 max=6/2500@14:03:12 · conn attempts=4 ok=1 fail=3(ConnectTimeout=2 ConnectionRefused=1) dropped=1 closed=0
query n=8.0k err=1(InternalServerFailure=1) ms p50=12 p99=96 max=2010@14:03:12 · conn attempts=12 ok=12 fail=0 dropped=0 closed=12(idle=12)
net   retry KV_NOT_MY_VBUCKET=120 SOCKET_CLOSED_WHILE_IN_FLIGHT=35 · inflight max=4.2k(retry_wait=40 io_queued=3.1k) · out_buf max=1.2MB
```

For consistency across SDKs, names come from the existing RFCs wherever possible:

* Operation errors use the [RFC 0058](0058-error-handling.md) error name without any `Exception` suffix (e.g. `UnambiguousTimeout`, `RequestCanceled`).  Where an error has no RFC name, the SDK uses its own error name.
* Retry reasons use the [RFC 0049](0049-sdk3-retry-handling.md) names (e.g. `KV_NOT_MY_VBUCKET`).  Where an SDK's retry reason has no RFC equivalent, it uses its own name.
* Connection failures use these categories:
  * `ConnectTimeout`: the connection attempt timed out.
  * `ConnectionRefused`: the server actively refused the connection.
  * `TlsFailure`: the TLS handshake failed.
  * `AuthenticationFailure`: authentication failed (the RFC 0058 name).
  * `Other`: anything else.

Errors only include real failures.  Particularly useful to capture are: timeouts, cancellations (including the SDK cancelling in-flight ops when a connection drops), service/node/endpoint unavailable, authentication failures, and internal errors.
Rather than listing what to include, we define what to exclude, so that new error types count by default.
Expected KV outcomes that applications commonly use as control flow are excluded entirely: `DocumentNotFound`, `DocumentExists`, `CasMismatch`, `DocumentLocked`, and sub-document path errors.
All errors from HTTP services are included, including those caused by the request itself (e.g. `ParsingFailure`, `IndexNotFound`).
Every included error other than a timeout counts towards `breakdownOnOperationErrors`.  (To be explicit: the excluded errors like `DocumentNotFound` do _not_ trigger breakdowns.)

The separator is `·` (U+00B7), which is in Latin-1 and survives most log pipelines.

### Breakdowns

We do not want to spam the user's INFO logging.  But equally, a compact stats summary every N minutes is not usefully granular enough for some issues.
The solution is breakdowns.
If any breakdown threshold is met, the reasons are appended to the first line, and each line is followed by one line per sub-window, so the interval containing the problem can be seen at finer resolution:

```
kv    n=1.1M err=5(UnambiguousTimeout=3 RequestCanceled=2) srv/app ms p50=0.1/0.4 p99=0.4/3.1 max=6/2500@14:03:12 · conn attempts=1 ok=1 fail=0 dropped=1 closed=0 · issue detected: kv op_errors=2≥1, gc max=1.9s≥500ms
 └ 14:00 kv    n=240k err=0 srv/app ms p50=0.1/0.4 p99=0.4/2.0 max=5/28 · conn attempts=0 ok=0 fail=0 dropped=0 closed=0
 ...
 └ 14:04 kv    n=233k err=0 srv/app ms p50=0.1/0.4 p99=0.4/2.2 max=6/40 · conn attempts=0 ok=0 fail=0 dropped=0 closed=0
query ...
 └ 14:00 query ...
 ...
```

Sub-window lines are shown for each service that has a line in the interval, even if it had no activity in that particular sub-window.

There are specific breakdown triggers, defined in the `Configuration` section, that most SDKs should be able to implement.  
In addition SDKs are free to implement additional ones, following these design aims:

* We do not want to concern users about the kinds of occasional one-off transient issues that are inevitable in large-scale distributed computing.  This is why timeouts get a separate breakdown trigger to other errors.



Sub-window lines omit the `@time` annotations and limits.
Sub-windows are always collected, so the breakdown covers the interval in which the problem occurred, rather than only subsequent ones.



### Configuration

| Setting | Default | Notes |
|---|---|---|
| `mode` | `LOG` | `LOG`: collect and log.  `COLLECT_ONLY`: collect, available on demand only.  `DISABLED`: do not collect. |
| `interval` | 5m | Any value above 0. (<=0 raises an `InvalidArgumentException`) |
| `subWindows` | 5 | Number of sub-windows per interval, for the breakdown.  0 or 1 disables the breakdown. <=0 disables this trigger. |
| `breakdownOnOperationErrors` | 1 | Failed operations, excluding timeouts and expected errors. <=0 disables this trigger. |
| `breakdownOnOperationTimeouts` | 10 | Timed out operations (`UnambiguousTimeout` or `AmbiguousTimeout`).  <=0 disables this trigger. |
| `breakdownOnUnexpectedDisconnects` | 1 | Established connections lost without the SDK initiating it. <=0 disables this trigger. |
| `breakdownOnAvgProcessCpuPercent` | 90 | Mean process CPU over the interval, as a percentage of all available cores.  The mean rather than the peak, so brief spikes do not trigger it. <=0 disables this trigger. |

A value of < 0 for any numerical value raises an `InvalidArgumentException`.

Additionally, SDKs are free to expose platform-specific breakdown triggers, such as `breakdownOnGcPause` and `breakdownOnHeapAfterGcPercent` (heap in use after the most recent GC, as a percentage of max heap) in JVM.  
Triggering on excess internal network queues, or particular errors from network libraries, are also sensible to consider.

couchbase2:// is out of scope of this initial RFC, but for each trigger, do consider if the SDK will be able to support it on that protocol in future.  
If not, if the user tries to set it along with couchbase2:// then throw a `FeatureNotAvailableException`.

### On-demand access

SDKs provide an API returning the stats for the last completed interval, available in `LOG` and `COLLECT_ONLY` modes.
It returns an object exposing only the human-readable text (as logged) and a JSON export.
Both formats are explicitly undefined and may change in any release: the intent is that users can store them as an opaque blob for debugging, not parse them.


# Changelog

* December 1, 2026 - Revision #1 (by Graham Pople)
    * Initial draft
