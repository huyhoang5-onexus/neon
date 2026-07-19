# 20. Running Your Own Neon Cluster

The local binaries can run a real database service, but `cargo neon start` is not a production installer. It creates a single-host environment that trades durability and isolation for convenience. The [`docker-compose`](../docker-compose) README is more explicit: the example tests images and is not a usable deployment.

A self-hosted Neon cluster is an engineering project around the components in this repository. You must supply service discovery, scheduling, compute lifecycle, secrets, certificates, failure-domain placement, backups, upgrades, and a compute-notification endpoint. Neon's hosted control plane is private service infrastructure and is not present here. The open-source storage controller manages pageserver and safekeeper placement; it does not create VMs, implement the hosted API, manage customer accounts, or wake computes for the proxy.

This chapter gives an actionable reference architecture and deployment sequence. It is not a vendor-supported production recipe, and the deployment commands below were not executed in this workspace. They are pinned to source commit `8f60b04da47ffefe0e52bda2440134b42874eb75`; treat a later checkout as a new software release whose flags, payloads, and migrations must be revalidated. Build a staging cluster, run failure tests, and make every durability assumption observable before accepting production data.

## Begin with two different targets

For learning and code validation, use Chapter 19's `cargo neon` environment. It generates identities and keys, starts a vanilla PostgreSQL database for the storage controller, uses local remote-storage directories, and can reconfigure computes directly. A one-safekeeper, no-sync lab is appropriate when the expected consequence of failure is “recreate the lab.”

For production, write down the service contract before selecting an orchestrator. The cluster must preserve acknowledged WAL through the chosen failure set, preserve pageserver remote state when local disks disappear, fence stale pageserver attachments with a durable generation history, and update computes whenever shard or safekeeper placement changes. Kubernetes, systemd, Nomad, or a bespoke platform can implement that contract; none makes it true automatically.

## A minimum serious topology

A credible single-region starting point names three independent AWS-like availability zones: `az-a`, `az-b`, and `az-c`. Put exactly one member of each three-safekeeper timeline in each zone. Every safekeeper has a distinct node ID, stable advertised address, and durable local SSD; two acknowledgements form a majority. The declared failure contract is that loss of any one zone neither loses a commit already acknowledged by the three-member quorum nor prevents the two surviving members from accepting new writes. The cluster is degraded after that loss and must not tolerate a second member failure until redundancy is restored.

Place pageserver capacity in all three zones, backed by one regional durable object-storage namespace. For each tenant, put its attached location and warm secondary in different zones; a third-zone pool gives the controller somewhere to evacuate and rebalance after failure. A pageserver local SSD is stateful working storage, not a disposable HTTP cache: it holds tenant configuration, resident layers, incoming layers, compaction work, and downloaded remote layers. Its data can be reconstructed only through the pageserver/controller recovery protocol and only when the authoritative remote index and layers are complete. Tenant creation defaults to `Attached(0)`, so explicitly request `Attached(1)` and verify the secondary has downloaded data. Reserve enough free disk, memory, CPU, network, and object-store request capacity in the surviving two zones to absorb a full-zone evacuation while foreground traffic continues.

Run one active storage-broker process behind a stable internal name. Its subscription registry and broadcast channels are process-local, and the implementation has no replication protocol. Ordinary round-robin load balancing across independent broker processes can split publishers from subscribers, so it is unsafe. Availability comes from restarting or failing over that one logical endpoint and relying on publishers and subscribers to reconnect and republish. The broker is not a database and should never be treated as the authority for timeline membership.

Run the storage controller against an external, highly available PostgreSQL database. The repository documentation estimates modest steady resource needs—often around one CPU, 1 GiB of memory, and less than a gigabyte of data—but its safety importance is disproportionate to its size. Use durable storage, synchronous or otherwise well-understood database HA, point-in-time backups, and tested restores. The database serializes generation changes, but it is not by itself a complete leader-election or fencing system.

At this revision, starting a second controller with `--start-as-candidate` is an active handoff: the candidate asks the recorded leader to step down, then tries to become leader. The old, successfully stepped-down instance can proxy ordinary requests to the new leader. This is not an idle standby that automatically and safely promotes after every failure; source comments explicitly describe a possible dual-leader case when the old leader cannot be contacted. Begin with one controller. Add the two-instance handoff only with a maximum of two instances, `--address-for-peers`, a `--peer-jwt-token`, health-based routing, and external fencing that can prove the previous leader cannot continue acting.

Make the services surrounding storage obey the same one-zone-loss contract. The controller PostgreSQL service, compute hook, compute scheduler, proxy/routing tier, certificate and secret access, and monitoring path must span zones or have a tested failover into a surviving zone. The broker remains one logical active endpoint: place a pre-provisioned passive replacement in another zone and move the stable name only after fencing the old active process. The regional object store must remain reachable from all three zones. Neon storage does not restart a compute or redirect an application connection by itself; after an AZ loss, the external scheduler/control plane must launch replacement computes from current controller state, and the proxy or application routing layer must send connections to them.

Computes are a fleet, not a fixed member of the storage quorum. Each compute runs patched PostgreSQL plus `compute_ctl`, receives a compute specification, connects to the assigned safekeepers and pageserver shards, and rebuilds `PGDATA` from a pageserver base backup on start. Your scheduler must create, stop, restart, and identify computes and must retain no irreplaceable database state on their disks.

A proxy is optional if applications connect directly to known computes. It becomes necessary for hosted-style endpoint routing, connection authentication, WebSockets, SQL over HTTP, and wake-on-connect. The proxy's control-plane client expects a service that resolves endpoints and starts sleeping computes. This repository does not supply that production service.

## Size from flows, not tenant bytes alone

Begin pageserver sizing with four measurements: peak GetPage rate and bandwidth, hot resident layer bytes, WAL ingest rate, and compaction/upload amplification. Add space for a full compaction rewrite and downloads during migration. Reserve CPU and object-store bandwidth for a cold attach while foreground tenants remain live. If a tenant can consume the node's local disk or I/O budget by itself, shard it before it becomes an emergency.

