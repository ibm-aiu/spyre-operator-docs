# Release Details

Detailed descriptions of the changes in each Spyre Operator version.
For a compact overview, see the [Release Summary](release-summary.md) and the [Feature Matrix](feature-matrix.md).

> [!NOTE]
> - These summaries are derived from the GitHub release notes and are not an official changelog.
>   Items marked "inferred" are based on PR titles only and have not been verified against the code or the PR contents.
> - v1.2 is taken from the release notes of the pre-public repository (`v1.2.0-spyre`, compared with `spyre-v1.0.1`). PR numbers are omitted because they refer to that repository.
>   v1.3 and v1.4 are taken from the public `ibm-aiu/spyre-operator` release notes.
> - **v1.5 is based on a pre-release draft** (`release-notes/v1.5.0.md` in `ibm-aiu/spyre-operator-docs`) and may change before release.

## Contents

- [v1.2](#v12)
- [v1.3](#v13)
- [v1.4](#v14)
- [v1.5 (pre-release draft)](#v15-pre-release-draft)

---

## v1.2

Released 2026-03-18 (`v1.2.0-spyre`).

### Supported versions

- OpenShift 4.20 is added to the supported versions.
- Go is updated to 1.24.6, then to 1.24.11 (CVE-2025-61727) and 1.24.13 for CVE fixes.
- The CSV is updated for GA.
- The product license text is updated for Z and Power.

### New features

- Health Checker: new `healthChecker` section in the SpyreClusterPolicy API, with `condition` and `unhealthyDevice` in `status`, and a probe endpoint.
- `p2pDMA` field in SpyreClusterPolicy.
- Per-node card management (cardmgmt).
- Node labeler controller that sets `ibm.com/spyre.present` when a node is created.
- Non-root device plugin with an SELinux policy, and a non-root init container.
- MachineConfig wait logic and SELinux cleanup.
- MachineConfigPool that isolates Spyre nodes (s390x only).
- MachineConfig updated to enable VF.
- spyre-operator dashboard in the metrics exporter asset.
- Probes for the webhook validator and the device plugin.
- Init container enabled in pseudo mode.
- Architecture-aware `VERIFY_P2P` and privileged settings.
- Container signing for ppc64le.

### Bug fixes

- The logger was not set up and did not work.
- Wrong enum validation for `skipUpdateComponents`.
- Appending a PVC volume to the cardmgmt Deployment failed.
- Webhook configuration handling when the operator is deleted.
- The `cardManagement` element is removed from the sample SpyreClusterPolicy, so private-registry images no longer appear in `relatedImages`.
- Typo in the NFS server spec requests.

### Documentation and CI

- Added: SELinux policy requirement before installation, simple instruction, Health Checker design, RELEASE.md, and Twistlock, Quay and SonarQube process documents.
- Removed: the admin-user guide (replaced by a MachineConfig README) and documents that are synced with `aiu-document`.
- CI: Twistlock CVE scanning (including s390x and ppc64le), SonarQube, coverage threshold checks, detect-secrets, Quay publishing and image signing jobs, and migration of the integration and e2e test clusters.
- Release assets: `image-signing-keys-power.zip`, `image-signing-keys-z.zip`, `quay-image-digests.zip` and `twistlock-scan-results.zip`.

---

## v1.3

Released 2026-06-22 (`ibm-aiu/spyre-operator` `v1.3.0`).
This is the first release of the public repository. The internal `v1.3.0-spyre` release (2026-06-19) contained only CI changes.

### Supported versions

- Supported OpenShift versions change from "4.18 to 4.22" (#98). The release note does not say whether this is a range or a switch; the Feature Matrix treats it as the range 4.18 - 4.22.
- Go is upgraded to 1.25 with a fix for CVE-2026-33814 (#53). `GOTOOLCHAIN` and `GOPROXY` are updated (#82), and a vulnerability assessment for Go 1.25.9 is added (#85).

### Breaking changes

| Change | PR |
| --- | --- |
| Kube proxy is removed | #46 |
| Experimental Mode is removed from the default SpyreClusterPolicy | #59 |
| New `draDriver` flag (see below) | #73 |
| Go 1.25 upgrade | #53 |

The removal of kube proxy and Experimental Mode can affect existing configurations. Review them before upgrading.

### New features

- **DRA driver (`dra-driver-spyre`).**
  - Set `spec.devicePlugin.draDriver: true` in the SpyreClusterPolicy to use the DRA driver instead of the device plugin (boolean, default `false`; #73).
  - The two are mutually exclusive: with `true` the device plugin is disabled, with `false` the DRA driver is disabled. The init container and topology configuration are shared with the device plugin.
  - `draDriver` is also accepted as a component name in `skipUpdateComponents`.
  - Deployment and test fixes (#77), an e2e test (#83), and inclusion in the release artifacts (#99).
  - The release note does not state whether the feature is a tech preview or GA, nor the required Kubernetes version or feature gates. These are not verified.
- **Metrics.** The metrics path is mounted only when metrics are enabled (#24), and `SPYRE_METRIC_EXPORT` is added to the device plugin (#25).
- **TLS.** TLS certificates are added for the device plugin and the health checker (#40).

### Bug fixes

- e2e failures when the Health Checker is enabled (#52).
- e2e error related to the scheduler repository (#76).
- dra-driver e2e failure after the metrics exporter test (#93).

### CI and other

- SonarQube is enabled (#51, #63, #69).
- Dev image build, multi-repository support, multi-arch catalog and bundle builds (#94), and an operator install script with an uninstall target (#78).
- CVE fixes (#75), `SECURITY.md` (#95), and dependency updates (for example grpc 1.79.3 and otel/sdk 1.43.0).

---

## v1.4

Released 2026-10-02 (`ibm-aiu/spyre-operator` `v1.4.0`, compared with `v1.3.0`).

### Supported versions

- The release note does not mention a change in the supported OpenShift versions. The Feature Matrix keeps 4.18 - 4.22.
- Go is upgraded to 1.26.4 (#110), then to 1.26.7 (#136).
- CVE fixes: external CVE PVR0822046 (#118) and a version upgrade for a CVE fix (#134).

### New features

The release note lists only #132 under "Features". The other items below are `feat:` PRs found under "Other Changes".

| Feature | PR |
| --- | --- |
| Runtime init container configuration | #132 |
| Runtime init container for the metrics exporter, all exported metrics on the dashboard, and a metadata mount for topology metrics | #151, #160, #162 |
| Health-check sidecar for cardmgmt | #153 |
| DeviceClasses for VF devices (DRA, inferred) | #169 |
| The validator is deployed with DRA environment variables (DRA, inferred) | #165 |
| Service and ServiceMonitor for health checker metrics | #120 |
| The health checker can read Pod logs (with an e2e test) | #124 |

DRA itself is available since v1.3. In v1.4 the surrounding support is extended: VF DeviceClasses (#169), validator environment variables (#165) and an updated MachineConfig required for DRA (#133).

### Bug fixes

- `dnsNames` is added to the certificate for SAN (#123), and the missing organization is added to the client certificate (#125).
- The certificate Secret is removed on cleanup (#145).
- The defaults of the metrics path and the runner image are removed (#147). This can change behavior in existing configurations.
- The DaemonSet readiness check now uses the observed generation and the updated status (#149).
- Pull-secret name (#155), default channel and maintainer handle (#135).
- The operator skips gracefully when `libaiumonitor` is missing (#164).

### MachineConfig

- Missing MachineConfigs for ppc64le are added (#97).
- The non-root MachineConfig changes are carried over to ppc64le (#127).
- The s390x MachineConfigs are moved from the internal repository to the public repository (#109).
- The MachineConfig required for DRA is updated (#133).

### Other

- Added the v1.4.0 API document (#154) and `notices.txt` (#181), and removed the init container from `alm-examples` (#186).
- CI: stronger integration tests, a crc e2e test (scheduled and label-triggered), and a small-toy test.
- There is no "Breaking Changes" section, but #147 and #186 are worth checking against existing environments.

---

## v1.5 (pre-release draft)

Based on the draft release notes (`docs/release-notes/v1.5.0.md`, commit `730498e`). Not released yet; details may change.

### Supported versions

- **OpenShift `v4.18` to `v5.0`** is declared in the bundle (previously `v4.18` - `v4.22`).
- OpenShift 5.0 related changes:
  - The kernel command line in the amd64 `MachineConfig` changes from `intel_iommu=on` to `intel_iommu=on,sm_off`.
  - The Secondary Scheduler Operator 1.6 `spec.topology` field is no longer dropped. The operator patches only the fields it manages.
  - Scheduler and operator libraries are updated for Kubernetes 1.35.
- Go is upgraded from 1.26.7 to 1.26.10.

### Breaking changes

| Change | Detail |
| --- | --- |
| `spec.devicePlugin.draDriver` is removed | Replaced by `spec.devicePlugin.mode` (`classic`, the default, or `dra`). A policy with `draDriver: true` no longer deploys the DRA driver. |
| `draDriver` is removed from the component names | The DRA driver is now part of `devicePlugin`. |
| Default of `spec.healthChecker.enabledReporters` | Changes from `lspci,cardmgmt` to `lspci`. Set it explicitly to keep the `cardmgmt` reporter. |
| `RASWatcher` is renamed to the `log` reporter | Can be enabled through `enabledReporters`. |
| The card management `Service` is removed | Card management runs per node, so the cluster-wide `Service` no longer applies. |
| DeviceClass redefinition | Custom `ResourceClaim` and `ResourceClaimTemplate` objects that used the v1.4.0 DeviceClasses must be reviewed. |

In-place upgrade is not supported. Back up the SpyreClusterPolicy, stop Spyre workloads, uninstall the current version, and install v1.5.0 (see the [Upgrade Guide](upgrade-guide.md)).

### New features

- **Card management with the DRA driver** (`mode: dra`).
  - Card management obtains its devices through a `ResourceClaimTemplate` and requests one claim per node instead of two.
  - The default resources are raised: requests `cpu: 64m` / `memory: 256Mi` (previously `30m` / `64Mi`) and limit `memory: 2Gi` (previously `512Mi`).
  - The scheduler picks only a card whose first VF exists, so card management no longer reserves a VF that was never generated.
- **DeviceClass redefinition** with a new `managed` attribute.

  | DeviceClass | Selects | Intended for |
  | --- | --- | --- |
  | `spyre-pf` | `ONLINE` PFs not managed by card management | General users |
  | `spyre-vf` | `ONLINE` VFs not managed by card management | General users |
  | `spyre-managed-pf` | PFs managed by card management | Card management only |
  | `spyre-managed-vf` | Privileged VFs managed by card management | Card management only |

  A `ValidatingAdmissionPolicy` (`block-restricted-device-classes`) denies `ResourceClaim` and `ResourceClaimTemplate` objects that request a managed class outside the operator namespace.
- **DRA driver improvements.**
  - `ResourceSlice` devices carry `tier0Group`, `tier1Group` and `tier2Group` attributes, the DRA equivalent of `ibm.com/spyre_pf_tier0/1/2`.
  - A single claim can request different device types.
  - Device health is exposed to `DeviceClass` selectors.
  - VF pseudo devices are always generated when a topology file is used.
  - Failed-pod log (RAS) detection by the health checker works with the DRA driver.
- **Safe switching between the device plugin and the DRA driver.**
  - The switch waits until the Pods of the previous mode are gone, and card management is suspended in the meantime.
  - Switching to `classic` is blocked while any `ResourceClaim` has a device allocated by `spyre.ibm.com`. If the claims cannot be listed, the switch fails closed.
  - A switching cluster is reported as `not ready`, not `degraded`.
  - Cleanup waits up to 2 minutes for component Pods to be deleted.
- **`degraded` cluster state** in `status.state`.
  - It means all components serve on healthy nodes, but some nodes cannot run a per-node component (for example, a card management Pod that stays unschedulable because no Spyre device is available).
  - The node gets the taint `ibm.com/<component>-degraded` and the node condition `ibm.com/<Component>Degraded`, which are removed when the node recovers.
  - `spyre-scheduler` keeps scheduling in this state and avoids the affected nodes.
- **Health Checker enhancements.**
  - Optional ConfigMap `spyre-health-override` forces the health of a node or of single cards (by PCI address). It is unconditional and has no expiry, so restrict who can edit it.
  - A slot with card management status `na` is left to the other reporters. Set `CARDHEALTH_STRICT_NA=true` to restore the previous behavior.
  - A failing reporter no longer stops the others from publishing.
  - Only `lspci` standard output is parsed.
  - Card management health API 0.0.5 is supported.
- **Scheduling and reservation reliability.**
  - `SpyreNodeState` reservations are bound to the owning Pod, including its UID, so a same-named successor Pod is not mistaken for its predecessor.
  - `spyre-scheduler` reserves devices in a single read-modify-write cycle, which removes `retry number exceeded` failures, and requeues waiting Pods when devices are released.
  - `spyre-device-plugin` retires the reservation of the exact Pod on allocation.
  - `spyre-metrics-exporter` re-reads the metrics file on every scrape.
- The log level of the SpyreClusterPolicy is propagated to the scheduler.

### API changes

- `SpyreClusterPolicy`: `spec.devicePlugin.mode` (new), `spec.healthChecker.enabledReporters` accepts `log`, and `status.state: degraded`.
- `SpyreNodeState`: `status.reservation[<pool>].entries` (Pod `namespace`, `name`, `uid`, `devices`, `reservedAt`) and `status.allocation[].pod.uid`.
- `podsUnderScheduling` and `deviceSets` are deprecated. They are still written from `entries` so that components of different versions can share a `SpyreNodeState` during a rolling upgrade, and they will be removed in a future release.

### Security fixes

- The DRA driver runs as non-root (`runAsNonRoot: true`, `runAsUser: 1001`, `privileged: false`) under the `spyre-operator-nonroot` SCC. The host `/var/log` mount is removed.
- The DRA driver uses a TLS certificate and the health-checker socket.
- Cross-site scripting (CWE-79) is fixed in six components.
- A critical CVE is fixed across all components, together with an upgrade of `golang.org/x/net`.
- The health override is read from a mounted ConfigMap instead of a node label, so the health checker needs no additional Kubernetes API permission.

### CI and engineering

- The webhook validator validates `devicePlugin.mode` and the init container configuration.
- The `butane` sources of the `MachineConfig` are removed; the manifests are the only source.
- `release-artifacts` is removed.
- New e2e coverage: DRA with the metrics exporter, mode switching and cleanup, and the degraded state.
