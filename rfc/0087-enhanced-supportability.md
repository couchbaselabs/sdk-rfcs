# Meta

* RFC Name: Enhanced Supportability
* RFC ID: 87
* Start-Date: 2026-12-01
* Owners: Graham Pople
* Current Status: DRAFT

# Summary and Motivation

When a user raises an SDK issue, the first request is usually for logs.  The second is often to reproduce it with more logging enabled, which is slow and frequently impossible: the issue was intermittent, it happened in production, or the user simply cannot.

This RFC aims to make the first set of logs sufficient for debugging the majority of typical issues.  
It defines the key events every SDK logs at INFO and above, plus a periodic stats summary, so that common issues can be triaged from default logs alone, and the same situation produces equivalent information consistently across SDKs.

It draws on specific requests from the support team, and on lessons learnt across the SDKs over the years, so that every SDK benefits from them.

# General Design

Core design aims:

* A user's logs always contain enough context to triage common issues, without needing to reproduce them with extra logging enabled, and without third-party dependencies such as an OpenTelemetry/Prometheus/APM setup being available.
  * A particular note here is that reproducing an issue with fuller logging is often a difficult request for users, for a multitude of reasons. 
* Be descriptive rather than prescriptive.  The objective here is explicitly _not_ to make every SDK output identical character-level logging.      

Out-of-scope:

* This RFC applies to the operational SDKs only.
* couchbase2:// is not covered here.

Related:

* The threshold logging and orphan reporting in [RFC 0067](0067-extended-sdk-observability-rto-v2.md) complement this RFC, for slow and timed out requests, and should stay enabled by default.

## Log levels

This RFC assumes that the default configuration for users is to have SDK logging available at INFO and above, and is designed around that.
DEBUG-level logging and below should be reserved for more niche or heavier diagnostics that we do not expect to be generally useful in support tickets.
This RFC focuses on INFO and above.  What to include in additional DEBUG logging remains at the SDK's discretion.

## Warning that SDK logging is disabled 

This is unavoidably platform-specific, so this section will detail the user-facing requirement rather than implementation specifics.

The key requirement here is that an SDK should aim to tell the user if they do not have SDK logging going into their application logs.

This is within reasonable bounds: we will not aim to determine if the application has enabled application logging in general.  
We will not aim to determine if the user has explicitly disabled SDK logging from appearing in their application logging.

The goal is more to help users know that SDK logging exists, and ideally, guide them towards enabling it.

