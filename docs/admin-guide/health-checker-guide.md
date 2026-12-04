# Health Checker Guide

## Table of Contents <!-- omit in toc -->

- [Overview](#overview)
- [Prerequisites](#prerequisites)
- [Install](#install)
- [Verify the installation](#verify-the-installation)
- [Configure](#configure)
  - [Choose reporters](#choose-reporters)
  - [Change the check interval](#change-the-check-interval)
  - [Decide what card management status `na` means](#decide-what-card-management-status-na-means)
  - [Restrict the failed pod watcher to trusted namespaces](#restrict-the-failed-pod-watcher-to-trusted-namespaces)
  - [Schedule on specific nodes and set resources](#schedule-on-specific-nodes-and-set-resources)
- [Use the health checker](#use-the-health-checker)
  - [Device states](#device-states)
  - [Check device health from the cluster](#check-device-health-from-the-cluster)
  - [Query Prometheus metrics](#query-prometheus-metrics)
  - [Recover a device in error](#recover-a-device-in-error)
  - [Override the health of a node or a card](#override-the-health-of-a-node-or-a-card)
- [Troubleshooting](#troubleshooting)
- [Reference](#reference)

## Overview

The Spyre Health Checker (`spyre-health-checker`) runs as a DaemonSet on every node that has Spyre cards.
It periodically checks the health of each Spyre device and reports changes to the Spyre Device Plugin, which then tells Kubernetes which devices are healthy or unhealthy.
Unhealthy devices are no longer offered to new pods.

Each check combines the results of several *reporters*:

| Reporter | Enabled by | What it checks |
| --- | --- | --- |
| `lspci` | `enabledReporters` (default) | PCI state of each Spyre device, as seen by `lspci` on the node. |
| `cardmgmt` | `enabledReporters` | Health reported by the card management health API sidecar (`spec.cardManagement.healthApi`). |
| `log` (failed pod log watcher) | `enabledReporters` | Hardware (RAS) errors found in the logs of failed or crash-looping Spyre workload pods on the node. |

After the reporters run, the health checker also verifies that each device is still bound to its kernel driver. A device that has lost its driver binding is reported as in error.

> [!NOTE]
> An error found by `lspci`, the card management health API, or the driver check clears by itself at the next check, once the cause is fixed. An error found by the failed pod watcher does not: it stays until the health checker pod on that node restarts. See [Recover a device in error](#recover-a-device-in-error).

If one reporter cannot be reached (for example the card management health API sidecar is down), the health checker keeps working with the others. When it starts, it reports what the working reporters found. After a complete check, it keeps reporting the last complete result until the reporter returns, so that a fault that only the missing reporter knew is not forgotten. The log shows the error at every check.

To report a device as healthy or unhealthy yourself, for example while a card is serviced, see [Override the health of a node or a card](#override-the-health-of-a-node-or-a-card).

## Prerequisites

- A cluster with Spyre cards and the Spyre Operator installed (see [Simple Setup Instruction](simple-instruction.md)).
- A `SpyreClusterPolicy` that deploys the Spyre Device Plugin. The common init resources the operator creates, including the `spyre-cert` secret the health checker uses for mutual TLS, are issued through cert-manager, so cert-manager must be installed.
- To use the `cardmgmt` reporter, card management must be enabled with the health API sidecar. See [Choose reporters](#choose-reporters).
- To use the `log` reporter, the health checker requires Kubernetes API access to read pods and pod logs on its node (granted by the RBAC resources the operator creates).
- Optional: the Prometheus Operator, to scrape health checker metrics through the `ServiceMonitor` the operator creates.

The health checker pods run only on nodes labeled `ibm.com/spyre.present=true` and tolerate the `ibm.com/spyre:NoSchedule` taint.

## Install

The health checker is installed by the operator. It is disabled by default. To install it, set `spec.healthChecker.enabled` to `true` in your `SpyreClusterPolicy`.

```yaml
apiVersion: spyre.ibm.com/v1alpha1
kind: SpyreClusterPolicy
metadata:
  name: spyreclusterpolicy
spec:
  ...
  healthChecker:
    enabled: true
    repository: "quay.io/ibm-aiu"
    image: "spyre-health-checker"
    version: 1.4.0
```

Apply the change:

```shell
oc apply -f spyreclusterpolicy.yaml
```

The sample policies [`full-spyre-pf.yaml`](spyreclusterpolicy/full-spyre-pf.yaml) and [`full-spyre-vf.yaml`](spyreclusterpolicy/full-spyre-vf.yaml) already enable the health checker.
See [SpyreClusterPolicy Customization](cluster-policy-customization-guide.md) for details.

The operator creates the following resources in its namespace:

| Resource | Name | Purpose |
| --- | --- | --- |
| `DaemonSet` | `spyre-health-checker` | One health checker pod per Spyre node. |
| `ServiceAccount`, `ClusterRole`, `ClusterRoleBinding` | `spyre-health-checker` | Lets the failed pod watcher read pods and pod logs on its node. |
| `Service` | `spyre-health-checker` | Exposes the Prometheus metrics port (`8081`). |
| `ServiceMonitor` | `spyre-health-checker` | Tells the Prometheus Operator to scrape the metrics every 30 seconds. |

When the health checker is enabled, the Spyre Device Plugin connects to it automatically through a socket shared on the node. No extra configuration is needed. If the health checker is disabled or unreachable, the device plugin falls back to its own PCI-based health monitoring.

## Verify the installation

1. Confirm that the DaemonSet is ready on every Spyre node. Replace `<operator-namespace>` with the namespace where the Spyre Operator runs.

    ```shell
    oc get daemonset spyre-health-checker -n <operator-namespace>
    ```

    `DESIRED`, `READY`, and `AVAILABLE` should all match the number of Spyre nodes.

2. Check the logs of one pod.

    ```shell
    oc logs -n <operator-namespace> -l app=spyre-health-checker --tail=50
    ```

3. Confirm that the pod is serving its probes. Each pod listens on port `8080` for `/healthz` and `/readyz`.

    ```shell
    oc get pods -n <operator-namespace> -l app=spyre-health-checker
    ```

4. Confirm that the device plugin sees your devices as healthy. See [Check device health from the cluster](#check-device-health-from-the-cluster).

## Configure

All settings are in `spec.healthChecker` of the `SpyreClusterPolicy`. The operator rolls out the change to the DaemonSet after you apply the policy.

### Choose reporters

`enabledReporters` is a comma-separated list of active reporters (`lspci`, `cardmgmt`, `log`). The default is `lspci`.

| Value | Behavior |
| --- | --- |
| `lspci` | **Default.** Uses PCI checks only. |
| `lspci,cardmgmt` | Uses both PCI checks and the card management health API sidecar. Requires the card management health API sidecar to be enabled. |
| `lspci,log` | Uses PCI checks and watches failed pod logs for RAS hardware errors. |
| `lspci,cardmgmt,log` | Enables all three reporters. |

When `log` is not listed, the failed pod watcher is not started and no Kubernetes API access is used.

To use `cardmgmt`, enable the health API sidecar in card management and add `cardmgmt` to `enabledReporters`:

```yaml
spec:
  cardManagement:
    enabled: true
    healthApi:
      enabled: true
      repository: "icr.io/ibmaiu_operator"
      image: "aiu-cardmgmt-health-api"
      version: "0.0.5"
  healthChecker:
    enabled: true
    enabledReporters: "lspci,cardmgmt"
```

> [!IMPORTANT]
> Health API 0.0.5 reports the raw status of each card, such as `online`, `offline`, or `starting`. This needs health checker 1.5.0 or later. Older versions, including 1.4.0, understand only `healthy` and report every card as `IN_ERROR`. Health checker 1.5.0 also works with health API 0.0.4, so upgrade the health checker first.

To use only `lspci` (or omit `enabledReporters` as it is the default):

```yaml
spec:
  healthChecker:
    enabled: true
    enabledReporters: "lspci"
```

> [!WARNING]
> If `cardmgmt` is listed in `enabledReporters` but the card management health API sidecar is not running, the `cardmgmt` reporter cannot reach it. The `lspci` reporter and the failed pod watcher keep working, but you will not get card management health information. Either enable the sidecar or set `enabledReporters: "lspci"`.

### Decide what card management status `na` means

Card management answers `na` for a card that it has no entry for: a card it has not discovered yet, a card its filter excludes, or every card when card management is older than the DRA support (it finds cards through the node's allocatable resources, which stay empty in DRA mode). `na` says that card management knows nothing about the card. It is not a fault.

By default the health checker leaves such a card to the other reporters, so a card that `lspci` reports as healthy stays available. The first such card is logged once. Card management still decides for every card it knows, including `failed` and `offline`.

To report these cards as `UNSPECIFIED` instead, so that they are **not** offered to new pods, turn strict mode on with an environment variable:

```yaml
spec:
  healthChecker:
    env:
    - name: CARDHEALTH_STRICT_NA
      value: "true"
```

The values `true` and `false` are accepted, in any case. Any other value stops the health checker at start, and the log names the value.

> [!NOTE]
> The setting is also available as the flag `--cardhealth-strict-na`. Prefer the environment variable: `spec.healthChecker.env` is merged by name, while `spec.healthChecker.args` **replaces** the whole argument list, so a flag there means repeating `--timer`, `--socket`, and `--enabled-reporters`. If you use the flag, write it as one argument, `--cardhealth-strict-na=true`. As two list items (`--cardhealth-strict-na` and `true`) the rest of the arguments would be ignored, and the health checker stops at start with a message that says so. A health checker image older than 1.5.0 stops at an unknown flag, but ignores an unknown environment variable.

`UNSPECIFIED` is not `IN_ERROR`: the card is not offered in either case, but the metric shows a different state. See [Query Prometheus metrics](#query-prometheus-metrics).

### Change the check interval

The health checker runs a check every `30s` by default. Change it with the `CHECK_INTERVAL` environment variable. The value uses duration format, such as `10s` or `5m`.

```yaml
spec:
  healthChecker:
    enabled: true
    env:
    - name: CHECK_INTERVAL
      value: "1m"
```

### Restrict the failed pod watcher to trusted namespaces

When the `log` reporter is enabled, the failed pod watcher looks at Spyre workload pods in every namespace by default. In a multi-tenant cluster, a user in any namespace could print log lines that look like a RAS error and cause a healthy device on the node to be marked as in error.

To prevent this, limit the failed pod watcher to the namespaces where trusted Spyre workloads run, with `--failed-log-watcher-limit-namespaces`.

> [!IMPORTANT]
> Setting `spec.healthChecker.args` **replaces** the whole argument list of the health checker container, including the arguments the operator sets by default. When you set `args`, include every argument you need: `--timer`, `--socket`, and `--enabled-reporters`. Use the same values the DaemonSet uses today. Check them first with `oc get daemonset spyre-health-checker -n <operator-namespace> -o jsonpath='{.spec.template.spec.containers[0].args}'`.

```yaml
spec:
  healthChecker:
    enabled: true
    enabledReporters: "lspci,log"
    args:
    - --timer
    - $(CHECK_INTERVAL)
    - --socket
    - $(SPYRE_HEALTH_SOCK)
    - --enabled-reporters
    - lspci,log
    - --failed-log-watcher-limit-namespaces
    - team-a-spyre,team-b-spyre
```

### Schedule on specific nodes and set resources

The health checker accepts the standard deployment settings shared by other Spyre components:

```yaml
spec:
  healthChecker:
    enabled: true
    nodeSelector:
      ibm.com/spyre.present: "true"
    imagePullPolicy: IfNotPresent
    imagePullSecrets:
    - my-registry-secret
    resources:
      requests:
        cpu: 100m
        memory: 32Mi
      limits:
        cpu: 500m
        memory: 500Mi
```

By default, each pod requests `100m` CPU and `10Mi` memory, with limits of `500m` CPU and `500Mi` memory.

## Use the health checker

Once installed, the health checker works without further action. You use it to find out which devices are healthy and why a device was removed from scheduling.

### Device states

| State | Meaning |
| --- | --- |
| `ONLINE` | The device passed all checks. |
| `IN_ERROR` | At least one check failed. |
| `OFFLINE` | The card management health API reports that the card is offline. |
| `BOOTING` | The card management health API reports that the card is starting. |
| `SHUTTING_DOWN` | The card management health API reports that the card is being shut down (quiesced). |
| `UNSPECIFIED` | The state of the device is not known, for example because the card management health API returned a status the health checker does not know, or `na` with strict mode on. It is not a fault, but the device is not offered. |

A device in any state other than `ONLINE` is reported as unhealthy and is not given to new pods.

A device is reported as `IN_ERROR` when any of the following is true:

- `lspci` reports a revision of `ff` for the device.
- The card management health API reports the card as `failed` (as `unhealthy` with health API 0.0.4).
- A Spyre workload pod that used the device failed or is crash-looping, and its logs contain a RAS error.
- The device is visible on the PCI bus but is no longer bound to its kernel driver.

The `cardmgmt` reporter maps the status of the card management health API to a device state:

| Status of the health API | Device state |
| --- | --- |
| `online` (`healthy` with health API 0.0.4) | `ONLINE` |
| `offline` | `OFFLINE` |
| `starting`, `pfcheck`, `pfbooted` | `BOOTING` |
| `pf-quiescing` | `SHUTTING_DOWN` |
| `failed` (`unhealthy` with health API 0.0.4) | `IN_ERROR` |
| `na` (no entry in card management) | The other reporters decide. With [strict mode](#decide-what-card-management-status-na-means): `UNSPECIFIED`. |
| A status the health checker does not know | `UNSPECIFIED` |

Card management tracks physical functions (PFs) only. The health checker asks for the status of each PF, and each VF takes the state of its PF.

### Check device health from the cluster

The `SpyreNodeState` resource for each node lists every Spyre device with its health. See also [Daily Operation Guide](daily-operation-guide.md).

```shell
oc get spyrenodestate <node-name> -o yaml
```

```yaml
spec:
  spyreInterfaces:
  - health: healthy
    pciAddress: 0000:ac:00.0
  - health: unhealthy
    pciAddress: 0000:ad:00.0
```

An unhealthy device is also removed from the node's allocatable Spyre resources. Check with:

```shell
oc describe node <node-name> | grep -i spyre
```

### Query Prometheus metrics

The health checker exposes the metric `spyre_device_state` on port `8081`. There is one series for each device, with value `1` for the device's current state.

| Label | Description |
| --- | --- |
| `node` | Node name. |
| `pci_address` | PCI address of the device. |
| `devicetype` | `PF` or `VF`. |
| `state` | Device state, for example `ONLINE` or `IN_ERROR`. |
| `source` | The reporter that decided the state. Use this to see why a device is in error. `override` means that an [override](#override-the-health-of-a-node-or-a-card) forced the state. |

Useful queries:

```promql
# All devices that are not available (IN_ERROR, UNSPECIFIED, OFFLINE, and so on)
spyre_device_state{state!="ONLINE"} == 1

# Devices whose state was forced by an override
spyre_device_state{source="override"} == 1

# What the overrides do, per node (devices forced healthy or unhealthy, and lines that could not be used)
spyre_health_override > 0

# Device counts per node and state
sum by (node, state, devicetype) (spyre_device_state)
```

On OpenShift, the Spyre dashboard has a **Spyre Device State** row that shows these counts per node.

If your Prometheus does not use the Prometheus Operator, scrape the `spyre-health-checker` Service on port `8081` (`/metrics`) directly.

### Recover a device in error

Most errors clear by themselves. Once the cause is fixed, the next check reports the device `ONLINE` again. This applies to errors found by `lspci`, by the card management health API, and by the driver check.

The failed pod watcher is the exception. It remembers a RAS error until the health checker pod restarts. This is on purpose: a hardware error should be looked at before the device is used again.

1. Find the failed device and the reporter that flagged it, using the `source` label of `spyre_device_state` or the health checker logs. If the source is not `log`, fix the cause and wait for the next check. The remaining steps are not needed.

    ```shell
    oc logs -n <operator-namespace> <health-checker-pod-name>
    ```

2. Investigate and fix the cause. For a RAS error, look at the logs of the failed workload pod. For a driver or card management problem, check the node and the [card management](cardmgmt-guide.md) pod.

3. Remove the failed workload pod that triggered the error, if it still exists. The failed pod watcher reads its logs again after a restart and would mark the device in error again.

    ```shell
    oc delete pod <failed-pod> -n <workload-namespace>
    ```

4. Restart the health checker pod on that node to clear the RAS error.

    ```shell
    oc delete pod <health-checker-pod-name> -n <operator-namespace>
    ```

    The DaemonSet recreates the pod and the device is checked again from a clean state. If the problem remains, the device is reported in error again.

To take a card out of service on purpose, or to keep using one that shows a false error, see [Override the health of a node or a card](#override-the-health-of-a-node-or-a-card). An override hides an error, it does not clear it.

### Override the health of a node or a card

Use an override when you know something the checks do not: a card is about to be serviced, or one reports an error you have investigated and know to be false. An entry in the optional ConfigMap `spyre-health-override` makes the health checker report a state of your choice for a whole node, or for single cards. This needs operator and health checker 1.5.0 or later.

> [!WARNING]
> `healthy` has no expiry and can hide real faults, including a RAS error, which is reported again when you remove the entry. It can also offer a card that is not up (for example `OFFLINE` or `BOOTING`). Remove the entry when the work is done. Whoever can edit the ConfigMap can take a node or a card out of service, or expose a faulty card, so limit who may update it.

> [!NOTE]
> The Spyre Operator creates the ConfigMap for you, and never changes the entries you put in it. It only puts its `_README` key back if that is removed or edited. It belongs to the `SpyreClusterPolicy`, so it is deleted, with all its entries, when the health checker is disabled, and Kubernetes removes it when the policy is deleted. After you create the policy again or enable the health checker again, the ConfigMap is back with only the `_README` key, and every override you had is gone. Keep your entries in a file, such as the sample [`worker-3.txt`](health-override/worker-3.txt), so that you can load them again.

**1. Check that the ConfigMap exists.** The Spyre Operator creates it in the namespace where it runs, with one key, `_README`, that holds a short version of these instructions (per node and per card, with an example for each):

```shell
oc get configmap spyre-health-override -n <operator-namespace> -o yaml
```

If you delete the ConfigMap, the operator creates it again the next time it reconciles, which can take a while because it does not watch the ConfigMap. To have it at once, create it yourself: `oc create configmap spyre-health-override -n <operator-namespace>`. The operator takes it over: it adds the `_README` key and leaves your entries alone.

**2. Add an entry.** There is one key for each node, named exactly like the node (`oc get nodes`).

- **A whole node.** The value is `healthy` (every Spyre device of the node is reported `ONLINE`) or `unhealthy` (every device is reported `IN_ERROR`, so none is offered):

    ```shell
    oc patch configmap spyre-health-override -n <operator-namespace> \
      --type merge -p '{"data":{"worker-5":"unhealthy"}}'
    ```

- **Single cards.** The value has one line for each card: its PCI address, then `healthy` or `unhealthy`. A PCI address cannot be a ConfigMap key, so the lines go in the value of the node's key. Write them in a file, such as [`worker-3.txt`](health-override/worker-3.txt), and load it:

    ```text
    # card 1a is being replaced, card 41 shows a false error
    0000:1a:00.0 unhealthy
    0000:41:00.0 healthy
    ```

    ```shell
    oc set data configmap/spyre-health-override -n <operator-namespace> --from-file=worker-3=worker-3.txt
    ```

**3. Remove it when you are done.** The node goes back to what the checks report:

```shell
oc patch configmap spyre-health-override -n <operator-namespace> \
  --type json -p '[{"op":"remove","path":"/data/worker-3"}]'
```

The rules for the value of a node:

- The address of a card is its physical function (PF): the full form with the four-digit domain, which ends in `.0`, for example `0000:1a:00.0`. Capitals are accepted.
- A line covers the card and its virtual functions (VFs), which are the other functions in the same slot (`0000:1a:00.1`, `0000:1a:00.2`).
- A line for a VF is refused: it is skipped and a warning names the PF to use. A VF without a PF cannot be named, and only a line for the whole node reaches it.
- A line with only `healthy` or `unhealthy`, or `all healthy` or `all unhealthy`, covers the whole node. A line for a card wins over it, so `healthy` with the line `0000:1a:00.0 unhealthy` means everything is healthy except card 1a and its VFs.
- Text after `#` is a comment, and blank lines are ignored. If a card or `all` appears twice, the last line counts.
- A line that cannot be used (a typo, a short address, a card the node does not have) is skipped and a warning is logged once. The other lines still apply.
- A card or VF that has lost its kernel driver stays `IN_ERROR` even when a line says `healthy`, and the health checker warns about it.
- With no ConfigMap, no entry for the node, or an entry with only comments, nothing changes.

The health checker reads its entry at every check (every 30 seconds by default), once Kubernetes has updated the file in the pod, so allow a couple of minutes for a change to take effect.

**See what is overridden.** The health checker logs a warning when an override starts, changes, or ends, and names the cards:

```shell
oc logs -n <operator-namespace> -l app=spyre-health-checker | grep "node health override"
```

A device that an override forced has `source="override"` in `spyre_device_state`. The metric `spyre_health_override{node,mode}` counts them: `mode="healthy"` and `mode="unhealthy"` give the number of devices forced to that state (a card with two VFs counts as three), and `mode="ignored"` counts the lines that could not be used. All three are `0` when there is no override. Consider an alert on `spyre_health_override{mode="healthy"} > 0` that fires after a few hours, so that a forgotten override does not stay for weeks.

## Troubleshooting

| Symptom | Likely cause | Action |
| --- | --- | --- |
| No `spyre-health-checker` pods | `spec.healthChecker.enabled` is `false`, or the node is missing the `ibm.com/spyre.present=true` label. | Enable the health checker. Check node labels with `oc get nodes -l ibm.com/spyre.present=true`. |
| Pod is not ready or restarts | The TLS secret `spyre-cert` is missing or cert-manager is not issuing it. | `oc get secret spyre-cert -n <operator-namespace>` and check cert-manager. The health checker cannot start without valid certificates. |
| Log shows `failed to load TLS credentials` | Certificate files cannot be read. | Same as above. Make sure the secret holds `tls.crt`, `tls.key`, and `ca.crt`. |
| Clients get `Unauthenticated` errors | The client certificate has an empty Organization (`O=`) field. | Re-issue the certificate with a non-empty Organization. Certificates issued by the operator already satisfy this. |
| `cardmgmt` reporter errors in the log, such as `cardhealth: ...` or `Unavailable` | The card management health API sidecar is not running, or its certificate does not match. | Enable `spec.cardManagement.healthApi`, or set `enabledReporters: "lspci"`. |
| Log warns that the failed pod watcher is disabled, with a `403 Forbidden` | The `log` reporter is enabled in `enabledReporters`, but the `spyre-health-checker` ClusterRole or ClusterRoleBinding is missing. | Check `oc get clusterrole,clusterrolebinding spyre-health-checker`. The operator recreates these when it reconciles. |
| Healthy device suddenly shows `IN_ERROR` | A failed or crash-looping workload pod logged a RAS error, or the driver binding was lost. | Check the `source` label of the metric and the logs. See [Recover a device in error](#recover-a-device-in-error). |
| Device stays `IN_ERROR` after the problem is fixed | The error was found by the failed pod watcher, which keeps it until the health checker pod restarts. Errors from the other checks clear at the next check. | Check the `source` label of the metric. If it is `log`, follow [Recover a device in error](#recover-a-device-in-error). Otherwise wait for the next check and confirm that the cause is really fixed. |
| Device is not offered and its state is `UNSPECIFIED` | Card management returned a status the health checker does not know, or it answered `na` for the card and strict mode is on. | Check the log for `has no state in card management`, and whether `CARDHEALTH_STRICT_NA` is set. See [Decide what card management status `na` means](#decide-what-card-management-status-na-means). |
| An override has no effect | The operator or health checker is older than 1.5.0; the ConfigMap is missing (the operator creates it when the health checker is enabled, and removes it with the policy); the key is not the exact node name; or the line was refused (for example the address of a VF, or a short address). | Check `oc get configmap spyre-health-override -n <operator-namespace> -o yaml`, the `node health override` warnings in the health checker log, and `spyre_health_override{mode="ignored"}`. See [Override the health of a node or a card](#override-the-health-of-a-node-or-a-card). |
| Device is not offered and its state is `OFFLINE`, `BOOTING`, or `SHUTTING_DOWN` | The card management health API reports that the card is not fully up. | Check the [card management](cardmgmt-guide.md) pod and its logs. The state returns to `ONLINE` by itself when card management reports the card online. |
| All devices show `IN_ERROR` after upgrading the card management health API to 0.0.5 | The health checker is older than 1.5.0 and does not know the status `online`. | Upgrade the health checker to 1.5.0 or later, or use health API 0.0.4. |
| Devices of tenant workloads flagged as in error without a real fault | The failed pod watcher trusts logs from every namespace. | Restrict it with `--failed-log-watcher-limit-namespaces`. See [above](#restrict-the-failed-pod-watcher-to-trusted-namespaces). |
| No metrics in Prometheus | The Prometheus Operator is not installed or does not select the `ServiceMonitor`. | Check that `servicemonitor spyre-health-checker` exists and matches your Prometheus selector. |

## Reference

- [SpyreClusterPolicy Customization](cluster-policy-customization-guide.md)
- [Card Management](cardmgmt-guide.md)
- [Device Plugin](device-plugin-guide.md)
- [Daily Operation Guide](daily-operation-guide.md)
- [v1.4.0 release notes](../release-notes/v1.4.0.md), which introduce the reporter framework
- Source repository: `spyre-health-checker`, including its `docs/` (reporters, TLS, configuration) for developer-level detail
