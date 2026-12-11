# Release Summary

- Lists the major features of each version.
- For the full per-version change details, see [Release Details](release-details.md).
- For a version-by-feature table, see the [Feature Matrix](feature-matrix.md).

### v1.2 (v4.16-v4.20)

- cardmgmt Pod runs per node without PF/VF runner Pods
- new config elements (`.healthChecker` and `.p2pDMA`) are added to SpyreClusterPolicy CRD
- Device Plugin no longer requires root privilege with new MachineConfig
- Metrics Exporter provides a new dashboard for Spyre Operator

### v1.3 (v4.18-v4.22)

- `.experimentalMode` is removed from example SpyreClusterPolicy
- DRA Driver for Spyre PF devices (configurable with new element `.devicePlugin.draDriver` added to SpyreClusterPolicy CRD)

### v1.4 (v4.18-v4.22)

- improved Health Checker (add Service and ServiceMonitor, collect Pod log)
- health-check sidecar for cardmgmt
- runtime init container

### v1.5 (v4.18-v5.0)

- DRA config change (`.devicePlugin.draDriver` to `.devicePlugin.mode`)
- DRA Driver for Spyre VF devices
- DRA Driver no longer requires root privilege
- new status `degraded` - continue running even if some nodes/cards are unhealthy
