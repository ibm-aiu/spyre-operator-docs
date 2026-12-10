# Feature Matrix

- A version-by-feature table of the major features.
- For a per-version list, see the [Release Summary](release-summary.md). For full details, see the [Release Details](release-details.md).

✅ means the feature is available in that version.

### Supported versions

| | v1.2 | v1.3 | v1.4 | v1.5 |
| --- | --- | --- | --- | --- |
| OpenShift | 4.16 - 4.20 | 4.18 - 4.22 | 4.18 - 4.22 | 4.18 - 5.0 |

### Device management

| Feature | v1.2 | v1.3 | v1.4 | v1.5 |
| --- | :---: | :---: | :---: | :---: |
| cardmgmt Pod runs per node (no PF/VF runner Pods) | ✅ | ✅ | ✅ | ✅ |
| `.p2pDMA` in SpyreClusterPolicy CRD | ✅ | ✅ | ✅ | ✅ |
| Device Plugin runs without root privilege (new MachineConfig) | ✅ | ✅ | ✅ | ✅ |
| Runtime init container | | | ✅ | ✅ |
| DRA Driver for Spyre PF devices | | ✅ | ✅ | ✅ |
| DRA Driver for Spyre VF devices | | | | ✅ |
| DRA Driver runs without root privilege | | | | ✅ |

### Health and monitoring

| Feature | v1.2 | v1.3 | v1.4 | v1.5 |
| --- | :---: | :---: | :---: | :---: |
| Health Checker (`.healthChecker` in SpyreClusterPolicy CRD) | ✅ | ✅ | ✅ | ✅ |
| Metrics Exporter dashboard for Spyre Operator | ✅ | ✅ | ✅ | ✅ |
| Health Checker: Service and ServiceMonitor, Pod log collection | | | ✅ | ✅ |
| Health-check sidecar for cardmgmt | | | ✅ | ✅ |
| Cluster state `degraded` (keep running when some nodes/cards are unhealthy) | | | | ✅ |

### Configuration changes

| Item | v1.2 | v1.3 | v1.4 | v1.5 |
| --- | --- | --- | --- | --- |
| Enable DRA Driver | - | `.devicePlugin.draDriver: true` | `.devicePlugin.draDriver: true` | `.devicePlugin.mode: dra` |
| `.experimentalMode` in example SpyreClusterPolicy | present | removed | removed | removed |

> `.devicePlugin.draDriver` is removed in v1.5. A SpyreClusterPolicy written for v1.4 or earlier must be rewritten to use `.devicePlugin.mode: dra`.
