# mw-monitoring

Telemetry stack for my personal GKE cluster - Prometheus + Grafana + other bits to get useful data out of this.

I've deliberately used [CoreOS' Prometheus Operator](https://github.com/coreos/prometheus-operator) as I recognise how useful this is, but stopped short of deploying the full [CoreOS kube-prometheus stack](https://github.com/coreos/kube-prometheus) as - great concept though it is - I want to learn about how this stuff hangs together.

---

## Prometheus

This uses the [CoreOS Prometheus Operator](https://github.com/coreos/prometheus-operator/blob/master/bundle.yaml) and tweaked (namespace, resources, labels). Had to add `--config-reloader-cpu=20m` to fit it on my tiny cluster! There is no equivalent for the prometheus-config-reloader in the current Operator sadly, but just setting it for config-reloader was sufficient to get me up and running.

### Install

The operator CRDs are installed from a different repo as the `ServiceMonitor` resource needs to exist for several other pipelines to work successfully.

`Prometheus` itself is defined in (`./prometheus/`). I skimped on a dedicated `StorageClass` to save myself a few quid.

When this is up and running, you should be able to `kubectl port-forward svc/prometheus-operated 9090:9090` and then hit `http://localhost:9090/` and see one of the Promethei.

## Alert Manager

When this is up and running, you should be able to `kubectl port-forward svc/alertmanager-operated 9093:9093` and then hit `http://localhost:9093/` and see one of the Promethei.

### Authentication

> _Currently disabled it, as use the UI so rarely that port-forwarded is acceptable for me_

Basic Auth has been replaced with Google's Identity Aware Proxy across my shared `Gateway`. If looking for that config, look at commits before October 2023.

> Note: The advice to use `BackendConfig` is wrong - this is not GA yet, and we continue to use `GCPBackendPolicy` in the meantime

Set up has been done manually for now - may revisit this later:

- Enable IAP via the Console
- Find the Backend Service for this workload in the IAP panel and toggle IAP to On
- Go into the Settings for the now-enabled IAP resource and Configure the OAuth consent screen (External)
- Go into the Settings for the now-enabled IAP resource again and choose Custom Credentials, and let Google auto-generate them. Download the client ID and secret value
- Replace the Client ID in the AlertManager secret with the new value: `gcloud secrets versions access latest --secret=alert-manager > secret.txt`, update, then `cat secret.txt | gcloud secrets versions add alert-manager --data-file=-`
- Create the Kubernetes Secret with `kubectl create secret generic iap-client --from-file=iap-secret.txt -n=metrics`. The file should contain just the client secret with no new line at the end
- Re-run the pipeline

### Testing Alerts

The `always-firing` alert is helpful for testing - taking a copy of it and changing its receiver for example. I've found that editing the AlertManager config to define a new receiver block with a much shorter repeat interval to be the best approach for me:

```yaml
      - receiver: testing
        group_by: [group]
        repeat_interval: 1m
        group_interval: 1m
        matchers:
        - receiver="testing"
```

... then configuring an appropriate receiver matching that name to test with.

There is also a `./fire-test-alert.sh` script which is occasionally useful - and needs port-forwarding to AlertManager to work.

## Grafana

Is installed via an operator - see `./grafana-operator/generate-manifest.sh`. We apply the raw manifest generated locally via `helm template`.

... then CI takes care of the deployment via kustomize. The operator is deployed in namespaced mode, meaning any grafana resources (including dashboards) are only looked for in the `grafana` namespace.

---

### To Do

- [x] Grafana Operator
- [ ] Controller to generate ServiceMonitors for apps
- [ ] remove servicemonitors from other repos
- [x] ensure secret part of project migration
- [x] AlertManager access via ingress with auth
- [x] A default alert handler for no routes
  - [ ] Tests for this!
  - [ ] Dashboard for it being called
- [ ] Alerts for:
  - [x] Pods not scheduled
  - [x] Crash Loop Backoff
  - [ ] 404
  - [ ] 5xx
  - [x] Velero backup failed
  - [-] _No longer using cert-manager_ Certs about to expire
  - [ ] High latency alert
  - [ ] OOMKill
  - [ ] PV Filling
- [x] Slack integration
- [ ] Slack integration improvements to formatting - own app?
- [ ] Dashboard links for all alerts
- [ ] Grafana login through Google Account
- [ ] Remove the old terraformed stuff

### Maybe To Do

- [ ] Grafana plugins experimentation
- [ ] [Stackdriver](https://grafana.com/docs/grafana/v6.5/features/datasources/stackdriver/)