Safekeeper capacity follows retained WAL, not logical database size. Estimate peak WAL bytes per second multiplied by the longest credible pageserver/object-store outage, then add recovery and operational margin. Alert well before the configured disk limit. Three nodes need not be identical forever, but the quorum's slowest durable fsync and network path influences commit latency.

Object-store request rate matters as much as byte capacity. Layer uploads, index barriers, cold reads, secondary downloads, deletes, WAL backup, and scrubbing share quotas. Use separate prefixes or buckets for pageserver data and safekeeper WAL backup, and give every cluster a unique, immutable prefix. Use restrictive credentials, lifecycle rules that do not delete live objects, and provider-side durability or cross-region replication appropriate to your recovery objective.

Controller and broker sizing is usually secondary to correctness. Compute capacity depends on PostgreSQL workload and local file-cache goals. Preserve cluster-wide headroom: a design running every pageserver at 90 percent disk and I/O has no place to move a failed node's tenants.

## Establish identities, names, and trust

Allocate stable numeric node IDs and DNS names before starting storage processes. Never let two live processes share an ID. A pageserver work directory needs `identity.toml`, `pageserver.toml`, and, when automatic registration is used, `metadata.json`. The identity file is the local source of truth for node ID. The metadata file advertises the page-service and management addresses used in the startup `re-attach` call; they must be reachable from computes and the storage controller respectively.

For this revision, an automatically registering pageserver must provide an availability zone either as `availability_zone_id` in metadata or as `availability_zone` in `pageserver.toml`; startup panics if neither exists. When the controller uses HTTPS for pageserver management, metadata must also advertise `https_port`. A complete example is:

```json
{
  "host": "pageserver-1.storage.internal",
  "port": 64000,
  "grpc_host": null,
  "grpc_port": null,
  "http_host": "pageserver-1.storage.internal",
  "http_port": 9898,
  "https_port": 9899,
  "availability_zone_id": "az-a"
}
```

Omitting `metadata.json` is legal only when deployment automation explicitly registers the node through the controller API. The pageserver configuration must include its page-service and management listeners, PostgreSQL distribution path, broker endpoint, remote-storage backend, and the storage-controller upcall prefix. The `control_plane_api` value ends in `/upcall/v1/`; pair it with a JWT whose scope is `GenerationsApi`. Generate configuration from a typed template and validate the rendered file against the exact deployed binary, because unknown fields may be ignored for rolling compatibility.

Safekeepers need distinct IDs, listen and advertised WAL addresses, management endpoints, the broker endpoint, durable data directories, and remote WAL-backup configuration. A generic safekeeper does not auto-register with this storage controller. Infrastructure automation must `POST /control/v1/safekeeper/:id`, then set the scheduling policy to `Active`. A newly inserted record begins as `Activating` and is not eligible for placement. Start the controller with both `--timelines-onto-safekeepers` and `--timeline-safekeeper-count=3`; the first flag defaults to false at this revision. Configure timeline membership through the controller rather than teaching each compute an arbitrary list.

Use verified TLS on every trust-boundary interface whose client supports it: client to proxy/compute, compute to pageserver, controller to storage nodes and its PostgreSQL database, controller to the compute hook, peer/controller traffic, broker traffic, and object storage. Enabling `enable_tls_page_service_api` on a pageserver or `--enable-tls-wal-service-api` on a safekeeper allows TLS negotiation but does not force the client to choose it. Require certificate verification in client settings and enforce the encrypted path with listener binding and network policy. Bind unavoidable plaintext management listeners to loopback or a private operator interface. The broker has TLS support but no JWT authentication, so isolate it on a storage-only network even when HTTPS is enabled.

There is an important revision-specific exception. The PostgreSQL walproposer can receive libpq TLS options through `neon.safekeeper_conninfo_options`, but the `compute_ctl` safekeeper-synchronization path in [`compute_tools/src/sync_sk.rs`](../compute_tools/src/sync_sk.rs) connects with `tokio_postgres::NoTls`. The safekeeper flag only permits TLS; it cannot reject the plaintext startup connection without breaking that path. Therefore this unmodified checkout cannot honestly promise verified end-to-end TLS for all compute-to-safekeeper traffic. Put that traffic on a private, tightly filtered network with infrastructure encryption or a mutually authenticated tunnel, or patch and test the synchronization client before treating compute-to-safekeeper TLS as a production control. The staging gate below must test whichever compensating control you choose.

Neon uses Ed25519-signed JWTs for many internal PostgreSQL and HTTP connections. Keep the signing private key in an issuer or secret-management service; components that only validate tokens receive public keys. Give computes tenant-scoped credentials, and reserve pageserver-wide, safekeeper-wide, generation, infrastructure, admin, and controller-peer scopes for their intended services. The authentication document notes limitations in rotation and scope separation. Design and test staged rotation, and keep tokens out of command-line process listings and logs where a file, environment-secret, or secret-manager mechanism is available.

Strictness is component-specific. The storage controller starts in strict mode unless `--dev` is passed and requires its incoming public key plus outgoing pageserver, safekeeper, and compute-hook tokens. Pageserver HTTP, PostgreSQL, and gRPC authentication default to `Trust`; set all applicable auth types to `NeonJWT` and provide `auth_validation_public_key_path`. Safekeeper authentication is enabled only when `--pg-auth-public-key-path`, `--pg-tenant-only-auth-public-key-path` for that optional listener, and `--http-auth-public-key-path` are supplied. In this checkout, the safekeeper's `--dev` flag is not a reliable inverse production-mode control, so omission of a key still disables that authentication path. The broker has no JWT layer. There is no cluster-wide “production mode” that repairs these omissions.

