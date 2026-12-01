# monitoring

The Grafana dashboards of **contabo-k3s**, the k3s cluster on Contabo (four amd64 nodes in the EU) that runs
[jithendar.com](https://jithendar.com/) and its projects. Every dashboard for every project lives here and reaches
Grafana through one workflow.

**Live:** https://jithendar.com/grafana/d/live-infrastructure (no sign-in; Cloudflare asks you to confirm you are human).

## Layout

| Path | Grafana | Who sees it |
|---|---|---|
| `dashboards/public/live-infrastructure.json` | org **Public**, General: the landing page | anyone |
| `dashboards/public/Platform/` | org Public, folder Platform: cluster, Istio, PostgreSQL, Valkey, runners, embeddings, observability stack | anyone |
| `dashboards/public/RAG/` | org Public, folder RAG: the shared RAG platform in namespace `rag` ([moks-rag](https://github.com/mrjithendar/moks-rag); written by `generators/rag/build.py`) | anyone |
| `dashboards/private/Jithendar.com/` | main org, folder Jithendar.com | signed in only |
| `dashboards/inactive/MOKS/` | not deployed: the MOKS SRE agent runs nowhere today (written by `generators/moks/build.py`; its docstring says how to bring them back) | nobody |
| `dashboards/inactive/RoboShop/` | not deployed: RoboShop does not run on the cluster today | nobody |

A dashboard's directory decides its org and folder, and its file name is its uid (`<uid>.json`), which also gives its
URL: `/grafana/d/<uid>`. Keep uids stable once a dashboard is public: links to it live in articles and posts.

## How a dashboard reaches Grafana

```
dashboards/<org>/<Folder>/<uid>.json
  └─ deploy.yml (push to main) ─ render_configmaps.py ─▶ ConfigMap dashboard-<uid>, namespace grafana-dashboards
                                                         label grafana_dashboard=1, annotation grafana_folder=<org>/<Folder>
       └─ Grafana's dashboard sidecar ─▶ /tmp/dashboards/<org>/<Folder>/<uid>.json
            └─ file provider "public" (org Public) or "private" (main org) ─▶ folder <Folder>, read-only
```

Grafana picks up a change within a minute, without a restart. Deleting a file here deletes its ConfigMap, and the
dashboard goes too. The Grafana side (sidecar, providers, the namespace and the deploy's ServiceAccount) is in
[k8s-deployments](https://github.com/mrjithendar/k8s-deployments): `minikube-infrastructure/grafana.tf` and
`deploy/minikube/observability/grafana/values.yaml`.

## Data sources

| uid | Type | Public org | Main org |
|---|---|---|---|
| `roboshop-prometheus` | Prometheus | yes | yes |
| `roboshop-loki` | Loki | yes | yes |
| `tempo` | Tempo (traces in R2; replaces `jaeger` once k8s-deployments' Tempo is on: on contabo-k3s, variables `TEMPO_R2_BUCKET`, `TEMPO_RETENTION` and secrets `TEMPO_R2_ACCESS_KEY_ID`, `TEMPO_R2_SECRET_ACCESS_KEY` of environment `contabo-k3s`). Until then the trace panels have no data source | no | yes |

Anyone who opens the public Grafana can run their own queries against Prometheus and Loki through Grafana's API, not
only the dashboards' queries (Grafana OSS cannot limit that). Loki holds the logs of every namespace, jithendar.com's
(with visitor addresses) included. Keeping the Jithendar.com dashboards private hides them, not those logs.

## Changing a dashboard

1. Edit it in Grafana (a copy: provisioned dashboards are read-only), then **Export → Export as JSON** with
   "Export the dashboard to use in another instance" off, so data sources keep their uids.
2. Save it as `dashboards/<org>/<Folder>/<uid>.json`. A new folder also needs a tag in `FOLDER_TAGS`
   (`scripts/dashboards.py`).
3. MOKS and RAG: edit `generators/moks/build.py` or `generators/rag/build.py`, never their JSON, then run the script.
   A new RAG component goes in `COMPONENTS` there; every panel follows.
4. Run:

   ```bash
   python3 scripts/format_dashboards.py    # the shared header: links, tags, read-only, one crosshair
   python3 scripts/check_dashboards.py     # uids, grid, data sources per org, variables, links
   python3 -m pytest -q tests              # needs pytest and PyYAML; k8s-deployments beside this checkout for some
   ```

5. Open a pull request. `check.yml` runs the same; merging deploys.

### Does it show data?

Static checks cannot tell. With port-forwards to the cluster, `scripts/audit_live.py` runs every query against the live
Prometheus and Loki and lists the panels that error, read a metric Prometheus never stored, or return nothing:

```bash
kubectl -n monitoring port-forward deploy/prometheus 19090:9090 &
kubectl -n monitoring port-forward svc/loki 13100:3100 &
python3 scripts/audit_live.py               # or: python3 scripts/audit_live.py platform-redis
```

Variables take their first value, so `rag-components` is audited for rag-api only; its internet panels are empty
there by design.

Empty is not always wrong: a panel of failures is empty while nothing fails, and a counter appears only after its
first event.

Volumes are k3s local-path storage (directories on a node's disk), which the kubelet does not measure: there is no
`kubelet_volume_stats_*`. Panels about a volume read the root disk of the node its pod runs on (cAdvisor,
`container_fs_*{id="/"}`).

## Deploying

`.github/workflows/deploy.yml` runs on every push to `main` that touches dashboards, generators or scripts, and by
hand (Actions → Deploy dashboards → Run workflow). It uses ServiceAccount
`grafana-dashboards/github-dashboards-deployer`, which may manage ConfigMaps in that namespace and nothing else.

The dashboards deploy to the Contabo k3s cluster. Its API only answers the administrators' addresses, so the job
reaches it through an SSH tunnel (`.github/actions/contabo-k3s-api`). The tunnel logs in as user `kube-tunnel`,
which can only forward to the API. Nothing is set by hand: once k8s-deployments has created that ServiceAccount on
the cluster, run mrjithendar/k8s-deployments → Actions → **Contabo k3s CI access** (`contabo-k3s/ci-access.yml`
there). It creates the ServiceAccount's token Secret (not Terraform's, so the token stays out of Terraform state)
and the GitHub environment `contabo-k3s` here (deployments from `main` only). It then stores
`CONTABO_K3S_SSH_KEY`, `CONTABO_K3S_SSH_HOST`, `CONTABO_K3S_CA_DATA` and `CONTABO_K3S_DASHBOARDS_TOKEN` there. Until
then the workflow checks and renders, then stops with a notice. `scripts/setup-ci-access.sh` is mk4's (`MK4_*`,
environment `mk4`).

## History

Until 2026-11-24 the dashboards lived in three repositories: Jithendar.com's in `jithendar.com/grafana/`, MOKS's in
`moks-sre-agent/deploy/grafana/` (copied by hand into k8s-deployments), and Platform and RoboShop's in
`k8s-deployments/deploy/minikube/observability/grafana/dashboards/`. Terraform rendered them into four ConfigMaps
and Grafana mounted each one.
