# Experimental protocol (operational checklist)

How the baseline vs optimized experiments are run and measured, so every run is
done the same way. The optimizer only **recommends** limits; a human applies them.

## 1. Fixed parameters

| Parameter | Value | Why |
|---|---|---|
| Configurations | `baseline` (1.0 CPU / 512 MiB, `infra/baseline.env`), then `optimized` (`infra/optimized.env`, written by the optimizer) | Compare generous vs recommended limits |
| Load levels | `low` = 10 VUs, `high` = 100 VUs | Low = moderate load, high = CPU saturated at baseline |
| Request mix | 80% `/light`, 20% `/heavy?ms=50&mb=5` (fixed pattern) | Same work in every run |
| Run duration | 60 s (`DURATION` default) | Stable in validation runs |
| Repetitions | **5 per load level and configuration** (`--reps 5`) | High-load throughput varied 149-189 req/s across validation runs; 5 runs give a more reliable mean |
| Fresh container | Recreated before every run (`--force-recreate`) | Memory is not released after load; a fresh container makes runs comparable |
| Wait before load | 10 s after the container is healthy | Container ready, Prometheus has new samples |
| Warm-up | **None excluded**: the whole 60 s is measured | Both configurations have the same start, so the comparison stays fair (see limitations) |
| Cool-down | None extra (recreating the container resets it) | |
| Order | low 1..5, then high 1..5, for each configuration | Same order as `run_experiments.py` |

## 2. Environment (record it with the results)

| Component | Version / setting |
|---|---|
| Host | Windows 11, Docker Desktop (WSL2), Docker Engine 29.1.3 |
| cAdvisor | `ghcr.io/google/cadvisor:v0.57.0` (v0.49.1 cannot talk to Engine 29) |
| Prometheus | v2.54.1, scrape every 5 s, `track_timestamps_staleness: true` on the cadvisor job |
| Grafana | 11.2.0, dashboard `monitoring/grafana/dashboards/resource-optimization.json` |
| k6 | v2.4.0 |

## 3. Procedure

1. **Pre-flight checks**
   - `docker ps`: `demo-app` healthy, `cadvisor` image is v0.57.0.
   - http://localhost:9090/targets: `app` and `cadvisor` are UP.
   - Query `count(container_memory_working_set_bytes{name="demo-app"})` returns `1`.
   - After any `docker restart prometheus`, wait 5 minutes before a run.
2. **Baseline runs**: `python experiments/run_experiments.py --config baseline --reps 5`
3. **Recommendation**: run `optimizer/optimizer.py` on a Prometheus window that
   **contains the baseline high-load runs** (memory peaks at high load).
4. **Human review**: read `optimizer/recommendations.md`, then decide to apply `infra/optimized.env`.
5. **Optimized runs**: `python experiments/run_experiments.py --config optimized --reps 5`
6. **Evidence**: keep `experiments/results/results.csv` unedited; take dashboard
   screenshots (Last 5 minutes) for one low and one high run of each configuration.

## 4. How each metric is obtained

| Metric | Source | Query / field | Unit | Per run |
|---|---|---|---|---|
| CPU usage | cAdvisor -> Prometheus | `rate(container_cpu_usage_seconds_total{name="demo-app"}[30s])` | cores, % of limit | average over the run |
| Memory working set | cAdvisor -> Prometheus | `container_memory_working_set_bytes{name="demo-app"}` | MiB (1024²) | average over the run |
| CPU throttling | cAdvisor -> Prometheus | throttled periods / periods (`container_cpu_cfs_*`) | % of 100 ms periods | dashboard (interpretation) |
| p95 latency | k6 summary | `http_req_duration` p(95) | ms | whole run |
| p95 per route | app `/metrics` -> Prometheus | `app_request_duration_seconds` histogram | ms | dashboard (interpretation) |
| Throughput | k6 summary | `http_reqs` rate | req/s | whole run |
| Error rate | k6 summary | `http_req_failed` | % | whole run |
| Restarts | Docker | `docker inspect -f {{.RestartCount}}` | count | after the run |
| Deployment duration | `run_experiments.py` timer | `docker compose up -d --wait` | s | per run |

`/health` (Docker healthcheck) is excluded from app-side latency and throughput.

## 5. Reporting rules

- Per configuration and load level: **mean ± standard deviation** and **min-max** over the 5 runs.
- Stability criterion (chosen by the team, not a standard): coefficient of variation
  (std / mean) **below 10%**.
- Optimization is successful if limits go down **without** degrading p95, throughput,
  error rate and restarts. Rising throttling means the CPU limit is too tight.
- Only real measurements; never edit `results.csv` by hand.

## 6. Known limitations

- **Start of each run**: all VUs send `/heavy` on their first iteration, so the first
  seconds are slower. Not excluded (decision above); it affects both configurations equally.
- **Closed workload**: each VU waits for its response, so throughput drops when the app slows down.
- **High load saturates the CPU** at baseline (usage = limit, throttling ~98%); throughput varies more there.
- **Python GIL**: the app cannot use much more than one core, whatever the limit.
- **Two p95 sources**: k6 (client side, exact, whole run) vs Prometheus (server side,
  histogram estimate, 30 s window). Results use k6; Prometheus is used for the per-route view.
- **Memory depends on load** (~86 MiB low vs ~250 MiB high in validation) and stays
  high after load until the container is recreated.

## 7. Open point for the experiments owner

`run_experiments.py` recreates the **whole** stack before each run, including
Prometheus, which has no volume: its history is erased every run. The optimizer
(30-minute window) would then only see the last run. Fix before the real
experiments, either by recreating only the app (`... --wait app`; note this changes
what `deploy_duration_s` measures) or by giving Prometheus a volume (infra owner).

## 8. Validation summary (baseline, before the real experiments)

Manual validation runs (not experiment results; Prometheus values are single snapshots):

| Load | Errors | Throughput (k6) | p95 (k6) | CPU | Memory |
|---|---|---|---|---|---|
| low | 0% | 66-68 req/s | 131-160 ms | 0.61-0.64 cores | 83-88 MiB |
| high | 0% | 149-189 req/s | 1.35-1.59 s | ~1.0 core (limit) | 244-254 MiB |
