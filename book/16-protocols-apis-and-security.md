# 16. Protocols, APIs, and Security

When Harbor Bank's transfer service reconnects to a replacement `ledger-primary` after the 11:07 zone failure, the apparent path is simple: client to database. The real path crosses several independently authenticated boundaries. The proxy speaks PostgreSQL to the client and again to compute. Compute speaks a binary page protocol to pageservers and a WAL consensus protocol to safekeepers. Pageservers stream WAL from safekeepers. Controllers use HTTP APIs to configure and stop compute.

Understanding these boundaries is useful for more than security review. Each boundary assigns an identity, a retry policy, and a failure meaning. A PostgreSQL authentication failure is not a pageserver authorization failure; a stale compute address is not a missing timeline; a delayed page response is not a failed commit.

```text
application
    |  TLS + PostgreSQL protocol
    v
proxy  <------ HTTP control-plane APIs
    |  TLS + PostgreSQL protocol
    v
compute_ctl / PostgreSQL
    |                         \
    | libpq + pagestream       \ libpq + walproposer protocol
    v                           v
pageserver  <--- WAL stream --- safekeepers
    |
    v
object storage
```

TLS in this diagram is a deployment and connection configuration, not an intrinsic property of every local test. The components support unauthenticated `Trust` modes for development, and libpq connection strings determine transport details. A production threat model must verify TLS, certificate validation, network policy, and token configuration rather than infer them from the application protocol alone.

## The names carried across the system

Neon has several identity namespaces, and confusing them creates both design and security bugs.

An **endpoint ID** is a routing and lifecycle identity. It tells the proxy and control plane which compute configuration the client wants. A **PostgreSQL role** and **database name** are SQL identities inside that endpoint. The role is authenticated; the database selects a catalog after authentication begins.

A **tenant ID** is the main storage authorization boundary. A **timeline ID** selects a branch or history within that tenant. Pageserver keys also include a **shard**, derived from the tenant shard assignment and the relation/block mapping. An **LSN** identifies a position within timeline history. Safekeeper **membership generations** identify which consensus configuration is entitled to make progress.

The same endpoint normally maps to a particular tenant and timeline, but those IDs are not interchangeable. Endpoint names can participate in user-facing routing and can change compute incarnations; tenant/timeline IDs identify stored history across those incarnations. Storage JWT claims are tenant-scoped in the current shared auth model, not timeline-scoped. The configured timeline and unpredictable timeline identifiers prevent accidental cross-timeline use, but a tenant token is technically broader than one timeline. The book should not claim stronger isolation than the token actually encodes.

## Client to proxy: PostgreSQL with an authentication terminator

The public connection begins with PostgreSQL's startup protocol. TLS negotiation occurs before the startup message, which lets the proxy inspect SNI and select an endpoint hostname. Startup parameters provide the user, database, application name, and selected options. [`proxy/src/proxy/mod.rs`](../proxy/src/proxy/mod.rs) parses that information before calling the authentication backend.

The proxy fetches two kinds of policy from its control-plane client: endpoint access controls, such as IP or private-endpoint allowlists and rate limits, and the PostgreSQL role's authentication secret. The normal secret is a SCRAM verifier, not a plaintext password.

[`proxy/src/auth/backend/classic.rs`](../proxy/src/auth/backend/classic.rs) runs the SCRAM exchange with the client. [`proxy/src/auth/flow.rs`](../proxy/src/auth/flow.rs) supports SCRAM-SHA-256 and, when channel binding is available, SCRAM-SHA-256-PLUS. The proxy validates the client's proof against the server secret and obtains the derived client key plus the stored server key material needed for the next hop. It does not need to recover or retain the user's plaintext password.

If the control plane reports no such role, the proxy still performs the protocol against a random mock SCRAM secret. Authentication can never succeed, but the missing-user case follows a similar message and computation shape to a wrong password. This reduces a remote attacker's ability to enumerate role names through obvious protocol differences.

The repository also contains compatibility modes. WebSocket connections may use PostgreSQL's cleartext password method when the connection mode allows it, relying on the surrounding protected transport, to save an extra round trip. Clients unable to send endpoint identity through SNI or startup options can use a legacy password payload containing both endpoint and password. These paths explain some apparently awkward code in `auth_quirks`; they should not be presented as the preferred protocol.

## Proxy to compute: a second PostgreSQL authentication

Successful proxy authentication does not turn the rest of the session into an unauthenticated pipe. The proxy opens a separate PostgreSQL connection to the selected compute and authenticates as the same role. `AuthInfo` in [`proxy/src/compute/mod.rs`](../proxy/src/compute/mod.rs) supplies SCRAM client/server keys to the PostgreSQL client implementation, allowing the second proof without plaintext credentials.

The proxy forwards only selected startup parameters by default: user, database, application name, replication mode, client encoding, and filtered options. An explicit compatibility flag permits broader forwarding. This filter is a security boundary because arbitrary PostgreSQL startup options can alter session or server behavior; endpoint-routing options also should not leak unchanged into compute.

