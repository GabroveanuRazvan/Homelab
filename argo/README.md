# Argo-managed homelab resources

The repository uses the App-of-Apps pattern. The root `homelab` Application
watches `argo/applications/` and reconciles the child Argo CD Applications
defined there. Each child Application then watches its own directory under
`argo/workloads/`.

Current Applications:

- `homepage` watches `argo/workloads/homepage/`.
- `traefik-routes` watches `argo/workloads/traefik/`.
- `monitoring` renders the Prometheus Community `kube-prometheus-stack` Helm
  chart with values stored in `argo/values/monitoring/` and applies Grafana
  dashboard ConfigMaps from `argo/workloads/monitoring/`.
- `logging` renders the Loki and Alloy Helm charts with values stored in
  `argo/values/logging/`. Kustomize generates Alloy's ConfigMap from the
  standalone configuration in `argo/workloads/logging/`.
- `jellyfin` renders the official Jellyfin Helm chart, mounts the existing NAS
  media exports, and uses values stored in `argo/values/jellyfin/`.
- `arc-controller` installs the Actions Runner Controller and its CRDs in
  `arc-system`. `homelab-runners` defines an on-demand GitHub Actions runner
  scale set in `arc-runners`.

The root Application is bootstrapped or updated explicitly because its
manifest lives outside the directory it watches:

```bash
kubectl apply -f bootstrap/argocd/homelab.yaml
```

After the root exists, changes under `argo/applications/` and the child
workload directories are reconciled from Git by Argo CD.

## GitHub Actions runners

The `arc-controller` Application syncs automatically. The `homelab-runners`
Application is manually synced for initial setup. Wait for the controller to
be healthy, then create `arc-runners` and a Secret named `github-runner-auth`
there. Follow the [ARC authentication instructions](https://docs.github.com/en/actions/how-tos/manage-runners/use-actions-runner-controller/authenticate-to-the-api)
for a repository-scoped GitHub App or fine-grained PAT. The one-time VM runner
registration token is separate from ARC authentication.

Use a private repository for the cluster runner. Verify that the repository
in `githubConfigUrl` is private before syncing `homelab-runners` in Argo CD.
In a manually dispatched smoke test, set the job's `runs-on` to
`homelab-runners` and run `hostname`. Kubernetes can schedule runner pods on
any eligible node. Use workflow tools and images that support both `amd64`
and `arm64`. The scale set runs at most one job at a time and scales to zero
runner pods between jobs.

Grafana dashboards can be built in the UI and exported as V2 resource JSON.
Store exported dashboards as standalone JSON files under
`argo/workloads/monitoring/dashboards/`. The Kustomize configuration in that
workload directory generates ConfigMaps labeled `grafana_dashboard: "1"`,
which Grafana's dashboard sidecar loads. Keep an exported dashboard's
`metadata.name` when replacing its JSON file so the dashboard URL stays the
same. Commit UI edits back to the JSON file; later Git updates overwrite edits
saved only in Grafana.

## Router syslog

Alloy accepts RFC 3164 syslog from the ASUS TUF-AX3000 V2 through the
`alloy-syslog` UDP NodePort Service. Configure the router's remote log server
as `192.168.50.215` with port `30514`. Kubernetes forwards that endpoint to
Alloy on UDP port `1514`, and the resulting Loki streams use `job="router"`
and `device="tuf-ax3000-v2"` labels. Keep this endpoint accessible only from
the private LAN.

Use this selector for router dashboards to exclude Pi-hole entries that Loki
ingested before the Pi-hole relabel rules were deployed.

```logql
{job="router", device="tuf-ax3000-v2", application!="pihole"}
```

## Pi-hole DNS query logs

After Argo CD syncs the `logging` Application, apply the changes from
[`docker/pihole-compose.yaml`](../docker/pihole-compose.yaml) to the existing
Compose project on the Synology NAS. Keep the project's Pi-hole password and
settings mount. From the project directory, recreate the services with
`sudo docker compose -p pihole -f compose.yaml up -d`.

The forwarder tails new entries in `pihole.log` from a shared volume and sends
them through Docker's syslog driver to the same Alloy listener as the router.
Alloy maps the `pihole` syslog tag to `job="pihole"` and `device="synology"`.
The forwarder starts at the end of the file, and UDP delivery is best effort.

If the forwarder reports `No such file or directory`, make a fresh DNS lookup
through Pi-hole and check for the file in both containers. Both services must
mount the `pihole-logs` volume at `/var/log/pihole`. The Compose settings
enable query logging and set the log path explicitly.

```bash
for service in pihole pihole-log-forwarder; do
  sudo docker compose -p pihole -f compose.yaml exec "$service" ls -l /var/log/pihole/pihole.log
done
```

In Grafana Explore, select the Loki data source and run the following query.
The `application` label matches both historical and newly relabeled Pi-hole
entries. Make a fresh DNS lookup against Pi-hole to verify ingestion. Client
addresses and queried domains are in the log body and are subject to Loki's
retention.

```logql
{application="pihole"} |= "query["
```

## Node placement and HTTP routes

Required node-placement labels:

```bash
kubectl label node mini-pc homelab.io/storage-safe=true \
  homelab.io/jellyfin=true --overwrite
kubectl label node nas homelab.io/storage-safe=true --overwrite
```

Grafana and Prometheus use `homelab.io/storage-safe`; Jellyfin uses
`homelab.io/jellyfin`. These labels keep persistent and write-heavy workloads
off the Raspberry Pi SD cards without tainting the control-plane node.

Current HTTP routes:

- `http://argocd.home/`
- `http://traefik.home/dashboard/`
- `http://homepage.home/`
- `http://grafana.home/`
- `http://prometheus.home/`
- `http://jellyfin.home/`
- `http://rackpeek.home/`

The Homepage instance uses read-only Kubernetes permissions to discover
annotated Ingress and Traefik IngressRoute resources. Add `homepage.home` to
the local DNS server before opening it in a browser.

Do not commit plaintext credentials, tokens, private keys, or Kubernetes
Secrets containing real credentials to this directory.
