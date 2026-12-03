# VMware Licenses Exporter

A **VMware vSphere** license exporter for the Prometheus/Grafana stack. It polls the
vCenter `LicenseManager` for one or more vCenters and normalizes capacity/usage/expiration data into the shared `license_` Prometheus schema,
exposed via **both** a Prometheus `/metrics` endpoint and an OTLP metric push, fed from a
single shared snapshot.

Part of the `licenses_exporter` family, built on
[`licenses-exporter-core`](https://github.com/fjacquet/licenses-exporter-core); see
[ADR-0001](adr/0001-consume-core-retain-govmomi.md).

## Metrics

One `license_` prefix is shared across the family; vendors are distinguished by labels:
`license_seats_total`, `license_seats_used`, `license_expiration_timestamp_seconds`,
`license_up`, `license_collector_last_success_timestamp_seconds`,
`license_scrape_duration_seconds` and `license_build_info`.

Raw facts only: unlimited or perpetual entitlements omit the sample rather than emit a
`0`/`9999` sentinel, and expiry or compliance verdicts are derived in PromQL. See the
[Metrics Reference](metrics.md) for details.

## Quick start

```bash
make cli
./bin/vmware_licenses_exporter --config config.yaml
# metrics: http://localhost:9106/metrics   health: http://localhost:9106/health
# probes:  http://localhost:9106/livez     http://localhost:9106/readyz
```

`--once --debug` runs a single collection cycle and dumps every sample instead of serving.

The collector is toggled in `config.yaml` (`vmware.enabled`). Secrets are `${ENV}`
placeholders inside `config.yaml` (or `passwordFile` for file-based secrets).

## Required permissions

The collector authenticates as a configured vCenter account, calls `LicenseManager.List`,
then logs out, once per collection cycle. Use a dedicated read-only account granted only
the `Global.Licenses` privilege plus the minimal `Sessions` privileges needed to log in and
out. No inventory, VM or configuration privileges are required.

## Demo stack

```bash
docker compose up
```

Brings up the exporter (`:9106`), Prometheus and Grafana, auto-provisioned. See
[Deployment › Docker](deployment/docker.md) and [Dashboards](dashboards.md).

![Enterprise Licenses — Overview dashboard](images/licenses-overview.png)