The remaining token directions matter. Pageserver uses `control_plane_api_token` for controller upcalls and reads `NEON_AUTH_TOKEN` for its safekeeper connection. Safekeeper reads `--auth-token-path` when it authenticates to a peer. The controller's `PUBLIC_KEY` environment value is PEM content, not a filename; `PAGESERVER_JWT_TOKEN`, `SAFEKEEPER_JWT_TOKEN`, `CONTROL_PLANE_JWT_TOKEN`, and, for handoff, `PEER_JWT_TOKEN` authenticate its outgoing calls. Compute receives a tenant-scoped storage token in `ComputeConfig`. Test both the permitted call and a deliberately wrong tenant or scope before declaring an interface protected.

Management, metrics, profile, and debug endpoints belong on private operator networks. Network policy is part of authentication, especially for endpoints that are deliberately unauthenticated for diagnostics.

## Provide the missing compute hook

The storage controller changes shard placement independently of computes. Configure its `--control-plane-url` to a service you implement; the controller appends `/notify-attach` and `/notify-safekeepers` and sends `PUT` requests. That service must persist desired placement, map node IDs through authoritative infrastructure inventory, update every affected running compute, and ensure newly started computes receive the same desired state.

At the pinned revision, the current source is more precise than the prose in `docs/storage_controller.md`. A pageserver notification has this shape:

```json
{
  "tenant_id": "1f359dd625e519a1a4e8d7509690f6fc",
  "preferred_az": "az-a",
  "stripe_size": 2048,
  "shards": [
    {"node_id": 344, "shard_number": 0},
    {"node_id": 722, "shard_number": 1}
  ]
}
```

Sort shards by `shard_number`, construct the pageserver connection information, and set the stripe size when it is present. `notify-attach` carries no generation, so a receiver cannot honestly reject a request by a generation that was never sent. Serialize and idempotently persist the latest desired tenant mapping, then use the compute configuration API or reload the corresponding PostgreSQL settings.

A safekeeper notification does carry a membership generation:

```json
{
  "tenant_id": "1f359dd625e519a1a4e8d7509690f6fc",
  "timeline_id": "2f359dd625e519a1a4e8d7509690f6fc",
  "generation": 7,
  "safekeepers": [
    {"id": 1, "hostname": "safekeeper-1.storage.internal"},
    {"id": 2, "hostname": null},
    {"id": 3, "hostname": "safekeeper-3.storage.internal"}
  ]
}
```

The hostname is optional and exists for debugging; resolve each ID through inventory. Persist and apply only a generation newer than the stored one, make replay of the same generation idempotent, and reject an older generation. Return a 2xx response only after all currently running computes are updated. Return HTTP 423 when the desired configuration has been durably stored but cannot yet be applied to a running compute; the controller records “persisted, not applied,” treats the tenant as busy, and retries. Other failures must be non-2xx and retriable as appropriate. Expose notification age, last persisted value, last applied value, and retry failures.

This hook is the line between “storage components are running” and “computes follow storage failover.” Do not open production until you have moved a live tenant between pageservers and proved that existing and newly started computes switched correctly.

## Bring the cluster up in dependency order

First create and test the external foundations: controller PostgreSQL, object-storage buckets or containers, the compute-hook service, DNS, certificates, JWT keys and tokens, durable volumes, time synchronization, and monitoring. Verify object PUT/read/delete behavior and database backup/restore in an isolated namespace.

Start the single logical broker at its stable endpoint. Start the storage controller next and wait for `/ready` and `/live`; a pageserver calls `re-attach` during startup and otherwise retries the unavailable controller forever. Starting the controller first avoids turning that retry loop into the deployment mechanism.

Start safekeepers one by one and confirm unique identity, durable filesystem, WAL API reachability, management status, metrics, broker publication, and remote backup credentials. Register each one through the controller, explicitly move it from `Activating` to `Active`, and wait until all three describe as active. Do not create writable timelines before this gate.

Start pageservers only after the controller is ready, with authoritative remote storage and controller upcalls enabled. Avoid `control_plane_emergency_mode`, `no_sync`, and trust authentication outside an explicitly isolated recovery exercise. Confirm each pageserver auto-registers, reports ready, appears in the controller with the intended availability zone and HTTPS port, and has enough local space. Do not infer mirroring merely because two nodes are listed.

Create a test tenant and timeline through the controller-facing virtual-pageserver API, not by bypassing it on one pageserver. Request `Attached(1)`, verify one attached and one secondary location, trigger and observe the secondary download, and verify that timeline creation returned three safekeepers plus a membership generation. Only then start `compute_ctl` with a generated specification, allow it to synchronize safekeepers and fetch a base backup, and run a write/read/restart test. Add the proxy after direct compute connectivity is sound.

The next section makes that sequence concrete for staging. It deliberately stops short of pretending that process commands are a production scheduler. Use `--help`, typed configuration source, OpenAPI specs, and `neon_local`'s generated files from the exact revision to render supervised services in your deployment system.

## A revision-pinned staging skeleton

Everything in this section is a template for commit `8f60b04da47ffefe0e52bda2440134b42874eb75`, not a transcript of commands run in this workspace. Values such as `REPLACE_*`, DNS names, paths, ports, bucket names, JWTs, JWKs, and certificate files are placeholders. Do not run a block literally, do not put real secrets into source control, and do not infer that these foreground commands replace a supervisor, scheduler, firewall, secret manager, or backup system. The purpose is to make each service contract visible enough to turn into systemd units or orchestrator manifests.

Begin from a clean checkout and make the revision itself a deployment input. The full Make build is important because a compute needs the patched PostgreSQL distribution, not just Rust binaries:

```bash
test "$(git rev-parse HEAD)" = "8f60b04da47ffefe0e52bda2440134b42874eb75"
git submodule update --init --recursive
BUILD_TYPE=release make -j"$(nproc)"
git submodule status
target/release/storage_broker --version
target/release/storage_controller --version
target/release/safekeeper --version
target/release/pageserver --version
target/release/compute_ctl --help
```