As SDK logging is not available, the warning is written once per process to stderr (or the platform's equivalent).

Sample log (from Go):
```
gocb: SDK logging is not enabled. Couchbase Support can diagnose issues more easily with SDK logs. Enable logging by calling gocb.SetLogger before gocb.Connect, e.g. gocb.SetLogger(gocb.DefaultStdioLogger()). See https://docs.couchbase.com/go-sdk/current/howtos/collecting-information-and-logging.html
```

## Key events

These are the events that every SDK logs, so that the same situation produces equivalent information regardless of SDK.

Each event is defined by what happened, the level it is logged at, and the facts the log line must contain.
The wording and layout are up to each SDK.  The examples are a suggested style only.

### SDK startup

Each time the application creates a cluster object, the SDK logs a line at INFO describing itself and its configuration.
This is often the first thing needed when triaging, and saves asking the user for it.

The log line should contain (with leeway based on what is readily obtainable on the platform):

* The SDK name and version, and the build or git hash where the SDK knows it.
* The platform: the OS, the language runtime and its version, and the number of CPUs.
* An identifier for this SDK instance, matching the one in the periodic stats header and, where the SDK includes one, in the HELLO connection ID.
  Where it is in the HELLO connection ID, it is formatted exactly as it is there (e.g. `00000F0C1A2B3C4D`), wherever it is logged.  The server logs the connection ID verbatim, in its `HELO` log line and connection stats, so a single search then finds the instance in both the SDK and server logs.
* The connection string, subject to the SDK's usual log redaction for system-level data.
* Every setting, with the value in effect, including defaults.  For example timeouts, security and certificate configuration, network, compression, app telemetry and periodic stats settings.
* The number of cluster objects currently open in the process, where the SDK can count them.
* Optionally, anything else about the runtime that helps triage, where it is easy to get: for example memory limits, or the garbage collector in use.

Gathering any of this must never stop the line from being logged.

Credentials are never included, per [Credentials never logged](#credentials-never-logged).

The format is up to the SDK: for example a JSON object, or `key=value` pairs.

Example:

```
INFO SDK started: couchbase-java-client 3.9.2 (git 1a2b3c4), Linux 6.8 amd64, OpenJDK 21.0.5, 8 CPUs, instance 00000F0C1A2B3C4D, couchbases://cb.example.com, config {"timeoutConfig":{"kvMs":2500,...},"securityConfig":{"tlsEnabled":true,"trustSource":"platform",...},"ioConfig":{"networkResolution":"auto",...},...}
```

It has been raised that this useful info can age out of logs and not be included, so optionally, SDKs can choose to periodically relog at INFO (though without the "started" part, of course).

### Multiple Cluster objects

Applications are expected to create one Cluster object and reuse it.
Creating many, especially without closing them, can be a common cause of resource leaks and poor performance, and is hard to spot from the outside.

Where the SDK can count the cluster objects open at once in the process, it logs a WARN each time creating one takes the count over a limit.
The default limit is 1, so a second open cluster object logs a WARN.
SDKs may offer a setting to raise the limit, suggested name `maxAllowedInstances` (as in Java).
SDKs may optionally count per connection string instead of per process, so that an application legitimately connecting to several different clusters does not trigger the WARN.
Two connection strings pointing at the same cluster would then be counted separately; this is accepted.

The log line must contain:

* The number of cluster objects currently open, and the limit.
* Advice: reuse a single cluster object, and close each one when it is no longer needed.
* How to raise the limit, if the SDK offers a setting.

Example:

```
WARN 2 SDK Cluster objects are now open at once, above the warning limit of 1.  This may be a resource leak: reuse a single Cluster object, and close each one when it is no longer needed.  If this many is intended, raise the limit with maxAllowedInstances.
```

### Risky security config

When the application creates a cluster object, the SDK logs a WARN for each of these in its configuration:

* Server certificate verification is disabled, where the SDK can tell.
* Hostname verification is disabled, where the SDK has a separate setting for it.
* The connection string uses a Capella hostname (ending `.cloud.couchbase.com`), but TLS is not enabled.  Capella requires TLS, so connecting will fail.

The log line must contain what was detected, and the setting that causes it.

Examples:

```
WARN Server certificate verification is disabled (security.trustManagerFactory=InsecureTrustManagerFactory), so the SDK cannot detect a man-in-the-middle.  Use this for testing only.
WARN The connection string uses a Capella hostname, but TLS is not enabled.  Capella requires TLS, so connecting will fail.  Use couchbases:// to enable TLS.
```

### Topology changes

Configs are logged as early as possible on receipt: as soon as the SDK has parsed a config and established that it is newer than the latest config it has received, and before acting on it.
This is so that the logs reflect what the server sent, even if an SDK bug later causes the config to be mishandled or dropped.

The first config seen for the cluster, and for each bucket, is logged at INFO.

For each subsequent newer config, the SDK determines which of the categories below changed from the latest config received.

| Category | Config | Compares | Meaningful |
|---|---|---|---|
| `NODES` | Both | `nodesExt`: node hostnames, services, ports, alternate addresses and server groups.  Ignores `thisNode`, which differs depending on which node sent the config. | Yes |
| `CLUSTER_CAPABILITIES` | Both | `clusterCapabilities` | Yes |
| `CLUSTER_IDENTITY` | Both | `clusterUUID` and `clusterName` | Yes |
| `BUCKET_CAPABILITIES` | Bucket | `bucketCapabilities` | Yes |
| `LOCATOR` | Bucket | `nodeLocator` | Yes |
| `BUCKET_TYPE` | Bucket | `bucketType` | Yes |
| `BUCKET_UUID` | Bucket | `uuid`.  A change means the bucket was deleted and recreated with the same name. | Yes |
| `FAST_FORWARD_MAP` | Bucket | Whether `vBucketServerMap.vBucketMapForward` is present | Yes |
| `NUM_REPLICAS` | Bucket | `vBucketServerMap.numReplicas` | Yes |
| `NUM_PARTITIONS` | Bucket | The length of `vBucketServerMap.vBucketMap` | Yes |
| `PARTITION_MAP` | Bucket | The contents of `vBucketServerMap.vBucketMap` | No: very frequent during rebalances |
| `COLLECTIONS_MANIFEST` | Bucket | `collectionsManifestUid` | No: changes on every scope or collection create or drop |

`FAST_FORWARD_MAP` only checks whether the field is present, for logging.  This RFC does not specify whether the SDKs should use the fast-forward map for routing.

A change is meaningful if any meaningful category changed.
The start and end of a rebalance are still logged at INFO, as the fast-forward map appears and disappears.
A new config with no change in any category is not meaningful either.  This explicitly excludes future unknown config additions from causing log spam.

If the change is meaningful it is logged at INFO.  (Per earlier, this is on the assumption that default SDK logging includes INFO and above, not DEBUG).
Optional: If the change is not meaningful it is logged at DEBUG.  (Left optional as some SDKs do this already, but the logging is heavy and the usefulness of these mid-rebalance updates has not been established).

The log line must contain:

* Which config it is: cluster-level, or the bucket name (subject to the SDK's usual log redaction for metadata).
* The previous and new revisions, as `epoch.rev`.
* The changed categories.
* The full config, as raw JSON as received from the server, subject to the SDK's usual log redaction for system-level data.

It may optionally contain where the config came from, where the SDK knows it: which node sent it, and how (for example a server push, a poll, or an HTTP streaming connection).
This helps identify a node that is serving an unexpected config.
The node should be log redacted at system level.

The config is logged in full: even though it can be large for buckets with many partitions, it can be vital diagnostic information, meaningful changes are rare, and the information is considerably harder to extract from the server logs.

Some SDKs update their cluster-level config from bucket configs as well, since they are close to a superset.
If in that case one received config produces both a cluster-level and a bucket log line, the SDK may omit the JSON from the cluster-level line, and optionally refer to the bucket line instead, to avoid logging the same large config twice.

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

### KV connections

Key design considerations:

* KV connections are expected to stay up for the lifetime of the application, barring rebalances, so any change to one is rare and significant.
* They are also a key source of information when triaging, and we want the lifecycle to be clear.
* We try to heuristically separate connection problems by looking at whether the node is still in the topology, to reduce times we see warnings during rebalances, though this cannot be done perfectly.
* Failing to connect to, or losing a connection to, a node in the cluster is a real problem, so is a warning.

Each connection attempt ends in one of these outcomes:

| Attempt outcome | Level | Periodic stats counter |
|---|---|---|
| Connected: ready for operations | INFO | `connect ok` |
| Connect failed: at any stage before ready for operations | WARN, or INFO if the node is no longer in the current topology | `connect fail`, by category |

Throughout, connected means ready for operations, not TCP connected.
A failure at any stage before that, including authentication, is a connect failure.
An attempt the SDK abandons because it has decided to close the connection (e.g. at shutdown) is neither, and is not counted.
(This also spares the SDKs tracking connection attempts: they only need to track connection success or failure.)

A connected connection later ends in one of these ways:

| Ending | Level | Periodic stats counter |
|---|---|---|
| Unexpected disconnect | WARN, or INFO if the node is no longer in the current topology | `disconnect unexpected` |
| Closed | INFO | `disconnect closed` |

The periodic stats `disconnect unexpected` counter, and the `breakdownOnUnexpectedDisconnects` trigger, count unexpected disconnects as defined here.

Once the node has left the topology the SDK expects to stop reaching it, so this is useful context rather than a warning.
SDKs use the topology as they currently know it, and use WARN where they cannot easily tell.  It is accepted that this will be best-effort.

Logging the start of each attempt is optional, at INFO, as the connected and connect failed lines carry the attempt number and duration.
The attempt number counts consecutive attempts since the connection was last established (or first requested), starting at 1.  SDKs that open connections in parallel rounds may count rounds instead.

Local and remote addresses are subject to the SDK's usual log redaction for system-level data.

Logging a connection event must never fail or affect the handling of the connection.

#### Connected

There is a difference between a TCP connection having completed the initial TCP connection, and being fully ready for operational traffic.
The latter is the one that is much more meaningful for users, so we will define a connection as connected once it is ready for operations: TCP connected, and TLS, HELLO, authentication and select bucket all completed, as applicable.  (GCCCP connections will skip the select bucket, in particular).
Fetching the cluster config is not part of this, even if an SDK does it on every new connection: a failure to fetch it is not a connect failure.

The log line must contain:

* The remote address, and whether TLS is used.
* The local address.
* The bucket, if any (subject to the SDK's usual log redaction for metadata).  Skipped for GCCCP.
* The connection ID the SDK sent to the server in HELLO, so the connection can be matched with the server's logs.
* The attempt number, and how long the attempt took.
* If TLS is used: the TLS protocol version and cipher suite, where the SDK can get them from its TLS library.

It may contain why the connection was made, where the SDK knows it: for example initial bootstrap, a node added in a given config revision, or reconnecting after an unexpected disconnect.
This shows how the SDK reacted to a new config.
This may not always be easily determined and is best-effort.

It may optionally contain how long each stage of the attempt took, kept compact, e.g. `(hello 0.4ms, auth 1.6ms, select_bucket 0.3ms)`.

The line is logged at INFO.
The SDK should aim for a single INFO line per successful connection, to avoid spam.  It can log more (e.g. for successful stages before that), but ideally these will be at DEBUG.

#### Connect failed

The log line must contain:

* The remote address, and whether TLS is used.
* If the failure came after TCP connected: the local address, and the connection ID, so the failure can be matched with the server's logs.
* The bucket, if any (subject to the SDK's usual log redaction for metadata).
* The attempt number, and how long the attempt took.
* The stage the attempt reached: `tcp`, `tls`, `hello`, `auth` or `select_bucket` (fetching the error map counts as `hello`).  For SDKs that pipeline these, it would be appropriate to show the set that was successfully achieved vs the one(s) that failed.
* The category, using the connection failure categories from the periodic stats: `ConnectTimeout` et al., defined later.
* The underlying error.

It may contain why the connection was being made, as for connected.
It may optionally contain when the next attempt will be made, and whether the node is in the current topology.

The line is logged at WARN, or INFO if the node is no longer in the current topology.
The one exception is select bucket failing with KV status `NOT_FOUND` (0x01), which may be logged at DEBUG, with category `BucketNotOnNode`.
The node does not have the bucket.
This is expected at bootstrap, when a seed node does not run the KV service (such as in a cluster using multi-dimensional scaling) or does not yet host the bucket.
It is not expected once the SDK has a bucket config, as SDKs must not connect to nodes not hosting the bucket (see [Non-hosting nodes](#non-hosting-nodes)), so a steadily rising count indicates an SDK bug.
A bucket that genuinely does not exist, or that the user has no access to, returns `NO_ACCESS` (0x24) instead, and is logged at WARN as normal, with category `BucketNotAccessible`.
Every other connect failure follows the levels above.

#### Unexpected disconnects and closes

A connected connection can end in two ways:

| Connection ended because | Ending |
|---|---|
| The application shut down the SDK or closed the bucket | Closed |
| The node, or its KV service, was removed from the config (e.g. after a rebalance-out or failover) | Closed |
| The SDK chose to reconnect (e.g. after the application changed security settings) | Closed |
| The SDK is reducing the number of connections it keeps to a node | Closed |
| The server closed it (e.g. a node restart or crash, the bucket being deleted, or the user's credentials being changed or removed) | Unexpected disconnect |
| The network closed it (e.g. a connection reset, a keepalive timeout, or a firewall or load balancer ending an idle connection) | Unexpected disconnect |
| The SDK closed it in response to an error (e.g. a protocol error, a failed write, or reauthentication failing) | Unexpected disconnect |

In short, an unexpected disconnect is any end that the SDK did not plan, whoever initiated it.
If the server closes the connection before the SDK has a config without the node, as can happen in a rebalance-out or failover, it is an unexpected disconnect.
It is logged at WARN, as the node is still in the SDK's topology.  This is intended: at that point the SDK cannot tell it apart from a crash.
Once the SDK has decided to close a connection, however it then ends counts as closed.  For example, during shutdown the server may close the connection before the SDK's own close completes.

A failed reauthentication (e.g. on a JWT refresh) is treated as an authentication failure, and the resulting disconnect gives that as its reason.

The log line must contain:

* The remote address.
* The local address.
* The bucket, if any.
* The connection ID sent in HELLO.
* How long the connection was up.
* The reason: for an unexpected disconnect, the underlying error, or that the server closed it.  For a close, why the SDK closed it, including the config revision if the node was removed from the config.

It may optionally contain how many operations were in flight on the connection, and whether the node is in the current topology.
It may say what the SDK does next, e.g. reconnecting, where it knows.

#### HTTP service connections

Connections to the HTTP services (query, search and so on) use the same outcomes, definitions and facts as KV, but are far more numerous and transient, so are logged differently:

* Attempts, connected and closed, including idle closes: DEBUG.
* Connect failed: as for KV.
* Unexpected disconnect while a request was in flight: as for KV.
* Unexpected disconnect while idle: DEBUG, and counted as `disconnect closed(idle)` in the periodic stats rather than `disconnect unexpected`.  This is routine (e.g. the server or a load balancer closing an idle keep-alive connection), so the line should not describe it as unexpected.

The connection ID only applies where the service has one.

An HTTP connection is ready for operations once TCP handshake and TLS (if used) complete.  
(With one noted exception for mTLS on TLS 1.3, below).

Some SDKs use a platform HTTP client that opens, pools and closes connections internally, so the SDK only sees each request's outcome.
Such an SDK may report connect failures from request errors it can identify as connect or TLS failures, and omit the attempt, connected and closed lines and their periodic stats counters, rather than requiring hooking into the HTTP client to observe connections.

#### mTLS on TLS 1.3
We need to take into account a tricky exception case when mTLS is being used with TLS 1.3.   
Here the server checks the client certificate after the client considers the handshake complete, so a rejection arrives as a TLS alert after the handshake appears to be successful, and reaches the SDK only when the client next reads.  
To make the SDK implementation simpler, this case is regarded as an unexpected disconnect on a successfully readied connection, giving the TLS alert as the reason where the SDK has it.  
While not truly in the spirit of a ready connection, it is a practical compromise that is expected to be rare, as the cause is a persistent misconfiguration.

This only applies to HTTP.  For KV, the SDK reads the HELLO response before the connection is ready, so this surfaces as a connect failure at stage `hello`.

#### Examples

```
INFO Connected to KV 10.0.0.12:11207 (TLSv1.3, TLS_AES_256_GCM_SHA384) for bucket [travel-sample], local 10.0.1.5:53122, id 00000F0C1A2B3C4D/000000000000A4F2, attempt 1 in 38ms (tcp 12ms, tls 21ms, hello 1.1ms, auth 3.1ms, select_bucket 0.6ms); node added in revision 1.4520
WARN Failed to connect to KV 10.0.0.14:11207 (TLS) for bucket [travel-sample], attempt 3 after 2500ms, at stage tcp: ConnectionRefused (Connection refused); retrying in 500ms
INFO Failed to connect to KV 10.0.0.15:11207 (TLS) for bucket [travel-sample], attempt 2 after 10000ms, at stage tcp: ConnectTimeout (connect timed out); node is no longer in the topology
WARN Failed to connect to KV 10.0.0.12:11207 (TLS) for bucket [travel-sample], local 10.0.1.5:53170, id 00000F0C1A2B3C4D/000000000000A4FD, attempt 1 after 45ms, at stage auth: AuthenticationFailure (user [app-user] using PLAIN: AUTH_ERROR (0x20), server ref 3b1f8e2a-6c4d-4b7e-9a51-2f0c7d8e6a14)
WARN KV connection to 10.0.0.14:11207 for bucket [travel-sample], local 10.0.1.5:53140, id 00000F0C1A2B3C4D/000000000000A4F7, disconnected unexpectedly after 54m18s: Connection reset by peer; reconnecting
INFO KV connection to 10.0.0.16:11207 for bucket [travel-sample], local 10.0.1.5:53151, id 00000F0C1A2B3C4D/000000000000A4F9, disconnected unexpectedly after 3h02m: closed by server; node is no longer in the topology
INFO Closed KV connection to 10.0.0.17:11207 for bucket [travel-sample], local 10.0.1.5:53160, id 00000F0C1A2B3C4D/000000000000A4FB, after 3h02m: node removed in revision 1.4581
WARN Query connection to 10.0.0.12:18093, local 10.0.1.5:53300, disconnected unexpectedly after 2.1s with a request in flight: Connection reset by peer
DEBUG Idle query connection to 10.0.0.12:18093, local 10.0.1.5:53301, closed after 45s: closed by server
```

### DNS SRV

Key design considerations:

* Most connection strings that qualify for a DNS SRV lookup are not intended to use one, so a lookup that finds no record is normal, and must not look like a problem.
* The SDKs fall back on a failed DNS SRV lookup, and having the failure be at WARNING has been a source of confusion.
* Where the seed nodes came from is key context for triaging a later bootstrap failure.

The lookup is logged each time the SDK performs one: when bootstrapping, and whenever re-resolving later.
When the SDK performs a lookup is defined by the connection string rules (broadly a single hostname with no port), and is not changed by this RFC.
Optional: if the connection string does not qualify, or DNS SRV is disabled, this could be usefully logged at INFO.

It is useful to know whether DNS SRV resolution was expected to take place.
These are the only things that count as evidence:

* The hostname ends with `.cloud.couchbase.com`, a Capella hostname, which always uses DNS SRV.
* The hostname starts with `_couchbase._tcp.` or `_couchbases._tcp.`: the user has given the record name itself.
* It is a re-resolution, and an earlier lookup for this cluster returned `FOUND`.

A `couchbases://` scheme is not evidence.

This evidence is then used to decide what level to log at.   
Each lookup has one of these outcomes:

| Outcome | Meaning | Level | Level with evidence that DNS SRV was intended |
|---|---|---|---|
| `FOUND` | One or more records returned | INFO | INFO |
| `NO_RECORD` | The name does not exist (NXDOMAIN), or exists with no SRV records | INFO | WARN |
| `TIMEOUT` | The lookup timed out | INFO | WARN |
| `ERROR` | Any other failure (e.g. SERVFAIL, the query being refused, or no usable nameserver) | INFO | WARN |

The log line must contain:

* The hostname from the connection string.
* The record name queried (e.g. `_couchbases._tcp.cb.example.com`).
* Whether this is the initial lookup or a re-resolution.
* The outcome.
* How long the lookup took.
* For `FOUND`: the targets and ports returned.  For a re-resolution, also whether they differ from the current seed nodes.
* Otherwise: the underlying error, and what the SDK does next (e.g. treating the hostname as a regular seed node).
* If logged at WARN: the evidence that DNS SRV was intended.

It may optionally contain the nameserver used, and the timeout applied, where the SDK knows them.

The hostname, record name, targets and nameserver are subject to the SDK's usual log redaction for system-level data.

At INFO, the line should read as normal operation, as falling back to the hostname is the usual outcome when there is no DNS SRV record.
It should lead with what the SDK is doing, be a single short sentence, and avoid wording that suggests an error, such as "failed", "error" or a stack trace.
For example, "No DNS SRV record for db.example.com, so treating it as a regular hostname", rather than "DNS SRV lookup failed (name not found). This is expected if there is no DNS SRV record…".
Explanation and advice are kept for the WARN line, where there is evidence that DNS SRV was intended.

Examples:

```
INFO DNS SRV lookup for cb.example.com (_couchbases._tcp.cb.example.com) found 3 records in 12ms: node1.example.com:11207, node2.example.com:11207, node3.example.com:11207
INFO No DNS SRV record for db.example.com (_couchbase._tcp.db.example.com, NO_RECORD: NXDOMAIN, 4ms), so treating it as a regular hostname
INFO Treating db.example.com as a regular hostname, as its DNS SRV lookup did not complete in time (_couchbases._tcp.db.example.com, TIMEOUT, 500ms)
WARN DNS SRV lookup for cb.abc123.cloud.couchbase.com (_couchbases._tcp.cb.abc123.cloud.couchbase.com): TIMEOUT after 500ms, so treating it as a regular hostname.  This is a Capella hostname, which requires DNS SRV, so bootstrap will likely fail.  Check DNS resolution from this machine.
WARN DNS SRV re-resolution for cb.example.com (_couchbases._tcp.cb.example.com): ERROR (SERVFAIL) after 31ms, keeping the current seed nodes.  An earlier lookup found records, so DNS SRV is in use.
INFO DNS SRV re-resolution for cb.example.com (_couchbases._tcp.cb.example.com) found 3 records in 9ms, which differ from the current seed nodes: node4.example.com:11207, node5.example.com:11207, node6.example.com:11207
```

### Authentication failures

Key design considerations:

* Failing to authenticate is always a real problem, so it is a warning.
* It is not an error, as it can be transient: for example during a password rotation, an outage of an external authentication service such as LDAP, or a new user not yet being known to every node.
* The server is deliberately vague about some failures, so that clients cannot probe for users or buckets.  The logs must not claim more than the server said.
* Credentials must not be leaked into logs.  Log redaction is not enough.

An authentication failure is the server rejecting the credentials the SDK presented:

| Case | Server response |
|---|---|
| KV authentication | SASL `AUTH_ERROR` (0x20) |
| KV reauthentication (e.g. a JWT refresh on a connected connection) | As for KV authentication |

The following are not authentication failures, and are not logged by this event:

* Select bucket failing with `NO_ACCESS` (0x24).  The credentials were accepted, and the bucket either does not exist or the user has no access to it (the server intentionally doesn't separate).  This is a [KV connections](#kv-connections) connect failure with category `BucketNotAccessible`.
* An authenticated user lacking a permission for a particular request (e.g. HTTP 403, or a query error for insufficient privileges).  These are per-request and caused by the application, so they are reported through the operation's error.

There are several causes of certificate failures:

* The SDK does not trust the server's certificate (the most typical case): an incorrect CA, a self-signed or expired certificate, a mismatched hostname, etc.
  * This is performed SDK side, though often by a network library or the platform, so the SDK does not always have detailed information on the failure.
* The server rejects the SDK's client certificate (mTLS).
  * The server returns a TLS alert with a reason code such as `bad_certificate`, `unknown_ca`, or `certificate_expired`.  In TLS 1.3 the alert arrives later, at HELLO stage.
  * Again the network library may or may not surface this in a way that's programmatically accessible.
* Pre-connection problems: an incorrect passphrase, a missing key, a key that doesn't match the certificate, etc.
  * All on the SDK or application side, found when the SDK loads the certificate, before any connection is made.

It is very important this information be available to the user, as certificate problems are a very common failure cause, but this RFC cannot be overly prescriptive on it.
The SDK needs to WARN about the certificate problem, as best as it can, using the information that is surfaced to it by the library/platform.
The first two are logged on the [KV connections](#kv-connections) connect failed line (stage `tls`, or `hello` for a late TLS 1.3 alert), with category `TlsFailure`, and should include the reason.  This includes the server rejecting a client certificate: although it is an authentication failure in principle, the SDK often cannot tell why a TLS handshake failed.  
The third is logged when the SDK loads the certificate.

#### Relation to KV connections

Ideally each authentication failure is logged as a single line, to avoid repeating the same detail:

* KV authentication: the [KV connections](#kv-connections) connect failed line, at stage `auth` with category `AuthenticationFailure`.
* KV reauthentication: the [KV connections](#kv-connections) unexpected disconnect line for the connection it closes, which gives the authentication failure as its reason.
* HTTP services: not logged.  Each failed request would log a line, which could be very frequent, and the failure already reaches the application through the operation's error, and is counted in the periodic stats.

Whichever line it is must also contain the facts below.

#### Log line

The line must contain:

* The node, and the service.
* The identity: the username, subject to the SDK's usual log redaction for user data.  Where there is no username, the kind of credential instead, e.g. `JWT` or `client certificate`.
* The authentication mechanism, e.g. `PLAIN`, `SCRAM-SHA512` or `OAUTHBEARER`.
* Whether TLS is used.
* For KV: the connection ID sent in HELLO, and whether this was the initial authentication or a reauthentication.
* The server's response: the status name and code.
* The server's error context, where it sent one: for KV, the `ref` and `context` from the error JSON, as the `ref` matches the server's logs.

It may optionally contain:

* The mechanisms the server offered.
* The bucket, if any.
* For a JWT, its expiry time.  Other claims may identify a person, so they are subject to the SDK's usual log redaction for user data.

The node is subject to the SDK's usual log redaction for system-level data.

Logging an authentication failure must never fail or affect the handling of the failure.

Examples:
```
WARN Failed to connect to KV 10.0.0.12:11207 (TLS) for bucket [travel-sample], local 10.0.1.5:53170, id 00000F0C1A2B3C4D/000000000000A4FD, attempt 1 after 45ms, at stage auth: AuthenticationFailure (user [app-user] using PLAIN: AUTH_ERROR (0x20), server ref 3b1f8e2a-6c4d-4b7e-9a51-2f0c7d8e6a14)
WARN KV connection to 10.0.0.12:11207 (TLS) for bucket [travel-sample], local 10.0.1.5:53122, id 00000F0C1A2B3C4D/000000000000A4F2, disconnected unexpectedly after 59m02s: reauthentication failed for JWT (expires 2026-12-03T10:00:00Z) using OAUTHBEARER: AUTH_ERROR (0x20), server ref 51c2d3e4-7f8a-4b9c-8d0e-1a2b3c4d5e6f
```

#### Credentials never logged

At any log level, including TRACE and any protocol-level logging, the SDK must never log:

* Passwords.
* Tokens, including encoded JWTs, whole or in part.  A JWT's decoded header and claims are not secret, and may be logged as user data (subject to the SDK's usual log redaction for user data); its signature must never be.
* SASL payloads, in either direction.
* HTTP `Authorization` headers.
* Raw packets or buffers from the authentication exchange.
* Private keys, or their passphrases.

This is an exception to this RFC's focus on INFO and above, as logs at any level may end up in a support ticket.

#### Credential updates

When the application updates the credentials of a running SDK (e.g. a new password, or a refreshed JWT), the SDK logs a single INFO line for the update, rather than one per connection.
This can happen frequently with short-lived JWTs, but at most once per update, so it is not spam.

The line must contain:

* The identity, as in the [log line](#log-line) above.
* For a JWT, its expiry time.

The credential itself is, of course, not logged.
Each connection's reauthentication is not logged above DEBUG if it succeeds.
A failure is logged as described above.

Example:
```
INFO Credentials updated: JWT (expires 2026-12-03T11:00:00Z)
```

### Network type selection

The SDK selects which network to use, either the default addresses or one of the alternate addresses in the config, based on the user's `network` setting.

The selection is logged at INFO each time the SDK makes it: once for the cluster, or once per bucket for SDKs that select per bucket.
It is logged whatever network is selected, including the default network.
It is not logged again for later configs, unless the SDK makes the selection again.

The log line must contain:

* Which addresses the SDK uses to connect: the name of the network selected.
* The user's `network` setting: `auto`, or the network name given.
* The reason:
  * Matched: a seed node matched an address in the selected network.
  * Fallback: `auto` was set and no seed node matched, so the SDK selected a network by its fallback rule.
  * Explicit: the user gave the network name.
* The networks available in the config (e.g. `default` and `external`).

If the user gave a network name that is not in the config, the line is logged at WARN instead and includes a mention of this.

Examples:

```
INFO Using the cluster's "external" addresses to connect (network=auto): a seed node matched one of them.  Available: "default", "external"
INFO Using the cluster's "default" addresses to connect (network=auto): no seed node matched any address, so using the default.  Available: "default", "external"
WARN Using the cluster's "custom1" addresses to connect (network=custom1): no addresses named "custom1" are in the config.  Available: "default", "external"
```

### App telemetry

This applies to SDKs that implement [RFC 0084](0084-app-service-level-telemetry.md) app telemetry.
The SDK keeps a WebSocket connection to a telemetry endpoint, and the server requests reports over it.
Whether that connection is up shows whether app telemetry is active.

| Event | Level | Line must contain |
|---|---|---|
| App telemetry is off | INFO | Why: disabled by the user, or no endpoint advertised by the cluster.  Logged once, when the SDK first knows (e.g. at startup if disabled by user, or on the first config). |
| Connected | INFO | The endpoint, and whether it came from the cluster config or the user's `app_telemetry_endpoint` setting. |
| Connect failed | WARN | The endpoint, the underlying error, and when the next attempt will be made. |
| Disconnected | INFO | The endpoint, how long the connection was up, and the reason. |

The endpoint is subject to the SDK's usual log redaction for system-level data.

Examples:

```
INFO App telemetry is off: the cluster does not advertise a telemetry endpoint
INFO Connected to app telemetry endpoint ws://10.0.0.12:8091/_appTelemetry (from cluster config)
INFO Disconnected from app telemetry endpoint ws://10.0.0.12:8091/_appTelemetry after 3h02m: closed by server; reconnecting in 100ms
WARN Failed to connect to app telemetry endpoint ws://10.0.0.13:8091/_appTelemetry: Connection refused; retrying in 200ms
```

## Periodic stats

The SDK collects a compact summary of its requests, connections, internal pressure and process resources, and logs it at INFO once per interval.

We will ultimately aim to output similar stats alongside the typical SDK metrics via OpenTelemetry.  
However, real-world experience has shown that many users are not capturing these metrics, and we cannot mandate it.  
This feature aims to provide the metrics that we need, in the place that more commonly is available: INFO level SDK logs.

Key design concerns:

* It will be on by default, and the user has an opt-out.
* Performance impact must be minimal.  If a particular stat is expensive on a given platform, it is better to drop that stat.
* It provides some flexibility for platform-and-SDK-specific stats, such as GC on JVM. 
* We aim to log at a volume and frequency that will not be regarded as excessive by most, while also providing the granularity required for debugging.  This balance is struck via the 'breakdown triggers', defined below.
* Descriptive rather than prescriptive.  A suggested style is provided, but SDKs should adjust to match their typical output.  Additionally, not every SDK will be able to provide every suggested field, and some SDKs will wish to add additional fields.

Terms used in this section:

* Operation: one call to a user-facing SDK API, e.g. `get` or `getAllReplicas`.
* Request: one request the SDK makes for an operation, kept across retries.  Breakdown `req` lines follow requests.  Encoding, retry waits and other SDK work belong to the request.  (The network component is comprised of one or more "attempts", defined next.)
  * The majority of operations only have one request, so it is easy to accidentally treat them as interchangeable terms, but the distinction is useful for more complex operations like getAnyReplica and range scan.
* Attempt: one network round trip within a request, from writing it to the connection to its response (for streaming services, the end of the stream).  A request retried twice is three attempts.  Service lines count attempts, and their latency is per attempt.

Example:
The operation collection.get() will always comprise a single request, which will usually consist of one attempt (network call), unless there are retries.
The operation collection.getAllReplicas() will generally involve multiple requests (one per replica+active), which in turn will have one or more attempts (depending on retries).

Different parts of the output will refer to requests or attempts (network calls), sometimes on the same line.
The output does not use operations, the most user-facing concept.  
Output space is limited and it is more useful to look at the layers below this; however, it may cause some confusion.  
This is accepted: the logging is more for us and support than for users, and we need to track the different views (requests vs attempts).

To call out some particular oddities that are likely to come up:
* A window consisting of a single KV operation that timed out after 10 attempts could appear as `kv   n=10 err=1 ... p50=0.1/0.4` rather than `kv   n=1 err=1 ... p50=0.1/2500`.
* And note in that snippet that n=10 refers to attempts, but err=1 refers to requests.

### Output

One line per service that had any activity (attempts or connection activity) in the interval, followed by `net` and `sys` lines, which are always present.
Each line always has the same fields (except `retry`, which is omitted if there were no retries), so they are easy to grep and compare:

```
kv    n=1.2M err=0 srv/app ms p50=0.1/0.4 p99=0.4/2.1 max=6/31@14:03:12 · connect ok=0 fail=0 · disconnect unexpected=0 closed=0
query n=8.1k err=0 ms p50=12 p99=95 max=410@14:01:40 · connect ok=12 fail=0 · disconnect unexpected=0 closed=12(idle=12)
net   inflight max=1.1k(retry_wait=0) · write_buf max=48KB · sched_lag max=1ms
sys   cpu proc avg=22% max=41% host avg=35% max=60% · heap avg=1.1GB max=1.6GB/2GB after_gc=0.9GB · rss max=2.3GB/3GB · gc n=31 total=420ms max=38ms@14:02:55
```

The fields capture stats over the last window (5 minutes by default):

* Service lines are labelled with the service identifiers from [RFC 0067](0067-extended-sdk-observability-rto-v2.md): `kv`, `query`, `search`, `analytics`, `views`, `management`, `eventing`.  While this sounds excessive, in many cases we will only see zero or one HTTP lines.
  Each has: attempt count; errors, split by error name when non-zero; latency p50/p99/max, with the time the max was first reached.
  KV shows server-reported duration alongside application-observed latency (`srv/app`).
  `connect`: connection successes (ready for operations), and failures (split by category when non-zero).  `disconnect`: unexpected disconnects, and planned closes (with idle closes for HTTP services, whose connections are much more transient than KV's).  Both as defined in [KV connections](#kv-connections).
* `net`: the most SDK-specific line.  The aim here is to show useful internals.  The sample line here shows retries by retry reason (non-zero only); peak in-flight requests, and peak waiting on a retry backoff; peak bytes buffered for writing across all connections; and `sched_lag`, how far past their due time the SDK's own scheduled tasks ran.  A large `sched_lag` points to the process being starved, e.g. by GC pauses or application code blocking SDK threads.
* `sys`: process and host CPU, as a percentage of all available cores (so 100% means every core fully busy); heap; resident memory (with container limit where available).  And a platform-specific GC.

When non-zero, the categories look like this:

```
kv    n=1.1M err=6(UnambiguousTimeout=3 AmbiguousTimeout=1 RequestCanceled=2) srv/app ms p50=0.1/0.4 p99=0.4/3.1 max=6/2500@14:03:12 · connect ok=1 fail=3(ConnectTimeout=2 ConnectionRefused=1) · disconnect unexpected=1 closed=0
query n=8.0k err=1(InternalServerFailure=1) ms p50=12 p99=96 max=2010@14:03:12 · connect ok=12 fail=0 · disconnect unexpected=0 closed=12(idle=12)
net   retry KV_NOT_MY_VBUCKET=120 SOCKET_CLOSED_WHILE_IN_FLIGHT=35 · inflight max=4.2k(retry_wait=40) · write_buf max=1.2MB · sched_lag max=1.4s
```

For consistency across SDKs, names come from the existing RFCs wherever possible:

* Request errors use the [RFC 0058](0058-error-handling.md) error name without any `Exception` suffix (e.g. `UnambiguousTimeout`, `RequestCanceled`).  Where an error has no RFC name, the SDK uses its own error name, also without the suffix.  This includes generic errors (e.g. `Query` for `QueryException` and `Couchbase` for `CouchbaseException`) and platform errors (e.g. `IllegalArgument` for Java's `IllegalArgumentException`).
* Retry reasons use the [RFC 0049](0049-sdk3-retry-handling.md) names (e.g. `KV_NOT_MY_VBUCKET`).  Where an SDK's retry reason has no RFC equivalent, it uses its own name.
* Connection failures use these categories:
  * `ConnectTimeout`: the connection attempt timed out, at any stage.  The stage on the connect failed line says where.
  * `ConnectionRefused`: the server actively refused the connection.
  * `TlsFailure`: the TLS handshake failed.
  * `AuthenticationFailure`: authentication failed (the RFC 0058 name).
  * `BucketNotAccessible`: select bucket failed with `NO_ACCESS`, as the bucket does not exist or the user has no access to it.
  * `BucketNotOnNode`: select bucket failed with `NOT_FOUND`, as the node does not host the bucket.
  * `Other`: anything else.

Errors only include real failures.  Particularly useful to capture are: timeouts, cancellations (including the SDK cancelling in-flight ops when a connection drops), service/node/endpoint unavailable, authentication failures, and internal errors.
Rather than listing what to include, we define what to exclude, so that new error types count by default.
Expected KV outcomes that applications can reasonably use as control flow are excluded entirely.  The obvious ones are `DocumentNotFound` (and `DocumentUnretrievable`, its replica-read form), and `DocumentExists` for caching use-cases, and we will also include `CasMismatch`, `DocumentLocked`, `PathNotFound`, `PathExists` and `PathMismatch`.
Attempts failing with one of these are regarded as successful for the purposes of this RFC, and count towards the attempt count and latency as normal.
Requests the SDK cancels because the application is no longer waiting for them are not errors either, and are not counted: e.g. the other replica requests once a `getAnyReplica` has its first response.
All errors from HTTP services are included, including those caused by the request itself (e.g. `ParsingFailure`, `IndexNotFound`).
Every included error other than a timeout counts towards `breakdownOnRequestErrors`.  (To be explicit: the excluded errors like `DocumentNotFound` do _not_ trigger breakdowns.)
Errors caused by the request itself (e.g. `ParsingFailure`) do trigger breakdowns.  These should not reach production, so breakdowns from them should be rare, and it saves SDKs having to classify errors.

What counts as an attempt, and how it is measured:

* An attempt is one send of a request to the server, as in app telemetry ([RFC 0084](0084-app-service-level-telemetry.md)), rather than one call to a user-facing SDK API as in the [RFC 0067](0067-extended-sdk-observability-rto-v2.md) metrics (defined as an "operation" in this RFC).
  So each retry is a separate attempt, and SDK APIs that send several requests count each one: e.g. a `getAllReplicas` with two replicas counts three, a range scan counts each create, continue and cancel, and a query that first needs a separate prepare counts two.
  This keeps APIs with very different latency profiles (e.g. a long range scan) from distorting a service's latency, without requiring the overhead of the server's solution of per-op histograms.  It also keeps these stats focussed on the time spent doing useful work, rather than waiting in backoff retry queues.  
  An accepted downside is that the latencies won't match exactly with the user's view, particularly when timeouts and retries are involved.
  To help provide both, breakdowns will include `req` lines (detailed below) that will more accurately tie to the user's view.
* Retries do not show up in latency, since each attempt is measured separately.  They are visible instead in the `retry` field of the `net` line, by retry reason (e.g. `KV_TEMPORARY_FAILURE`).
* A request that fails counts as one error (e.g. a timeout), against its final attempt (or the most recent attempt, if none is in flight).  Attempts that fail and are retried are not errors: they show only in `retry`.
* Requests the SDK makes for its own purposes count like any other: durability polling, polling for management changes to take effect, and a transaction's own requests (including staging, ATR and lost-transaction cleanup requests).
* The exceptions are connection and config housekeeping, which is not counted: config fetches, connection setup (e.g. `HELLO`, SASL, select bucket), keep-alives, and collection ID fetches.
  The pings, whether made by `waitUntilReady` or an explicit ping, are counted.
* Transactions do not get a line of their own.
* Latency runs from the request being sent to its response.  An attempt that ends without a response (e.g. it times out, or its connection drops) has latency from being sent until the SDK stops waiting for it.  For streaming services (query, analytics, search, views) it runs to the end of the stream, and the attempt is counted then.  The end of the stream is when the SDK has read all of it, or the connection closes.  Where the application reads the rows at its own pace, this includes its backpressure.  Where the SDK reads the rest of the stream even if the application cancels or never reads the rows, latency runs until it has done so.  An error arriving in the stream is counted with the attempt.
* `srv` is the duration the server reports in the KV response, shown as `-` if it was not reported.
* p50 and p99 may be approximate (e.g. from a histogram with ~1% error).  `max` should be exact (unless [sampling](#sampling) is on), and its time is when the attempt that first reached it completed (for streaming services, when its stream ended).

The separator is `·` (U+00B7), which is in Latin-1 and survives most log pipelines.

### Windows

Interval and sub-window boundaries are aligned to the clock where practical (e.g. with the defaults, sub-windows start on whole minutes), so they are easy to correlate with other logs.
The first interval after startup is therefore usually partial.
The SDK also emits a final, partial interval on shutdown, so stats leading up to it are not lost.

Each interval's output must be preceded by the SDK instance identifier (the same one logged at [SDK startup](#sdk-startup)), for applications that create more than one (in the JVM SDK, a header line with the core ID).

### Breakdowns

We do not want to spam the user's INFO logging.  But equally, a compact stats summary every N minutes is not usefully granular enough for some issues.
The solution is breakdowns.
If any breakdown threshold is met, the reasons are appended to the first line, and each line is followed by one line per sub-window, so the interval containing the problem can be seen at finer resolution:

```
kv    n=1.1M err=5(UnambiguousTimeout=3 RequestCanceled=2) srv/app ms p50=0.1/0.4 p99=0.4/3.1 max=6/2500@14:03:12 · connect ok=1 fail=0 · disconnect unexpected=1 closed=0 · issue detected: kv req_errors=2≥1, kv disconnects=1≥1, gc max=1.9s≥500ms
 └ 14:00 kv    n=240k err=0 srv/app ms p50=0.1/0.4 p99=0.4/2.0 max=5/28 · connect ok=0 fail=0 · disconnect unexpected=0 closed=0
 ...
 └ 14:04 kv    n=233k err=0 srv/app ms p50=0.1/0.4 p99=0.4/2.2 max=6/40 · connect ok=0 fail=0 · disconnect unexpected=0 closed=0
query ...
 └ 14:00 query ...
 ...
```

Sub-window lines are shown for each service that has a line in the interval, even if it had no activity in that particular sub-window.

In a breakdown, each service line (and each of its sub-window lines) is also followed by a `req` line, showing where requests' time went.  It is omitted where no requests completed, as there is nothing to show:

```
kv    n=1.1M err=3(UnambiguousTimeout=3) srv/app ms p50=0.1/0.4 p99=0.4/3.1 max=6/62@14:03:12 · connect ok=0 fail=0 · disconnect unexpected=0 closed=0 · issue detected: kv sdk_delay io_wait=2.4s≥1s
      req max ms encode=0.8 sdk=0.4 conn=0 io_wait=2400 compress=0.2 out=0.1 net=61 srv=0.3 in=0.1 decode=0.9 retry=0 user=2000
 └ 14:00 kv    n=240k err=0 srv/app ms p50=0.1/0.4 p99=0.4/2.0 max=5/28 · connect ok=0 fail=0 · disconnect unexpected=0 closed=0
 └ 14:00 kv    req max ms encode=0.5 sdk=0.2 conn=0 io_wait=0.3 compress=0.1 out=0.1 net=27 srv=0.2 in=0.1 decode=0.6 retry=0 user=0.2
 ...
```

Unlike latency, which measures each attempt separately, these follow a request from the start of the API call to the request completing with success or failure back to the user, across any retries.
For most APIs, e.g. a KV get, that is the whole API call.  APIs that send several requests (e.g. `getAllReplicas`) have phases for each.
Where a request is retried, each phase is summed across its attempts.
This is so a slow or timed out request can be traced to where its time went.  Each field is the max over requests completing in the window, taken independently.  
Each phase below needs to be completely orthogonal - no time can be included in both.  
The phases below are suggested but are somewhat dependent on the architecture of each SDK, and not every SDK will be able to provide every one.  
SDKs should feel free to adjust, add or remove phases to suit their needs.
Note that capturing timings at this granularity may be expensive: it applies to every request, on the hot path, whether or not a breakdown is logged.  SDKs should check the overhead, and merge or drop phases where it is not negligible.
The overall goal is to break down the time spent handling requests as accurately and granularly as is possible and useful, focusing on what are likely to be key contention points (queues, buffers, networks).

* `encode`: serializing the user's content, e.g. to JSON.
* `sdk`: running SDK code, e.g. validation, building the request (except `encode` and `compress`) and handling the response (except `decode` and `compress`).  The aim here is to find slowness within the SDK itself, with any work that can take a while or block being ideally pulled out into its own separate phase. 
* `conn`: waiting for a new connection to be opened for the request.  (Some SDKs handle this by putting the request into retry, which will show up in the `retry` phase instead; the `conn` phase can be dropped if so).
* `io_wait`: waiting for an IO thread to pick the request up.  A large value suggests SDK threads are busy or blocked, e.g. by application code.
* `compress`: compressing the request and decompressing the response (e.g. with Snappy).
* `out`: written by the SDK, but not yet handed to the OS socket.  E.g. it's queued within the network library.  Not all network libraries will expose this information.
* `net`: from there to the response arriving (at the kernel if `in` is measured, otherwise at the SDK), excluding `srv` where known.  The intent is to capture the network round trip as accurately as possible.
* `srv`: the duration the server reports, as on the service line.  `-` if not reported, in which case it is included in `net`.
* `in`: from the response arriving at the kernel layer to it being provided to the SDK, in the unlikely event that the network library provides this data.
* `decode`: deserializing the response into the user's type, e.g. from JSON.  Where the SDK does this lazily in application code (e.g. when the application asks for a result's content), it can't be tracked here and this phase can be dropped.  It will ideally appear in `user` instead.
* `retry`: waiting on retry backoffs, which in some SDKs may include waiting for a connection to become available.
* `stream`: streaming services only, from the first response to the end of the stream.  This is server and network time where the SDK reads the whole stream itself (e.g. a blocking API), and also includes the application's backpressure where it reads the rows at its own pace.  Application work on each row that runs on SDK threads also shows here, not in `user`.
* `user`: how long application callbacks on the completed request held an SDK thread, where it can be measured.  This comes after the request completes, so isn't part of its own time, but it can hold up other requests (seen as their `io_wait`).  Note this can be a particularly key real-world diagnostic tool.

There are specific breakdown triggers, defined in the `Configuration` section, that most SDKs should be able to implement.  
In addition SDKs are free to implement additional ones, following these design aims:

* We do not want to concern users about the kinds of occasional one-off transient issues that are inevitable in large-scale distributed computing.  This is why timeouts get a separate breakdown trigger to other errors.

Sub-window lines omit the `@time` annotations and limits.
Sub-windows are always collected, so the breakdown covers the interval in which the problem occurred, rather than only subsequent ones.

### Configuration

| Setting | Default | Notes |
|---|---|---|
| `mode` | `LOG` | `LOG`: collect, log, and deliver to the application.  `COLLECT_ONLY`: collect and deliver to the application, but do not log.  `DISABLED`: do not collect. |
| `interval` | 5m | Minimum 10s, to prevent excessive logging.  Lower values raise an `InvalidArgumentException`. |
| `subWindows` | 5 | Number of sub-windows per interval, for the breakdown.  Each sub-window is `interval / subWindows` long.  0 or 1 disables the breakdown. |
| `sampleEvery` | 1 | Time 1 request in this many, so users can reduce the per-request cost.  1 times every request.  See [Sampling](#sampling).  Values below 1 raise an `InvalidArgumentException`. |
| `breakdownOnRequestErrors` | 1 | Failed requests, excluding timeouts and expected errors.  0 disables this trigger. |
| `breakdownOnRequestTimeouts` | 10 | Timed out requests (`UnambiguousTimeout` or `AmbiguousTimeout`).  0 disables this trigger. |
| `breakdownOnUnexpectedDisconnects` | 1 | Unexpected disconnects, as defined in [KV connections](#kv-connections).  0 disables this trigger. |
| `breakdownOnAvgProcessCpuPercent` | 90 | Mean process CPU over the interval, as a percentage of all available cores.  The mean rather than the peak, so brief spikes do not trigger it.  0 disables this trigger. |
| `breakdownOnSdkDelay` | 1s | Max `sdk`, `io_wait` or `user` [phase](#breakdowns) time of any request.  These point to the SDK being slow, starved or blocked, e.g. by application code on SDK threads.  0 disables this trigger. |

The defaults above are starting points, not commitments: SDKs may change them over time (particularly `sampleEvery` and the breakdown thresholds) as we learn from real use.  The setting names and meanings are the stable API.  User and API docs should not state the default values, only that if a setting is not specified the SDK chooses an appropriate default, which may change between releases.  This applies to all defaults in this RFC, including the `maxAllowedInstances` limit.

Breakdown thresholds are evaluated over the whole interval, and are met when the value is ≥ the threshold.

A value of < 0 for any numerical value raises an `InvalidArgumentException`.

Additionally, SDKs are free to expose platform-specific breakdown triggers, such as `breakdownOnGcPause` and `breakdownOnHeapAfterGcPercent` (heap in use after the most recent GC, as a percentage of max heap) in JVM.  
Triggering on excess internal network queues, or particular errors from network libraries, are also sensible to consider.

#### Sampling

There can be a small performance cost to the extra statistics tracking, so we offer sampling in the form of a `sampleEvery` configuration option: with N > 1, only every Nth request is timed.

* Counts stay exact.  `n`, `err`, connection and retry counts include every attempt, so the error, timeout and disconnect breakdown triggers are unaffected.
* Latency p50/p99/max, `srv`, and the `req` phase maxima come from the sampled requests only.  The maxima are no longer exact, so are shown as `samp_max` rather than `max`, and the first line shows the rate, e.g. `sample=1/100`.
* Triggers based on timings (`breakdownOnSdkDelay`) are evaluated over the sampled requests only, so can miss a slow request that was not sampled.

Sampling is per request, rather than operation.
While this might seem counter-intuitive, it's often cheaper to implement this way, and everything that sampling feeds (the req lines and the phase maxima) is per request. Nothing in the output is per operation, so sampling per operation wouldn't make any line more accurate.

### Delivery to the application

In `LOG` and `COLLECT_ONLY` modes, the SDK delivers each interval's stats to the application, so it can store them wherever it chooses.
This is push-based: there is no API to fetch stats on demand.

The mechanism is SDK-specific.  A callback configured alongside the other settings is a sensible default.  SDKs with an existing mechanism for this should use it: for example the JVM SDK publishes an event on its event bus.

The stats are delivered as an object exposing only the human-readable text (as logged) and a JSON export.
Both formats are explicitly undefined and may change in any release: the intent is that users can store them as an opaque blob for debugging, not parse them.

## Pre-existing fundamentals
As part of this design, sweeps were performed on existing SDK implementations to check that the new rules would not result in log spam or other harmful artifacts.  
As long as the SDKs are following previous RFCs correctly, they will not.  
But, some specific cases were discovered where there were SDK implementation discrepancies, that will be called out below.  
None of these are behaviour changes required by this RFC.  They only restate existing RFC requirements that are not being universally followed, and will lead to incompatibility issues with this RFC until rectified.

### Non-hosting nodes
SDKs must not open bucket KV connections to nodes that do not host the bucket.
Per [RFC 0048](0048-sdk3-bootstrapping.md), only the `nodesExt` entries index-matched against the bucket config's `nodes` list are KV nodes for that bucket.
`nodesExt` can list further nodes with a KV port, for example during a rebalance-in or delta recovery, and select bucket on these fails with `NOT_FOUND` (0x01) until the bucket is placed there.
Connecting to them would produce a steady stream of connect failures, and make diagnostics report the bucket as degraded.
This was agreed across SDKs in CBD-2653.
Temporary line that will be removed closer to RFC resolution time: At time of writing Java and Go implement.  .NET partially implements (matches by hostname substring rather than index when `nodesExt` is longer).  C++ and Rust do not.

# Changelog

* December 1, 2026 - Revision #1 (by Graham Pople)
    * Initial draft
