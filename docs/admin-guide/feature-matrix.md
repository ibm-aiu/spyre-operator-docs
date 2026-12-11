# Feature Matrix

- A version-by-feature table of the major features.
- For a per-version list, see the [Release Summary](release-summary.md). For full details, see the [Release Details](release-details.md).

✅ means the feature is available in that version.

### Supported versions

| Operator Version | v1.2 | v1.3 | v1.4 | v1.5 |
| ---------------- | ---- | ---- | ---- | ---- |
| OCP 4.16-4.17    | ☑️    |      |      |      |
| OCP 4.18         | ☑️    | ⚠️    | ⚠️    | ⚠️    |
| OCP 4.19         | ✅    | ⚠️    | ⚠️    | ⚠️    |
| OCP 4.20         | ✅    | ⚠️    | ⚠️    | ⚠️    |
| OCP 4.21         |      | ✅    | ✅    | ☑️    |
| OCP 4.22         |      | ✅    | ✅    | ✅    |
| OCP 5.0          |      |      |      | ✅    |

✅  - Officially Supported (per Kubernetes Version Skew Policy)
☑️ - Best Effort (unsupported; core features may work as-is without fixes)
⚠️  - Limited Compatibility (spyre-scheduler fails on breaking DRA API changes without a workaround)
*empty* - Not on Catalog (not published in this catalog for this OpenShift version)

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
| Metrics exporter for PF | ✅ | ✅ | ✅ | ✅ |
| Metrics exporter for VF<br />(v1.4 has a critical bug, fixed in v1.5) |  |  | ⚠️ | ✅ |
| Device health dashboard | | | ✅ | ✅ |
| Health Checker: Service and ServiceMonitor, Pod log collection | | | ✅ | ✅ |
| Health-check sidecar for cardmgmt | | | ✅ | ✅ |
| Cluster state `degraded` (keep running when some nodes/cards are unhealthy) | | | | ✅ |

### Configuration changes

| Item | v1.2 | v1.3 | v1.4 | v1.5 |
| --- | --- | --- | --- | --- |
| Enable DRA Driver | - | `.devicePlugin.draDriver: true` | `.devicePlugin.draDriver: true` | `.devicePlugin.mode: dra` |
| Runtime and InitContainer config for Device Plugin | - | - | required | required |