Record the command output with the release. The expected artifacts include the Rust binaries under `target/release` and patched PostgreSQL under `pg_install/v17` for the PostgreSQL 17 example below. A build succeeding at another commit does not validate this recipe.

Before starting a Neon process, provision an external controller database, an object-store namespace, and the compute-hook service described above. Use a controller connection string that verifies the database server certificate. Give this staging cluster unique prefixes such as `staging-a/pageserver` and `staging-a/safekeeper-wal`; never reuse a production prefix for a trial deployment. Test object PUT, GET, list, and delete only under a disposable probe prefix, then remove that probe without touching either Neon prefix.

Place the controller database, compute hook, scheduler, and proxy/routing tier across at least two of `az-a`, `az-b`, and `az-c`, or configure a tested failover into a surviving zone. The command examples use one address for each logical service; those names must resolve to the healthy zonal instance after a failure. Use a regional object-store endpoint reachable from every zone.

### Start the one logical broker

Run one active broker behind `broker.storage.internal`. A TLS-only externally reachable listener can be shaped like this:

```bash
target/release/storage_broker \
  --listen-https-addr 0.0.0.0:50051 \
  --ssl-key-file /etc/neon/tls/broker.key \
  --ssl-cert-file /etc/neon/tls/broker.crt
```

The first gate is deliberately small:

```bash
curl --fail --silent --show-error \
  --cacert /etc/neon/tls/ca.crt \
  https://broker.storage.internal:50051/status
```

If an orchestrator replaces this process, keep the DNS name stable and verify that publishers and subscribers reconnect. Do not place two independent active brokers behind a round-robin service.

For the one-zone-loss target, keep a passive broker deployment in another AZ with no traffic. If the active broker's zone fails, fence it, start or promote exactly one replacement, move the stable endpoint, and verify republishing. “Passive” describes deployment readiness, not replicated broker memory; the replacement starts empty.

### Start one strict storage controller

At this revision the controller accepts secrets from environment variables. `PUBLIC_KEY` contains PEM text, whereas the token variables contain signed JWT strings. The labels below name the intended privileges; the literal token claims must follow [`docs/authentication.md`](../docs/authentication.md).

```bash
export DATABASE_URL='postgresql://REPLACE_USER:REPLACE_PASSWORD@controller-db.internal/storage_controller?sslmode=verify-full&sslrootcert=/etc/neon/tls/ca.crt'
export PUBLIC_KEY='REPLACE_WITH_ED25519_PUBLIC_KEY_PEM_CONTENTS'
export PAGESERVER_JWT_TOKEN='REPLACE_WITH_PAGESERVER_API_JWT'
export SAFEKEEPER_JWT_TOKEN='REPLACE_WITH_SAFEKEEPER_DATA_JWT'
export CONTROL_PLANE_JWT_TOKEN='REPLACE_WITH_COMPUTE_HOOK_JWT'

target/release/storage_controller \
  --listen-https 0.0.0.0:1234 \
  --ssl-key-file /etc/neon/tls/controller.key \
  --ssl-cert-file /etc/neon/tls/controller.crt \
  --ssl-ca-file /etc/neon/tls/ca.crt \
  --control-plane-url https://compute-hook.internal/neon-storage \
  --use-https-pageserver-api \
  --use-https-safekeeper-api \
  --timelines-onto-safekeepers \
  --timeline-safekeeper-count 3
```

The binary applies its database migrations at startup. Do not pass `--dev`. Wait for all three controller probes; `/status` says the HTTP process responds, `/ready` says startup work completed, and `/live` additionally requires the instance to be leader:

```bash
curl --fail --cacert /etc/neon/tls/ca.crt https://controller.storage.internal:1234/status
curl --fail --cacert /etc/neon/tls/ca.crt https://controller.storage.internal:1234/ready
curl --fail --cacert /etc/neon/tls/ca.crt https://controller.storage.internal:1234/live
```

For a later controlled two-instance handoff, both instances need the same durable database, incoming public key, and a `PEER_JWT_TOKEN`. Give each its own `--address-for-peers=https://controller-N.storage.internal:1234`; start the replacement with `--start-as-candidate`. Doing so asks the old leader to step down immediately. Attempt this only behind external fencing and health-based routing, and test the unreachable-old-leader case before calling it high availability.

### Start and register three safekeepers

Provision three durable directories on three failure domains. On the first host, the process shape is:

```bash
target/release/safekeeper \
  --datadir /var/lib/neon/safekeeper \
  --id 1 \
  --availability-zone az-a \
  --listen-pg 0.0.0.0:5454 \
  --advertise-pg safekeeper-1.storage.internal:5454 \
  --listen-http 127.0.0.1:7676 \
  --listen-https 0.0.0.0:7677 \
  --broker-endpoint https://broker.storage.internal:50051 \
  --remote-storage '{bucket_name="REPLACE_BUCKET",bucket_region="REPLACE_REGION",prefix_in_bucket="staging-a/safekeeper-wal"}' \
  --pg-auth-public-key-path /etc/neon/auth_public_key.pem \
  --http-auth-public-key-path /etc/neon/auth_public_key.pem \
  --auth-token-path /run/secrets/safekeeper_peer_jwt \
  --enable-tls-wal-service-api \
  --use-https-safekeeper-api \
  --ssl-key-file /etc/neon/tls/safekeeper.key \
  --ssl-cert-file /etc/neon/tls/safekeeper.crt \
  --ssl-ca-file /etc/neon/tls/ca.crt
```

Repeat with IDs 2 and 3, distinct DNS names, and `az-b` and `az-c`. Do not pass `--no-sync`, and do not assume `--dev` performs missing production validation. Object-store credentials should arrive through the provider's workload identity or a secret mechanism supported by its SDK. The WAL TLS flag permits negotiation but does not exclude plaintext by itself, so firewall the WAL listener and require certificate verification in compute/pageserver client configuration.

