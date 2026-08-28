# LGTM stack

-kube-state-metrics

-add metrics api

-figure out prom config creation

- add queries, alerts
    increase(kube_pod_container_status_restarts_total[1h]) > 3
    p50,90,99 for loki s3 request durations
    loki build info

-logs dashboard for an app

- grafana mcp, analyze trends

-persistence for grafana

## Lessons learnt

get metric's source from the "job" label

sample dashboards select metrics from job kubernetes-nodes-cadvisor provided by prom chart for enabled node exporter pod

Prefer prometheus operator since many projects include ServiceMonitor, PrometheusRule and mixin dashboards specific to those CRDs

grafana operator on the other hand is less favorable as it lacks sidecars to load dashboards and datasources from configmaps created by loki/mimir charts. Use operator only to manage multiple instances in an enterprise setup with rbac, HA etc.
