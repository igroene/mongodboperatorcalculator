# Percona Operator Mapping

[Back to the README](../README.md) · [Complete examples](examples.md) · [Sizing assumptions](sizing.md)

Mapping verified against Percona Operator for MongoDB 1.23.0. Calculator output is not an apply-ready custom resource: map the values to the fields below and configure the rest of your deployment separately.

## Map the output

| Calculator group | Custom resource field |
|---|---|
| `mongodb` → `resources` | `replsets[].resources` |
| `mongodb` → `livenessProbe`, `readinessProbe` | `replsets[].livenessProbe`, `replsets[].readinessProbe` |
| `mongodb` → `configuration` | `replsets[].configuration` (a YAML string). Copy `net.maxIncomingConnections`; leave `cacheSizeGB` out. |
| `mongodb` → `storage` | `replsets[].storage` |
| `mongodb` → `pbm-agent.resources` | `backup.resources` |
| `configserver` → same groups | `sharding.configsvrReplSet.*` |
| `mongos` → `resources`, probes, `configuration` | `sharding.mongos.*`; set `sharding.mongos.size` to `mongos.count`. |
| `monitor` → `resources`, `livenessProbe` | `pmm.resources`, `pmm.livenessProbe` (optional, see [Probes](sizing.md#probes)) |
| `mongodb` → `resources`, `configuration` | `replsets[].hidden.*` and `replsets[].nonvoting.*`, when enabled. See [Hidden and non-voting members](#hidden-and-non-voting-members). |

The operator has a single `backup.resources` and a single `pmm.resources` setting, so the values are the same for every component. The probe values equal the operator's runtime defaults, so you only need to set them if you want them pinned in the custom resource. A probe set in the custom resource replaces only the fields you give for `mongod` and `mongos`, but replaces the whole probe for PMM.

## Replica-set example

The [replica-set example](examples.md#complete-replica-set-example) maps to this custom resource. It was applied to Percona Operator for MongoDB 1.23.1. Kubernetes accepts the plain byte values the calculator emits. The member counts, image versions and storage size are example deployment choices, not calculator results.

```yaml
apiVersion: psmdb.percona.com/v1
kind: PerconaServerMongoDB
metadata:
  name: my-cluster-name
spec:
  crVersion: 1.23.1
  image: percona/percona-server-mongodb:8.0.32-14
  replsets:
  - name: rs0
    size: 3
    resources:
      limits:
        cpu: 1600m
        memory: "8333033472"
      requests:
        cpu: 1520m
        memory: "7915700224"
    configuration: |
      net:
        maxIncomingConnections: 675
    storage:
      engine: wiredTiger
      wiredTiger:
        engineConfig:
          cacheSizeRatio: 0.5
    volumeSpec:
      persistentVolumeClaim:
        resources:
          requests:
            storage: 3Gi
    hidden:
      enabled: true
      size: 2
      resources:
        limits:
          cpu: 1600m
          memory: "8333033472"
        requests:
          cpu: 1520m
          memory: "7915700224"
      configuration: |
        net:
          maxIncomingConnections: 675
  backup:
    enabled: false
    image: percona/percona-backup-mongodb:2.15.0
  pmm:
    enabled: true
    image: percona/pmm-client:3.9.1
    resources:
      limits:
        cpu: 400m
        memory: "256000000"
      requests:
        cpu: 300m
        memory: "150000000"
  logcollector:
    enabled: false
```

The `backup` and `pmm` blocks need an `image`, even when the component is disabled; otherwise the API server rejects the custom resource with `spec.backup.image: Required value` or `spec.pmm.image: Required value`. Backup is disabled here because the calculator request did not include it. If you enable it, also set `backup.enabled: true` in the calculator request so the PBM agent is budgeted, then copy `pbm-agent.resources` to `backup.resources`. The operator adds the PMM container as soon as `pmm.enabled` is true and the users secret holds `PMM_SERVER_TOKEN`; it does not check `pmm.serverHost`. Set `pmm.serverHost` before adding the token, otherwise every pod gets a PMM Client sidecar that consumes its budget but cannot reach PMM Server.

With these values the operator starts `mongod` with `--wiredTigerCacheSizeGB=3.38`, the `cacheSizeGB` the calculator reports, on the regular and hidden members. Change the cache using `storage.wiredTiger.engineConfig.cacheSizeRatio`; setting `cacheSizeGB` in `configuration` has no effect because the operator overrides it.

`logcollector.enabled: false` keeps the pod inside the dimension. If you enable it, budget for both log-collector containers separately. Also budget for any custom sidecars. See [Pod budget and sidecars](sizing.md#pod-budget-and-sidecars) and the [Guaranteed QoS requirements](sizing.md#requests-and-limits).

Check `net.maxIncomingConnections` against the peak number of open connections to each component. Include idle driver-pool sockets and driver monitoring sockets in the calculator's `connections` input; every application instance holds monitoring connections to every replica-set member, including secondaries that serve no reads. The generated limit adds headroom and an internal allowance; larger internal pools may require adjustment. This admission headroom does not reserve workload capacity for extra client connections.

## Hidden and non-voting members

The operator runs hidden and non-voting members as separate StatefulSets, and they don't inherit everything from the replica set:

| Setting | Taken from |
|---|---|
| `resources` | `hidden.resources` or `nonvoting.resources` only |
| `configuration`, including `net.maxIncomingConnections` | `hidden.configuration` or `nonvoting.configuration` only |
| `storage.wiredTiger.engineConfig.cacheSizeRatio` | The replica set's `storage` |
| Probe timings | The replica set's probes, when not set on the member |
| PBM agent and PMM Client | `backup.resources` and `pmm.resources` |

So copy the calculator's `resources` and `configuration` into the `hidden` and `nonvoting` blocks yourself. If you leave them out, the `mongod` container has no requests or limits, the operator does not pass `--wiredTigerCacheSizeGB`, and MongoDB sizes its cache from the node's memory instead of the pod. `maxIncomingConnections` falls back to the MongoDB default. On a 1.23.1 test cluster, a non-voting member without these settings started with a 3.4GB cache on an 8GB node and about 100,000 allowed connections.

Whether they need the same values as the regular members (the `replsets[].size` members) depends on the member type:

- **Non-voting members** have `votes: 0` and `priority: 0`, but drivers discover them (they appear under `passives` in `hello`), monitor them and send secondary reads to them. Use the same calculator output as for the regular members.
- **Hidden members** have `priority: 0` and usually `votes: 1`. Drivers don't discover them, so they receive no application traffic or driver monitoring sockets, and only see direct connections such as reporting jobs, analytics or ad hoc admin sessions. You can run the calculator separately with the connections those clients open and a smaller dimension. Keep in mind that they normally vote and acknowledge `w: "majority"` writes. The operator caps a replica set at seven voters and removes a vote when the total is even, so a hidden member can end up with `votes: 0` and then does not count towards `w: "majority"`. Check `rs.conf()` before relying on hidden members for quorum. PBM also prefers hidden members when it picks a node to back up from, so budget for the PBM agent and for the backup load on `mongod`. If a hidden member may later become a regular secondary, give it the full size from the start.

`cacheSizeRatio` is shared, so each member type gets a cache proportional to its own memory limit. A hidden member sized from a different dimension matches the `cacheSizeGB` of its own calculator result, not the regular members' one.

The calculator does not generate authentication, TLS, read concern, write concern, replication, storage size, or backup scheduling policy. Configure those separately in the Percona Operator custom resource and application. Validate the resulting deployment with load testing and monitoring before production use.