Check each management endpoint with a valid safekeeper-wide token:

```bash
curl --fail --cacert /etc/neon/tls/ca.crt \
  -H 'Authorization: Bearer REPLACE_WITH_SAFEKEEPER_DATA_JWT' \
  https://safekeeper-1.storage.internal:7677/v1/status
```

Next register each process with the already-live controller. The upsert requires an `Infra` token and the policy change requires an `Admin` token. `version: 1` is the source-defined “newly created” value; replace it with your immutable release number once the build pipeline assigns one.

```bash
curl --fail --request POST \
  --cacert /etc/neon/tls/ca.crt \
  -H 'Authorization: Bearer REPLACE_WITH_INFRA_JWT' \
  -H 'Content-Type: application/json' \
  --data '{"id":1,"region_id":"staging-a","version":1,"host":"safekeeper-1.storage.internal","port":5454,"http_port":7676,"https_port":7677,"availability_zone_id":"az-a"}' \
  https://controller.storage.internal:1234/control/v1/safekeeper/1

curl --fail --request POST \
  --cacert /etc/neon/tls/ca.crt \
  -H 'Authorization: Bearer REPLACE_WITH_ADMIN_JWT' \
  -H 'Content-Type: application/json' \
  --data '{"scheduling_policy":"Active"}' \
  https://controller.storage.internal:1234/control/v1/safekeeper/1/scheduling_policy
```

Repeat both requests for IDs 2 and 3. Then fetch `/control/v1/safekeeper` with an infrastructure token and inspect the response: all three records must have distinct IDs and zones, the intended WAL and HTTPS ports, and `scheduling_policy: "Active"`. A successful process health check without this controller state is not enough.

### Render and start three pageservers

On pageserver 1, create a root-owned, service-readable configuration directory and a durable work directory. `identity.toml` contains exactly the stable node identity:

```toml
id = 1
```

The following `pageserver.toml` is an S3-shaped skeleton. Replace every path, credential source, bucket coordinate, and token; use the remote-storage variant appropriate to your provider if it is not S3:

```toml
listen_pg_addr = "0.0.0.0:64000"
listen_http_addr = "127.0.0.1:9898"
listen_https_addr = "0.0.0.0:9899"
availability_zone = "az-a"
pg_distrib_dir = "/opt/neon/pg_install"

http_auth_type = "NeonJWT"
pg_auth_type = "NeonJWT"
grpc_auth_type = "NeonJWT"
auth_validation_public_key_path = "/etc/neon/auth_public_key.pem"

broker_endpoint = "https://broker.storage.internal:50051"
remote_storage = { bucket_name = "REPLACE_BUCKET", bucket_region = "REPLACE_REGION", prefix_in_bucket = "staging-a/pageserver" }

control_plane_api = "https://controller.storage.internal:1234/upcall/v1/"
control_plane_api_token = "REPLACE_WITH_GENERATIONS_API_JWT"

ssl_key_file = "/etc/neon/tls/pageserver.key"
ssl_cert_file = "/etc/neon/tls/pageserver.crt"
ssl_ca_file = "/etc/neon/tls/ca.crt"
enable_tls_page_service_api = true

no_sync = false
validate_wal_contiguity = true
```

Place the full metadata document shown earlier at `metadata.json`, using node 1, `pageserver-1.storage.internal`, ports 64000/9898/9899, and `az-a`. Put all three files in `/var/lib/neon/pageserver` for this example. Start the process with a safekeeper-wide token in its environment:

```bash
NEON_AUTH_TOKEN='REPLACE_WITH_SAFEKEEPER_DATA_JWT' \
  target/release/pageserver -D /var/lib/neon/pageserver
```

Repeat on separate hosts with node ID 2 at `pageserver-2.storage.internal` in `az-b` and node ID 3 at `pageserver-3.storage.internal` in `az-c`. Using the same listener port on different hosts is fine. Never clone an identity directory while the original node can still run.

The immediate gates are the two HTTPS status endpoints and the controller's node inventory:

```bash
curl --fail --cacert /etc/neon/tls/ca.crt \
  -H 'Authorization: Bearer REPLACE_WITH_PAGESERVER_API_JWT' \
  https://pageserver-1.storage.internal:9899/v1/status

curl --fail --cacert /etc/neon/tls/ca.crt \
  -H 'Authorization: Bearer REPLACE_WITH_INFRA_JWT' \
  https://controller.storage.internal:1234/control/v1/node
```

The controller response must contain all three node IDs, their distinct availability zones, and HTTPS ports. This proves registration, not tenant redundancy.

### Create one tenant, one timeline, and a real secondary

The controller exposes a shard-naive virtual-pageserver API. Use 32 hexadecimal characters for each ID; the `openssl` commands below generate 16 random bytes and are not secrets:

```bash
SC='https://controller.storage.internal:1234'
TENANT_ID="$(openssl rand -hex 16)"
TIMELINE_ID="$(openssl rand -hex 16)"

curl --fail --request POST \
  --cacert /etc/neon/tls/ca.crt \
  -H 'Authorization: Bearer REPLACE_WITH_PAGESERVER_API_JWT' \
  -H 'Content-Type: application/json' \
  --data "{\"new_tenant_id\":\"${TENANT_ID}\",\"placement_policy\":{\"Attached\":1}}" \
  "${SC}/v1/tenant"

curl --fail --request POST \
  --cacert /etc/neon/tls/ca.crt \
  -H 'Authorization: Bearer REPLACE_WITH_PAGESERVER_API_JWT' \
  -H 'Content-Type: application/json' \
  --data "{\"new_timeline_id\":\"${TIMELINE_ID}\",\"pg_version\":17}" \
  "${SC}/v1/tenant/${TENANT_ID}/timeline"
```