During compute startup, the proxy forwards `ParameterStatus`, notices, errors, and `ReadyForQuery`. It does not reveal the compute's raw backend cancellation key. Instead, it generates a proxy cancellation key and retains a mapping to the compute address and original token. A later cancel connection returns to the stable proxy, which uses that mapping to send the corresponding cancellation request to the correct backend.

After `ReadyForQuery`, the proxy performs bidirectional PostgreSQL protocol copying. At that point SQL authorization—schema privileges, row-level security, role membership, and so forth—is enforced by PostgreSQL on compute. Proxy authentication does not replace database authorization.

Nor does either layer implement Harbor Bank's business authorization. Whether a caller may debit `acct-1001`, whether $250 exceeds a risk rule, how an idempotency key maps to `transfer-742`, and which audit records a regulator requires remain application and schema responsibilities. Neon protects and routes PostgreSQL state; it does not certify the semantic correctness of a funds-transfer workflow.

## Proxy to control plane: policy and lifecycle

The proxy calls control-plane HTTP endpoints to obtain role/access information and to wake compute. [`proxy/src/control_plane/client/cplane_proxy_v1.rs`](../proxy/src/control_plane/client/cplane_proxy_v1.rs) caches selected responses and invalidates a possibly expired role secret after password failure. Wake results have a separate cache and per-endpoint request collapse.

This interface is security-sensitive because it joins a public endpoint name to internal compute coordinates and password-verifier material. The code treats control-plane errors as structured categories rather than exposing arbitrary upstream detail to clients. Hosted deployments must protect this channel with their service authentication and transport policy; those surrounding production credentials and scheduler implementations are not all present in this repository.

The proxy is therefore a policy-enforcement point, but not the only one. It prevents unauthorized clients from consuming compute resources and reaching PostgreSQL. PostgreSQL still authenticates the proxy's onward session. Storage services separately authorize compute against tenant data.

## Compute to pageserver: pagestream over libpq

Compute's page service connection starts as a PostgreSQL/libpq connection. `pageserver_connect` in [`pgxn/neon/libpagestore.c`](../pgxn/neon/libpagestore.c) supplies `NEON_AUTH_TOKEN` as the libpq password when configured, then sends a command such as:

```text
pagestream_v3 <tenant-id> <timeline-id>
```

After negotiation, both sides enter COPYBOTH mode and exchange compact binary messages. The request types in [`pgxn/neon/pagestore_client.h`](../pgxn/neon/pagestore_client.h) cover relation existence, relation block count, database size, page-at-LSN, and SLRU segment reads. PostgreSQL framing supplies mature connection setup and COPY transport, but the payload is a Neon protocol rather than SQL.

Version 2 introduced separate `request_lsn` and `not_modified_since` values. Version 3 adds a request ID and echoes the request identity in responses. This is a defensive protocol improvement: a backend reconnect, PID reuse, delayed packet, or bookkeeping bug should produce a detectable mismatch rather than place a correct page in the wrong PostgreSQL buffer.

The pageserver's libpq listener in [`pageserver/src/page_service.rs`](../pageserver/src/page_service.rs) can run with `Trust` or `NeonJWT` authentication. With JWT enabled, it decodes the password token and checks that tenant-scoped claims match the tenant named by the pagestream or basebackup command. A pageserver-wide API token is a different, broader scope intended for management. Data-plane compute should receive a tenant-scoped token.

Notice that authorization and version correctness are independent. A valid tenant token permits access to tenant data; it does not make an arbitrary `not_modified_since` claim true. The page service separately validates LSN ordering and GC constraints.

## Compute to safekeepers: WAL and consensus

The walproposer also uses libpq to establish connections, taking `NEON_AUTH_TOKEN` as its password in [`pgxn/neon/walproposer_pg.c`](../pgxn/neon/walproposer_pg.c). Above that connection it speaks a custom protocol defined around the structures in [`pgxn/neon/walproposer.h`](../pgxn/neon/walproposer.h): greetings, term and vote information, proposer election, append requests, acknowledgments, commit positions, pageserver feedback, and membership generations.

This is not the PostgreSQL client query protocol and not ordinary primary-to-standby replication, even though it reuses libpq connection machinery. Its purpose is to agree on an authoritative WAL suffix and synchronously persist new records on a quorum.

Safekeeper listeners can require tenant tokens for compute traffic. A tenant claim is checked against the tenant/timeline selected in the command. Broader `SafekeeperData` tokens exist for components that need server-wide data access, notably pageservers in the current design. [`safekeeper/src/auth.rs`](../safekeeper/src/auth.rs) and [`safekeeper/src/wal_service.rs`](../safekeeper/src/wal_service.rs) make this scope distinction explicit.

Pageserver-to-safekeeper traffic uses PostgreSQL physical-replication framing. In the current ingestion path, replication messages can carry safekeeper-produced interpreted WAL batches rather than making the pageserver decode every raw record itself. The stream may continue after compute has stopped, because pageserver must finish ingesting retained WAL independently. Consequently, pageserver cannot borrow a short-lived socket credential from a running compute; it has its own configured storage credential.

## HTTP control surfaces

