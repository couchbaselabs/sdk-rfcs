# Meta

* RFC Name: Conversational Query
* RFC ID: 86
* Start Date: 2026-08-31
* Owner: Anirudh Lakhotia, Jared Casey
* Current Status: DRAFT
* Revision: 3
* Supporting Material: [sdk-design](https://github.com/couchbaselabs/sdk-design/tree/main/server-aligned/totoro/query-begin-chat)

# Summary

Conversational Query lets applications submit natural-language prompts to the Query service and receive generated statements and, when executed, query results. This RFC defines the SDK APIs for one-shot queries, multi-turn chats, model configuration and credentials, and continuing chats across application requests.

# Motivation

A live chat resides on a single Query node, and Query does not forward chat requests to its owner. Successive requests may be handled by different SDK instances, so applications need a way to continue a chat without retaining the original SDK object. The SDK therefore provides explicit lifecycle operations and a serializable handle for routing subsequent requests, while Query remains responsible for the chat's server-side state.

# General Design

One-shot queries are independent requests. Chats use explicit BEGIN, ASK, PAUSE, RESUME, and END operations. Query manages chat state and persists it while paused; the SDK retains the chat id and routing information needed to reach the owning node.

A one-shot `query` uses the supplied model and credential for that request. A `ConversationalQueryChat` uses the model and credential supplied to `beginChat` or `attachChat`; neither is stored in `ConversationalQueryChatHandle`. Query generates SQL++ and executes eligible statements by default, subject to the `execute` option. Generated statements run under the caller's Couchbase identity, while model-provider access uses separate credentials.

## API

```
Cluster.conversationalQuery() -> ConversationalQuery

ConversationalQuery
    query(prompt string,
          keyspaces list<ConversationalKeyspace>,
          [options ConversationalQueryOptions])
        -> ConversationalResult

    beginChat(keyspaces list<ConversationalKeyspace>,
              [options ConversationalBeginChatOptions])
        -> ConversationalQueryChat

    attachChat(handle ConversationalQueryChatHandle,
               [options ConversationalAttachChatOptions])
        -> ConversationalQueryChat    // local operation; performs no server I/O

ConversationalQueryChat
    ask(prompt string, [options ConversationalAskOptions])   -> ConversationalResult
    pause([options ConversationalPauseOptions])              -> ConversationalMetaData
    resume([options ConversationalResumeOptions])            -> ConversationalMetaData
    end([options ConversationalEndOptions])                  -> ConversationalMetaData

    handle() -> ConversationalQueryChatHandle

ConversationalQueryChatHandle
    toJson() -> string
    fromJson(json string) -> ConversationalQueryChatHandle   // static; local operation

ConversationalKeyspace
    ConversationalKeyspace(bucketName string, scopeName string, collectionName string)
    fromCollection(collection Collection) -> ConversationalKeyspace   // static; local operation

ConversationalResult
    rows                                          // normal Query row handling
    metaData() -> ConversationalMetaData
    generatedStatement() -> optional<string>

ConversationalMetaData
    requestId() -> string
    clientContextId() -> string
    status() -> QueryStatus
    warnings() -> list<QueryWarning>
    metrics() -> optional<QueryMetrics>
    profile() -> optional<JsonObject>
    requestTokens() -> optional<ConversationalTokenUsage>
    chatTokens() -> optional<ConversationalTokenUsage>
    naturalLanguageProcessingTime() -> optional<Duration>
    generatedStatementExecuted() -> optional<bool>

ConversationalTokenUsage {
    promptTokens optional<int>
    completionTokens optional<int>
    totalTokens optional<int>
}

ConversationalModelCredential
    capella(email string, password string, organizationId string)
    credentialStore(credentialName string)
    apiKey(key string)

ConversationalModelOptions {
    provider string
    name string
    endpoint string
    outputTokenLimit int
    moderation optional<bool>
    raw map<string, JsonValue>
}

ConversationalQueryOptions {
    model ConversationalModelOptions
    credential ConversationalModelCredential
    hint string
    execute optional<bool>
    output ConversationalOutput
    useKnowledge optional<bool>
    // plus the shared fields below
}

ConversationalBeginChatOptions {
    model ConversationalModelOptions
    credential ConversationalModelCredential
    inactivityTimeout Duration
    useKnowledge optional<bool>
    timeout Duration
    retryStrategy RetryStrategy
    parentSpan RequestSpan
}

ConversationalAttachChatOptions {
    model ConversationalModelOptions
    credential ConversationalModelCredential
}

ConversationalAskOptions {
    hint string
    execute optional<bool>
    output ConversationalOutput
    // plus the shared fields below
}

QueryOptions fields shared by ConversationalQueryOptions and ConversationalAskOptions {
    scanConsistency QueryScanConsistency
    consistentWith MutationState
    scanWait Duration
    useReplica bool
    clientContextId string
    metrics bool
    profile QueryProfile
    timeout Duration
    retryStrategy RetryStrategy
    parentSpan RequestSpan
    rawParameters map<string, JsonValue>
}

ConversationalPauseOptions {
    summarize optional<bool>
    timeout Duration
    retryStrategy RetryStrategy
    parentSpan RequestSpan
}

ConversationalResumeOptions {
    timeout Duration
    retryStrategy RetryStrategy
    parentSpan RequestSpan
}

ConversationalEndOptions {
    timeout Duration
    retryStrategy RetryStrategy
    parentSpan RequestSpan
}

ConversationalOutput {
    Sqlpp
    FtsSqlpp
    JsUdf
}
```

All option fields are optional. Unless this RFC specifies otherwise, unset Conversational Query-specific fields are omitted from requests. Normal Query defaults and generated parameters still apply to every request the SDK sends to Query, including `metrics: false` and `client_context_id`.

`rawParameters` supplies Query request parameters, while `ConversationalModelOptions.raw` supplies additional model configuration.

### Naming

SDKs may use a flat or namespaced API, as appropriate for the language.

For a flat API, types introduced by this RFC use the `Conversational` prefix, except for `ConversationalQuery`, `ConversationalQueryChat`, and `ConversationalQueryChatHandle`.

A namespaced API groups these types, for example as `ConversationalQuery.BeginChatOptions` and `ConversationalQuery.Chat.AskOptions`.

SDKs may use flat exception names in their existing error namespace even when the rest of the API is namespaced.

This RFC uses flat names.

### Model and credential

A one-shot `query` sends the model and credential supplied in `ConversationalQueryOptions`. `beginChat` and `attachChat` keep them in the returned `ConversationalQueryChat`, without sending them to Query. Each `ask` sends the `ConversationalQueryChat`'s model and credential, if supplied. `pause` does the same unless `summarize` is `false`.

The SDK captures the model and credential, including the contents of `ConversationalModelOptions.raw`, when `beginChat` or `attachChat` is called. Later changes to the supplied options do not affect the returned `ConversationalQueryChat`, and its model and credential cannot be changed on that instance. To use a different model or credential with the same server-side chat, the application creates a new `ConversationalQueryChat` using `attachChat(chat.handle(), options)`. The new instance uses only the model and credential supplied in `ConversationalAttachChatOptions` and does not inherit either from the original `ConversationalQueryChat`. The two instances maintain routing state independently.

### QueryOptions fields

The listed QueryOptions fields retain their existing types, semantics, and wire mappings.

BEGIN, PAUSE, RESUME, and END use their operation's `timeout` when set. Otherwise, the SDK's normal Query operation timeout applies.

`rawParameters` follows RFC 0056.

The SDK does not expose prepared statements, named or positional parameters, `readonly`, or `preserveExpiry` for Conversational Query, and must send these requests as adhoc. The SDK must send one-shot `query` with `readonly` set to `true`.

## Model Credentials

`ConversationalModelCredential` authenticates Query's calls to the model provider and is separate from Couchbase authentication. It is not accepted in `ClusterOptions`.

The **direct-provider path** sends model requests directly from Query to the configured provider instead of through the Capella iQ intermediary. The Capella path is selected when the credential is `capella`. `credentialStore`, `apiKey`, or no credential use the direct-provider mapping.

| Credential | Request parameters |
| --- | --- |
| `capella(email, password, organizationId)` | `natural_cred` = `email:password`; `natural_orgid` = organization id |
| `credentialStore(credentialName)` | `natural_config.cred_id` |
| `apiKey(key)` | `natural_config.api_key` |

The SDK must redact `natural_cred` and `natural_config` from errors, error contexts, diagnostics, logs, and tracing. Capella passwords, API keys, and `ConversationalModelOptions.raw` values must not appear in diagnostic output, including string representations of credentials and options.

## Model Options

`provider` and `name` are open strings, and `endpoint` is a provider-specific URL; all are sent as supplied. An explicit endpoint can be used without a model credential.

### Raw model options

`raw` is a forward-compatibility mechanism for additional Query `natural_config` fields.

If a supplied typed option and a `raw` entry map to the same `natural_config` key, the SDK must give the typed option precedence.

The SDK must reject `cred_id` and `api_key` in `raw`. The SDK copies the remaining `raw` entries to `natural_config` without filtering them.

The SDK must reject model options unsupported by the selected credential path. This check and the `cred_id`/`api_key` check above must be performed before sending a one-shot `query` request or BEGIN, and before `attachChat` returns a `ConversationalQueryChat`. `ask` and `pause` use the configuration checked when the `ConversationalQueryChat` was created. See [Model option mapping](#model-option-mapping).

## One-shot Query

`query` submits a single natural-language prompt with at least one caller-supplied `ConversationalKeyspace`. It returns the generated statement when present, together with any execution results. The SDK must reject an empty keyspace list with `InvalidArgumentException`.

`ConversationalKeyspace` holds the bucket, scope, and collection names. `fromCollection` creates a keyspace from an existing `Collection`. Applications that already have the names can create a keyspace without opening the bucket.

## Chat Lifecycle

A live chat exists only on its owning Query node and may be lost if that node becomes unavailable or the chat expires. Query persists chat state only while the chat is paused, and a paused chat has a server-controlled expiry. The SDK must not predict that expiry or reject requests using hard-coded limits.

SDK implementations must support concurrent operations on a `ConversationalQueryChat` without corrupting local state, but do not guarantee their order. Applications must serialize PAUSE, RESUME, and END operations on the same chat, including across `ConversationalQueryChat` instances, and any other operations whose order matters.

### Routing

The SDK retains routing information, not server lifecycle state. A retained owner identifies the Query node to which chat operations are routed; it does not guarantee that the chat is still live on that node.

Routing information may become stale if another `ConversationalQueryChat` instance or an ordinary Query request changes the same chat, the chat expires, or a PAUSE or RESUME response is lost.

The retained owner is unchanged unless one of the following occurs:

- When BEGIN succeeds, it becomes the node BEGIN was sent to.
- When RESUME succeeds, returns 19255, or may have been dispatched but its outcome is unknown, it becomes the node RESUME was sent to.
- When PAUSE succeeds, or RESUME to the retained owner returns 19243, it is cleared.

The SDK must not probe for chat state or perform lifecycle operations on the application's behalf. A server or transport error does not by itself prevent the application's next explicit operation.

### Begin

`beginChat` creates a new chat. The SDK selects a Query node (see [Node Affinity](#node-affinity)) and sends BEGIN to that node with the requested keyspaces, Knowledge choice, and optional inactivity timeout.

The keyspace rule for `query` also applies to `beginChat`.

### Ask

`ask` sends the prompt to the retained owner.

### Pause

`pause` sends PAUSE to the retained owner.

`summarize` controls whether Query may summarize the conversation before saving it. When it is unset or `true`, PAUSE may invoke the model. When `summarize` is `false`, the SDK omits model inputs.

### Resume

The SDK must allow `resume` even when a retained owner exists, since that routing information may be stale.

If the retained owner is resolvable, the SDK sends RESUME to that node. Otherwise, it selects a Query node as for BEGIN.

### End

`end` sends END to the retained owner.

After END succeeds, the local `ConversationalQueryChat` wrapper is closed. Further server operations and `handle()` on that object fail locally with `InvalidArgumentException`.

## Chat Handle

`ConversationalQueryChatHandle` is an opaque, serializable representation of the client state needed to continue and route a chat.

`handle()` returns an immutable snapshot of the `ConversationalQueryChat`'s current handle state.

The handle's JSON form is an object with only these fields:

| Field | Value |
| --- | --- |
| `chatId` | The chat id, as a string. |
| `owner` | The retained owner's `nodeUUID` (see [Node Affinity](#node-affinity)), or `null` when no owner is retained. |

A `ConversationalQueryChatHandle` must be used with the same Couchbase cluster where the chat was created. The SDK does not verify this.

`fromJson()` must reject a malformed handle, a handle missing any field above, or a field of the wrong type (`owner` may be `null`) with `InvalidArgumentException`, and must ignore unrecognized fields.

## Knowledge

Conversational Query can use Knowledge entries configured in Query. `ConversationalQueryOptions.useKnowledge` controls one-shot use. `ConversationalBeginChatOptions.useKnowledge` sets chat use at BEGIN, and Query retains it for the chat. Both default to `false`.

# Implementation Details

## Node Affinity

A live chat is held in memory by one Query node, and Query does not forward a chat request to its owner. The SDK must therefore send ASK, PAUSE, and END to the retained owner.

The SDK retains the owner's `nodeUUID` from `nodesExt` in the cluster configuration.

For operations routed to a retained owner, the SDK resolves that owner's `nodeUUID` against the current cluster configuration before each dispatch attempt and uses the node's Query endpoint for the selected network and TLS setting.

A retained owner is unresolvable if its `nodeUUID` is absent from the current cluster configuration or its node has no usable Query endpoint for the selected network and TLS setting. Before the first cluster configuration arrives, the SDK follows normal Query service readiness handling instead of treating the owner as unresolvable. Transient connection state, including a local circuit breaker, does not make a resolvable owner unresolvable.

The SDK does not trigger an additional configuration refresh beyond normal topology handling.

For ASK, PAUSE, and END, no retained owner or an unresolvable owner causes `ConversationalChatCurrentlyUnavailableException`.

The SDK fails locally with this error, keeps the routing information, and does not automatically retry or reroute the request.

A complete, successfully parsed Query response is treated as a returned server response for routing, even if its error maps to `AmbiguousTimeoutException`. If no complete response is available after the request may have been dispatched, the outcome is unknown.

For BEGIN, or RESUME without a resolvable retained owner, the SDK selects a Query node with a `nodeUUID` and a usable Query endpoint for the selected network and TLS setting in its current cluster configuration, and sends the request there. The SDK must record the owner before completing a successful BEGIN or RESUME.

Chats are not supported on Capella Private Link. When the current cluster configuration maps different Query `nodeUUID`s to the same Query host and port for the selected network and TLS setting, `beginChat` and any `ConversationalQueryChat` operation that would contact Query must fail locally with `FeatureNotAvailableException`.

## Wire Mapping

Statement options are encoded as a JSON object in the `WITH` clause. For `USING AI`, the natural-language prompt follows the object as plain text.

For example:

```text
USING AI WITH {"keyspaces":["`travel-sample`.`inventory`.`hotel`"],"knowledge":true,"execute":false,"output":"SQL"} Find hotels in Paris
```

### Operations

| Operation   | Statement                          | `WITH` fields                                                  | Model inputs                                                                                      |
| ----------- | ---------------------------------- | -------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| `query`     | `USING AI WITH <options> <prompt>` | `keyspaces`; optional `knowledge`, `hint`, `execute`, `output` | Send the supplied model and credential, if any.                                                   |
| `beginChat` | `BEGIN CHAT WITH <options>`        | `keyspaces`; optional `knowledge`, `timeout`                   | Do not send the model or credential; the returned `ConversationalQueryChat` retains them.         |
| `ask`       | `USING AI WITH <options> <prompt>` | Optional `hint`, `execute`, `output`                           | Send the `ConversationalQueryChat`'s model and credential, if any.                                |
| `pause`     | `PAUSE CHAT [WITH <options>]`      | Optional `summarize`                                           | Send the `ConversationalQueryChat`'s model and credential, if any, unless `summarize` is `false`. |
| `resume`    | `RESUME CHAT`                      | None                                                           | None.                                                                                             |
| `end`       | `END CHAT`                         | None                                                           | None.                                                                                             |

`USING AI` always includes `WITH`, using `WITH {}` when there are no fields, so that Query does not parse prompt text as options. Other statements omit `WITH` when there are no fields.

For every chat operation except BEGIN, the SDK must send the stored chat id as the string request parameter `natural_chatid`.

The SDK must use the `WITH` fields below for `hint`, `execute`, and `output`. It must not also send the corresponding `natural_*` request parameters.

### `WITH` Fields

| Field       | Encoding                                                                                                                                           |
| ----------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| `keyspaces` | An array of SQL++ keyspace paths, one per `ConversationalKeyspace`. The SDK builds each path from the bucket, scope, and collection names, quoting each name with backticks and joining them with dots, for example ``["`travel-sample`.`inventory`.`hotel`"]``. A bucket name containing a dot, such as `tenant.eu`, stays one quoted name. |
| `knowledge` | `useKnowledge` as a JSON boolean. Omit when unset; the server default is `false`. Send on `query` and `beginChat`; omit on `ask`. |
| `hint`      | JSON string when supplied; otherwise omit.                                                                                                         |
| `execute`   | JSON boolean. Omit when unset; the server default is `true`.                                                                                        |
| `output`    | `Sqlpp` maps to `"SQL"`, `FtsSqlpp` to `"FTSSQL"`, and `JsUdf` to `"JSUDF"`. Omit when unset; the default is SQL output.                                             |
| `timeout`   | `ConversationalBeginChatOptions.inactivityTimeout`, encoded as an integer number of seconds, rounded up. Omit when unset. |
| `summarize` | JSON boolean when explicitly `true` or `false`; omit when unset.                                                                                   |

### Model option mapping

The SDK sends `natural_config` as a JSON object and omits it when it would be empty.

| `ConversationalModelOptions` | Capella path     | Direct-provider path                          |
| ---------------------------- | ---------------- | --------------------------------------------- |
| `provider`                   | `natural_vendor` | `natural_config.provider`                     |
| `name`                       | `natural_model`  | `natural_config.model`                        |
| `endpoint`                   | Unsupported      | `natural_config.endpoint`                     |
| `outputTokenLimit`           | Unsupported      | `natural_config.output_token_limit`           |
| `moderation`                 | Unsupported      | `natural_config.moderation`                   |
| `raw`                        | Unsupported      | Additional top-level `natural_config` entries |

## Results

`ConversationalResult` is a separate public result type with normal Query row semantics and the metadata defined below.

`ConversationalMetaData.profile()` exposes the Query response's `profile` object when present, using the same representation and optionality as ordinary Query metadata.

### Generated statement

When present, the top-level `generated_statement` field contains the generated statement. The SDK exposes it through the optional `generatedStatement()` accessor.

The generated statement must be available without iterating over result rows.

If both `generated_statement` and `results` are present, `generated_statement` precedes `results`.

The SDK must accept responses without `results` or `signature`, including generation without execution and lifecycle responses.

### Chat ID

The SDK reads the top-level string `chatId` from the BEGIN response and retains it in the returned `ConversationalQueryChat`.

### Token usage

`requestTokens` and `chatTokens` are optional top-level response fields that map to `ConversationalMetaData.requestTokens()` and `chatTokens()`. `requestTokens` reports token usage for the current request. The recognized token counter fields are `promptTokens`, `completionTokens`, and `totalTokens`.

`chatTokens` reports cumulative token usage for the chat and, when present, is also exposed in metadata returned by PAUSE, RESUME, and END.

### Metrics

The SDK exposes `metrics.naturalLanguageProcessingTime` through `ConversationalMetaData.naturalLanguageProcessingTime()`, converting Query's duration string to a `Duration`. Existing shared Query types, including `QueryMetrics`, remain unchanged.

### Execution

When present, `metrics.generatedStatementExecuted` is exposed through `ConversationalMetaData.generatedStatementExecuted()`.

## Errors

Except for the rules below, normal Query error handling (RFC 0058) applies.

Unless this RFC specifies another error, arguments that the SDK rejects before sending a request raise `InvalidArgumentException`.

The SDK must preserve the server code, message, and `reason` in the Query error context, subject to credential redaction. `reason` may be a nested Query error with its own `code` or a plain string.

The Query error context may include the prompt as part of the statement. If the SDK logs the prompt, including through an error context, it must apply its usual user-data redaction rules for Query statements.

The mappings below apply only to Conversational Query operations. When a response contains multiple Query errors, the first top-level Query error determines both the SDK error mapping and any error-specific routing rule. Nested errors affect handling only where this RFC explicitly says so.

| Code  | SDK handling                                                                                                                                     |
| ----- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| 19220 | Too many natural-language requests are waiting on the receiving node. `RateLimitedException`. |
| 19221 | A natural-language request waited too long for admission on the receiving node. `RateLimitedException`. |
| 19222 | Natural-language processing is disabled on the receiving node. `FeatureNotAvailableException`. |
| 19226 | Model `name` was supplied without `provider`. `InvalidArgumentException`. |
| 19228 | The model provider is not supported. `InvalidArgumentException`. |
| 19236 | On ASK, PAUSE, or END, the receiving node has no live chat with that id. `ConversationalChatCurrentlyUnavailableException`. |
| 19240 | The node has no available live-chat slots. `RateLimitedException`, including when nested in a 19243 `reason`; preserve both codes. |
| 19241 | The Couchbase identity failed the chat ownership check. `AuthenticationFailureException`. |
| 19243 | RESUME could not restore the chat on the receiving node. Except for nested 19240, no new typed exception is defined for this code: use the SDK's existing handling for an unmapped Query error. It does not prove that the persisted chat is missing. Routing follows [Routing](#routing). |
| 19246 | The chat inactivity timeout is invalid. `InvalidArgumentException`. |
| 19255 | RESUME found the chat already live on the receiving node. No new typed exception is defined for this code: use the SDK's existing handling for an unmapped Query error. Routing follows [Routing](#routing). |
| 19257 | `provider` or `name` is missing. `InvalidArgumentException`. |

`ConversationalChatCurrentlyUnavailableException` is new for this feature and derives directly from `CouchbaseException`. It is raised for ASK, PAUSE, and END when no owner is retained, the retained owner is unresolvable, or Query returns error 19236. Routing information is retained. The error does not establish that the chat has ended, expired, or lacks persisted state.

The `ConversationalChatCurrentlyUnavailableException` error context includes the chat id, the retained owner's `nodeUUID` when one is retained, and the operation.

## Retries and Timeouts

Normal SDK retry and timeout handling (RFC 0049, RFC 0058) applies. One-shot `query` is idempotent, and BEGIN, ASK, PAUSE, RESUME, and END are not. A request timeout reported by Query is handled like an SDK timeout after dispatch.

## Tracing

Each server-facing operation uses its own outer request span name, following RFC 0067:

| Operation | Span name |
| --- | --- |
| `query` | `conversational_query` |
| `beginChat` | `conversational_query_begin_chat` |
| `ask` | `conversational_query_ask` |
| `pause` | `conversational_query_pause` |
| `resume` | `conversational_query_resume` |
| `end` | `conversational_query_end` |

The SDK must not set `db.statement` on these spans, since the statement can contain the prompt.

## Feature Detection

Chat support is advertised by `conversationalQuery` in `clusterCapabilities.n1ql`. If that capability is absent, `beginChat` and any `ConversationalQueryChat` operation that would contact Query must fail locally with `FeatureNotAvailableException`. Normal Query service readiness handling applies until capability information is available. If the capability is known to be absent, `FeatureNotAvailableException` takes precedence over `ConversationalChatCurrentlyUnavailableException` for a missing or unresolvable retained owner.

The capability check does not apply to local operations (`attachChat`, handle parsing, or handle serialization) or to one-shot `query`.

Over `couchbase2://`, `Cluster.conversationalQuery()` must fail locally with `FeatureNotAvailableException`.

The SDK must not add a separate version check for the direct-provider path.

# Documentation

SDK documentation should explain how to save and restore a `ConversationalQueryChatHandle`. The handle is a snapshot, so applications should save an updated handle after `beginChat`, `pause`, or `resume`. A `ConversationalQueryChatHandle` does not contain model or credential configuration. Applications must supply any model and credential configuration needed when reattaching a chat. Otherwise, a later ASK or summarizing PAUSE may fail. `beginChat` and `attachChat` do not verify model availability or model-provider credentials; related errors may surface on a later `ask` or `pause`. Documentation should explain that, on the Capella path, Query can reuse the chat's previous provider and model when both are omitted from a chat turn or summarizing PAUSE (see [MB-75056](https://jira.issues.couchbase.com/browse/MB-75056)).

Documentation should state that Query's default and minimum inactivity timeouts are currently one hour. Query rejects values below this minimum with error 19246, which the SDK raises as `InvalidArgumentException`; the SDK does not enforce this minimum locally.

Documentation must explain that applications must serialize PAUSE, RESUME, and END operations on the same chat, including across `ConversationalQueryChat` instances, and any other operations whose order matters. It should explain that an explicit `resume()` may recover from `ConversationalChatCurrentlyUnavailableException`, but an ASK or lifecycle operation with an ambiguous outcome must not be blindly replayed. END does not delete a paused chat, so the application must resume it first. After END succeeds, previously serialized handles can still be attached, but they cannot continue the chat.

Documentation should explain that `execute(true)` does not guarantee execution. Applications that need to determine whether a statement was executed should enable metrics and inspect `generatedStatementExecuted()` when present. Creating a function generated with `JsUdf` requires a separate ordinary Query request.

SDK documentation must cover the unsupported connection types listed under [Node Affinity](#node-affinity) and [Feature Detection](#feature-detection), and link to the server prerequisites for PAUSE and RESUME, including edition and metadata-storage requirements.

Documentation should warn against storing secrets in Knowledge and explain the Couchbase authorization boundary and what request, chat, and Knowledge content may be sent to model providers. It should state that Knowledge entries are managed through ordinary Query statements and link to server documentation for Capella authentication, credential-store prerequisites, direct-provider configuration, and provider-specific data handling.


# Changelog

* Revision 3 - 2026-09-10 (by Anirudh Lakhotia)

  * Reworked the draft to follow the SDK RFC structure and consolidated the proposed public API.
  * Added feature detection.
  * Consolidated model credential and option handling.
  * Removed superseded background, requirements, questions, deployment prerequisites, and wire-example sections.

* Revision 2 - 2026-09-02 (by Jared Casey)
  * Expanded the original draft with chat lifecycle, credential types, and result handling.

* Revision 1 - 2026-08-31 (by Jared Casey)
  * Original draft.

# Signoff

| Language | Team Member | Signoff Date | Revision |
|---|---|---|---|
| .NET | | | |
| C++ | | | |
| Go | | | |
| Java | | | |
| Kotlin | | | |
| Node.js | | | |
| PHP | | | |
| Python | | | |
| Ruby | | | |
| Scala | | | |