Preserve both responses. The tenant description at `/control/v1/tenant/${TENANT_ID}` must show one attached location and one secondary for every shard. Timeline creation must report three safekeeper IDs and a safekeeper generation. Ask the controller to make the secondary download observable; HTTP 200 means complete, while 202 means the caller should continue polling:

```bash
curl --fail --cacert /etc/neon/tls/ca.crt \
  -H 'Authorization: Bearer REPLACE_WITH_ADMIN_JWT' \
  "${SC}/control/v1/tenant/${TENANT_ID}"

curl --fail --request POST \
  --cacert /etc/neon/tls/ca.crt \
  -H 'Authorization: Bearer REPLACE_WITH_PAGESERVER_API_JWT' \
  "${SC}/v1/tenant/${TENANT_ID}/secondary/download?wait_ms=30000"
```

Do not move on merely because creation returned 201. Inspect pageserver metrics and the object-store prefix until the initial timeline's remote index and layers are present, and inspect safekeeper state until all three members agree on the membership generation.

### Generate `ComputeConfig` and start a compute

There is no hosted control plane in this repository to turn those API responses into a compute specification. Your scheduler must do it. The safest revision-matched reference is the `ComputeConfig` written by `control_plane/src/endpoint.rs`; a `cargo neon` endpoint from Chapter 19 also produces a generated `config.json` that can be inspected. Do not maintain an undocumented JSON shape by hand across upgrades.

For this unsharded example, a renderer starts from the following shape. Replace the IDs, pageserver chosen by the controller, safekeeper membership and generation returned by timeline creation, tenant-scoped storage JWT, real Ed25519 JWK, and TLS paths. The JWK values below are deliberately invalid placeholders:

```json
{
  "spec": {
    "format_version": 1.0,
    "operation_uuid": null,
    "features": ["tls_experimental"],
    "swap_size_bytes": null,
    "disk_quota_bytes": null,
    "disable_lfc_resizing": null,
    "cluster": {
      "cluster_id": null,
      "name": null,
      "state": null,
      "roles": [],
      "databases": [],
      "postgresql_conf": "shared_preload_libraries='neon'\nlisten_addresses='0.0.0.0'\nport=55432\nneon.safekeeper_conninfo_options='sslmode=verify-full sslrootcert=/etc/neon/tls/storage-ca.crt'\n",
      "settings": null
    },
    "delta_operations": null,
    "skip_pg_catalog_updates": false,
    "tenant_id": "REPLACE_TENANT_ID",
    "timeline_id": "REPLACE_TIMELINE_ID",
    "pageserver_connection_info": {
      "shard_count": 0,
      "stripe_size": null,
      "shards": {
        "0000": {
          "pageservers": [
            {
              "id": 1,
              "libpq_url": "postgresql://no_user@pageserver-1.storage.internal:64000?sslmode=verify-full&sslrootcert=/etc/neon/tls/storage-ca.crt",
              "grpc_url": null
            }
          ]
        }
      },
      "prefer_protocol": "libpq"
    },
    "pageserver_connstring": null,
    "shard_stripe_size": null,
    "project_id": null,
    "branch_id": null,
    "endpoint_id": "compute-staging-1",
    "safekeepers_generation": 1,
    "safekeeper_connstrings": [
      "safekeeper-1.storage.internal:5454",
      "safekeeper-2.storage.internal:5454",
      "safekeeper-3.storage.internal:5454"
    ],
    "mode": "Primary",
    "storage_auth_token": "REPLACE_WITH_TENANT_STORAGE_JWT",
    "remote_extensions": null,
    "pgbouncer_settings": null,
    "local_proxy_config": null,
    "reconfigure_concurrency": 1,
    "drop_subscriptions_before_start": false,
    "audit_log_level": "Disabled",
    "logs_export_host": null,
    "endpoint_storage_addr": null,
    "endpoint_storage_token": null,
    "autoprewarm": false,
    "offload_lfc_interval_seconds": null,
    "suspend_timeout_seconds": -1,
    "databricks_settings": null
  },
  "compute_ctl_config": {
    "jwks": {
      "keys": [
        {"kty":"OKP","crv":"Ed25519","kid":"REPLACE_KID","x":"REPLACE_PUBLIC_KEY"}
      ]
    },
    "tls": {
      "key_path": "/etc/neon/tls/compute.key",
      "cert_path": "/etc/neon/tls/compute.crt"
    }
  }
}
```

The `shared_preload_libraries='neon'` line is mandatory. The external scheduler or control plane supplies it; `compute_ctl` writes the supplied settings but does not universally add Neon on the caller's behalf. Without the preload, the patched PostgreSQL binary can start, but `_PG_init` does not install the remote storage manager, Local File Cache, or walproposer, so it is not a usable Neon compute.

At this revision, `tls_experimental` makes `compute_ctl` apply the supplied server certificate to PostgreSQL as well as protecting its own configured endpoint; the name is a warning to revalidate this mechanism on upgrade. Mount the separate storage CA file referenced by the pageserver URL and walproposer setting. The numeric `safekeepers_generation` above is a placeholder, not permission to assume generation 1. Prove with a rejected bad certificate that the pageserver and steady-state walproposer connections verify the intended server. Do not mistake that result for protection of the earlier `compute_ctl` safekeeper-synchronization connection: in this revision it remains `NoTls`. Prove network isolation or tunnel enforcement for that connection, or deploy a reviewed source fix that gives it a verifying TLS connector and then make plaintext unreachable.

With a rendered `/etc/neon/compute/config.json`, the revision's exact process interface is:

```bash
target/release/compute_ctl \
  --config /etc/neon/compute/config.json \
  --pgbin /opt/neon/pg_install/v17/bin/postgres \
  --pgdata /var/lib/neon/compute/compute-staging-1/pgdata \
  --connstr 'postgresql://cloud_admin@127.0.0.1:55432/postgres' \
  --compute-id compute-staging-1 \
  --external-http-port 3080 \
  --internal-http-port 3081
```