The data protocols are complemented by administrative HTTP APIs. Compute_ctl exposes external and internal listeners. Controllers use operations such as configuration, status, and termination; the Neon extension or local helpers use internal operations such as extension support. Separating listener roles permits network policy to restrict internal endpoints.

[`compute_tools/src/http/middleware/authorize.rs`](../compute_tools/src/http/middleware/authorize.rs) validates bearer JWTs against a configured JWK set. Non-admin claims must match the target compute ID; admin claims require the compute API audience. One deployment mode explicitly relies on trusted network policy and bypasses this middleware, another reminder that code-supported modes are not all equivalent security postures.

Pageservers and safekeepers likewise have tenant-specific and server-wide management operations. Shared claim definitions in [`libs/utils/src/auth.rs`](../libs/utils/src/auth.rs) distinguish `Tenant`, `PageServerApi`, `SafekeeperData`, `Admin`, infrastructure, controller-peer, and other scopes. Handler-level permission checks must still bind a broad protocol command to the concrete tenant supplied in its path or message.

Tokens are commonly passed as HTTP bearer values or as libpq passwords. They should never be logged. Compute_ctl passes the storage token through the `NEON_AUTH_TOKEN` environment variable to PostgreSQL so normal generated configuration need not contain the credential. Local development and many tests disable authentication for convenience; that is a test topology, not evidence that production connections need no authorization.

## WAL redo is isolated from the pageserver

Page reconstruction sometimes needs PostgreSQL's own C redo routines. Reimplementing every access method's WAL semantics in Rust would be a large, error-prone, continuously moving project. Running arbitrary redo logic inside the main multi-tenant pageserver process would create a different risk: a malformed record or memory-safety bug could damage the storage service.

Neon uses the patched PostgreSQL binary in a special `--wal-redo` mode. [`pageserver/src/walredo/process.rs`](../pageserver/src/walredo/process.rs) launches a child process, sends it the base page and selected records, and expects the reconstructed image back. The child enters a Linux seccomp sandbox before processing requests. Timeouts and process supervision let the pageserver kill and replace a stuck or failed redo worker.

This boundary reduces blast radius; it does not prove WAL is benign or make every storage operation memory-safe. Validation, protocol framing, tenant authorization, process isolation, and timeouts are layered defenses serving different failure classes.

## Reading the protocol map operationally

When a balance query or reconnect after failover fails before `ReadyForQuery`, the stage narrows the diagnosis. A public TLS or SCRAM error belongs at the client/proxy edge. A wake timeout belongs to proxy/control-plane lifecycle. An onward SCRAM error can indicate a stale compute mapping. A pageserver JWT mismatch means compute has the wrong storage identity. A GetPage wait usually means WAL ingestion or LSN retention, not password failure. A commit stalled on safekeeper quorum is distinct again.

The architecture does not rely on one giant trusted channel. It composes narrowly purposed connections, each with its own identifiers and progress rules. That modularity makes serverless replacement and storage sharing possible, but it also means observability must preserve correlation—endpoint, tenant, timeline, shard, LSN, and session—without ever recording credentials.

Chapter 17 uses these boundaries to reason systematically about component failures and the consistency guarantees that survive them.

## Further reading

The PostgreSQL manuals describe the [frontend/backend protocol](https://www.postgresql.org/docs/17/protocol.html), [SCRAM authentication](https://www.postgresql.org/docs/17/sasl-authentication.html), and [channel binding](https://www.postgresql.org/docs/17/libpq-connect.html#LIBPQ-CONNECT-CHANNEL-BINDING). For JWT deployment guidance, see [RFC 8725: JSON Web Token Best Current Practices](https://www.rfc-editor.org/rfc/rfc8725).

## Source trail

Public session setup is in [`proxy/src/proxy/mod.rs`](../proxy/src/proxy/mod.rs); SCRAM handling is in [`proxy/src/auth/flow.rs`](../proxy/src/auth/flow.rs) and [`proxy/src/auth/backend/classic.rs`](../proxy/src/auth/backend/classic.rs); onward compute authentication is in [`proxy/src/compute/mod.rs`](../proxy/src/compute/mod.rs). Pagestream connection and messages are in [`pgxn/neon/libpagestore.c`](../pgxn/neon/libpagestore.c), [`pgxn/neon/pagestore_client.h`](../pgxn/neon/pagestore_client.h), and [`pageserver/src/page_service.rs`](../pageserver/src/page_service.rs). Storage JWT scopes are defined in [`libs/utils/src/auth.rs`](../libs/utils/src/auth.rs), with pageserver checks in [`pageserver/src/auth.rs`](../pageserver/src/auth.rs) and safekeeper checks in [`safekeeper/src/auth.rs`](../safekeeper/src/auth.rs). Compute HTTP JWT validation is in [`compute_tools/src/http/middleware/authorize.rs`](../compute_tools/src/http/middleware/authorize.rs), and redo isolation is in [`pageserver/src/walredo/process.rs`](../pageserver/src/walredo/process.rs).

Next: [Chapter 17 — Failure, Recovery, and Consistency](17-failure-recovery-and-consistency.md).