On a bare developer host, `compute_ctl --dev` skips VM-specific operations; it is not a substitute for storage authentication, TLS, or isolation, and a production VM image should not need it. The external status API requires a compute-control JWT accepted by the configured JWK set. A simpler end-to-end data gate is to connect directly to PostgreSQL, write a row, record its flush LSN, restart only the compute, and read the row again:

```sql
CREATE TABLE self_host_gate(id bigint PRIMARY KEY, note text);
INSERT INTO self_host_gate VALUES (1, 'survives compute restart');
SELECT pg_current_wal_flush_lsn();
```

The initial file is only a snapshot. The compute-hook service must persist the same desired pageserver and safekeeper fields and reconfigure running computes after placement changes. A scheduler that can start this one compute but cannot consume both notification streams has not completed the cluster.

### Do not pass the staging gate early

Before admitting non-test data, the broker, controller, all three safekeepers, all three pageservers, the compute hook, scheduler, proxy/routing tier, and the compute must have explicit health evidence. The controller must list three `Active` safekeepers and one pageserver in each zone. The tenant must show `Attached(1)` with attached and secondary locations in different zones, the secondary download must complete, the timeline must show a three-member safekeeper generation, and the regional object store must contain a published remote index. After a write, the pageserver ingest LSN must reach the compute's acknowledged flush LSN, required remote uploads and the index barrier must complete, and safekeeper `backup_lsn` must reach the policy's target before a shutdown or destructive test.

Then remove one safekeeper and prove writes retain quorum, restart the broker and prove publication resumes, migrate the attached tenant to its secondary and prove both an existing and a newly started compute receive the hook update, and rebuild a deliberately empty pageserver only through the controller-aware procedure below. Keep command output, metrics, logs, LSNs, and recovery times as the staging release record.

The decisive regional gate is a simulated total loss of `az-a`, not three unrelated process kills. Place the active broker, active controller process, a compute, and an attached pageserver in `az-a`, write and record an acknowledged LSN, then make every `az-a` service and route unavailable. The two surviving safekeepers must retain quorum; the controller database, hook, scheduler, and proxy must remain reachable; external fencing must start a replacement controller leader and exactly one passive-broker replacement at their stable endpoints; the tenant must promote or migrate to its downloaded secondary; and the scheduler must start a replacement compute from current controller state and route a fresh client to it. The recorded row must remain visible, new writes must succeed while degraded, and evacuation must not exhaust surviving pageserver or object-store capacity. Restore redundancy before testing loss of a second zone.

## Define lifecycle operations before launch

Tenant creation must be idempotent and pass through the storage controller. Compute start must select a committed LSN, obtain the current shard and safekeeper generation, generate tenant-scoped credentials, and fail closed if configuration is incomplete. Compute stop should terminate PostgreSQL cleanly but must not be required for database durability. Tenant deletion needs an explicit retention and recovery policy because remote deletion is asynchronous and generation-validated.

For pageserver maintenance, use the controller drain/fill APIs. A completed drain ends with the node scheduling policy `PauseForRestart`; wait for that exact state, stop the process, preserve its identity and data directory, restart it, verify registration and health, and then fill. Do not treat a merely running replacement as a completed drain. For safekeepers, maintain a quorum and use tested membership-change and copy procedures; never replace two members simultaneously in a three-node group. For controller maintenance, preserve database availability and use the fenced handoff described above. The broker process may restart independently, but verify that all publishers and subscribers return to the one logical endpoint.

An empty pageserver disk is a special recovery event. On startup the pageserver reports whether it found no tenant configurations, but the controller's `--handle-ps-local-disk-loss` feature flag defaults to false. Without that flag, an operator must not assume that starting the same node ID on a blank volume will make the controller forget its previously observed locations. Fence the old process first so the ID cannot exist twice. Prefer a controller drain and migration before planned storage replacement. To validate unplanned-loss recovery in staging, first preserve the LSN and remote-index evidence, restart or hand off the controller with the same strict command plus `--handle-ps-local-disk-loss`, confirm that flag in the deployment record, and only then attach a deliberately blank replacement volume to the fenced test-node identity. With the flag set, the controller clears observed locations for the empty node and reconciles the intended tenants so the pageserver can reconstruct state from authoritative remote layers and WAL. Preserve or deliberately recreate the same `identity.toml`, configuration, metadata, certificates, and generation-aware controller record; a blank filesystem alone is not a recovery plan.

Write the planned shutdown gate before the first shutdown. Quiesce new application writes, record each compute's final acknowledged or flush LSN, and terminate PostgreSQL cleanly. Wait until a safekeeper quorum has that WAL, each attached pageserver has ingested through the required LSN, all required layer uploads and the remote-index barrier have completed, and `backup_lsn` has reached the declared WAL-backup objective. Take and verify a controller-database backup while its generation history is still coherent. Only after those observations should operators stop computes, then pageservers, then safekeepers, then the controller and broker. Preserve every volume, object prefix, key, and database so restart remains a restart.

Decommissioning is a different, explicitly destructive workflow. First move or delete tenants through controller APIs and wait for asynchronous remote deletion according to retention policy. Remove safekeeper members one at a time while quorum is healthy, drain pageservers to `PauseForRestart`, and archive the controller database, deployment manifest, exact binaries, signing key, certificates, and object-store inventory. Never call deletion of the controller database, a cluster object prefix, or multiple safekeeper volumes “teardown” while recovery is still expected. Require a separately approved point-of-no-return record naming the exact cluster prefix and backups before erasing them.

## Upgrade as a compatibility exercise

Pin immutable build or image identifiers; never deploy `latest` to a stateful fleet. Record source commit, PostgreSQL submodule revisions, feature flags, remote-index version support, and migration version. Run mixed-version compatibility tests from [`test_runner/regress/test_compatibility.py`](../test_runner/regress/test_compatibility.py) before a rolling upgrade.

Canary one failure domain. Drain and upgrade pageservers sequentially. Upgrade one safekeeper at a time while two compatible members remain. Deploy storage-controller schema/application changes with a verified database backup and documented rollback boundary. Compute releases can move independently only within supported compute-to-storage protocols; retain old compute manifests while older instances run. A rollback is safe only if the old binary understands state written by the new one.

PostgreSQL minor updates include Neon's fork and extension patches, not merely a package replacement. [`docs/updating-postgres.md`](../docs/updating-postgres.md) describes the source/test process. Major-version changes should create new compatible compute artifacts and follow Neon-supported migration semantics rather than modifying a timeline's stored `pg_version`.

## Back up what cannot be regenerated

Durable remote object storage is the authoritative persistent copy of pageserver layers and indexes, not merely a backup of disposable local files. It can still be lost through credentials, lifecycle rules, operator deletion, provider failure, or a software bug. Enable provider durability, access logging, object versioning or replication where appropriate, and protect cluster-unique prefixes from policies that cannot distinguish live generation-suffixed objects. Run the storage scrubber first in reporting mode; deletion is intentionally a separate, guarded action.

Back up controller PostgreSQL frequently and test restore into an isolated control plane. Because it contains generation numbers, restoring it behind live storage nodes can resurrect stale authority. A disaster-recovery procedure must coordinate controller state with the remote-storage generation history and should be rehearsed end to end.

Configure safekeeper WAL backup and monitor `backup_lsn`. Its retention complements pageserver layers; it is not permission to ignore quorum disks. Back up the signing private key, CA and service private keys, deployment configuration, controller database, PostgreSQL submodule revisions, and exact binaries or immutable image digests; remote layers without the authority and software needed to interpret them are not a complete recovery set. For portable user-level recovery, schedule PostgreSQL logical dumps or application exports as an independent layer. Test recovery from object storage plus WAL and test recovery of the controller database; a successful backup job is weaker evidence than a successful restore.

## Monitor readiness for failure

Before accepting production traffic, dashboard the LSN telescope from Chapter 18, safekeeper quorum and disk, WAL backup lag, pageserver resident and remote sizes, upload/index progress, on-demand downloads, compaction debt, deletion queues, controller reconcile age, node heartbeats, compute-hook retries, object-store errors, and controller database health. Alert on lost redundancy before lost service.

Run quarterly failure games in staging: kill a compute during commits, remove one safekeeper, restart the broker, block object storage temporarily, perform a fenced controller handoff, and migrate a tenant while reading and writing. Exercise an empty pageserver volume only after `--handle-ps-local-disk-loss` and the remote-state gates have been configured and observed. Measure recovery time and retained-WAL growth. Never begin with destructive chaos in production.

## What this repository does not provide

It does not provide Neon's hosted account/project API, production compute scheduler, wake-compute service, billing pipeline, global proxy configuration, certificate authority, secret rotation service, infrastructure manifests, autoscaler, or a supportable one-command installer. The included Docker Compose file omits the storage controller and says it is for image tests. The local control plane is a developer tool.

Self-hosting is therefore most appropriate for teams prepared to own a distributed storage service and contribute fixes upstream. If the goal is simply elastic PostgreSQL, operating these internals may cost more than it saves. That is not a defect in the open-source components; it is the boundary between a storage engine and a complete managed product.

## Deployment gate

**Validation status: design and source validated; deployment not run here.** Before production, require evidence that the complete `az-a` failure gate preserves acknowledged rows and resumes routed writes from surviving zones, a three-safekeeper quorum survives one member loss, remote pageserver state restores onto an empty node, controller PostgreSQL restores without generation regression, compute hooks converge after retries, TLS and JWT checks reject unauthorized traffic on every supported interface, the compute-to-safekeeper `NoTls` exception is contained by tested network or tunnel controls (or removed by a reviewed patch), planned shutdown reaches every LSN barrier, rolling upgrades preserve compatibility, and monitoring detects every induced failure. Keep the command output and recovery timings with the release record.

## Source trail

Start with [`docs/storage_controller.md`](../docs/storage_controller.md), especially its deployment sections, while treating the revision's [`storage_controller/src/compute_hook.rs`](../storage_controller/src/compute_hook.rs) as authoritative for current hook payloads and HTTP 423 handling. Controller CLI defaults and strict-mode checks are in [`storage_controller/src/main.rs`](../storage_controller/src/main.rs); drain completion, leader behavior, and empty-disk reconciliation are in [`storage_controller/src/service.rs`](../storage_controller/src/service.rs) and [`storage_controller/src/leadership.rs`](../storage_controller/src/leadership.rs).

Component security assumptions are in [`docs/authentication.md`](../docs/authentication.md). Pageserver auth defaults and TLS negotiation are defined in [`libs/pageserver_api/src/config.rs`](../libs/pageserver_api/src/config.rs) and [`pageserver/src/config.rs`](../pageserver/src/config.rs); registration metadata and the availability-zone requirement are in [`pageserver/src/controller_upcall_client.rs`](../pageserver/src/controller_upcall_client.rs). Safekeeper flags are defined in [`safekeeper/src/bin/safekeeper.rs`](../safekeeper/src/bin/safekeeper.rs). The broker's non-replicated design is described in [`docs/storage_broker.md`](../docs/storage_broker.md) and implemented in [`storage_broker/src/bin/storage_broker.rs`](../storage_broker/src/bin/storage_broker.rs).

The revision-matched compute-spec generator and process invocation are in [`control_plane/src/endpoint.rs`](../control_plane/src/endpoint.rs) and [`compute_tools/src/bin/compute_ctl.rs`](../compute_tools/src/bin/compute_ctl.rs). The non-production status of the container example is explicit in [`docker-compose/README.md`](../docker-compose/README.md).

Next: [21. Guided Source Tour](21-guided-source-tour.md).
