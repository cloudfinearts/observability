SHELL := /bin/bash

CLUSTER_NAME     ?= lgtm
NAMESPACE        ?= monitoring

ifdef USE_EXISTING
  KUBE_CONTEXT ?= $(shell kubectl config current-context)
else
  KIND_MODE    := 1
  KUBE_CONTEXT ?= kind-$(CLUSTER_NAME)
endif

KUBECTL = kubectl --context $(KUBE_CONTEXT)
HELM    = helm --kube-context $(KUBE_CONTEXT)

.PHONY: all cluster grafana eso eso-secret stack collectors metrics-server destroy \
        demo podinfo podinfo-load otel-demo loki-dashboards

## Bootstrap everything in order
all: cluster grafana collectors stack metrics-server

## Create the kind cluster (skips if it already exists)
cluster:
ifdef KIND_MODE
	@if kind get clusters | grep -qx "$(CLUSTER_NAME)"; then \
	  echo "cluster $(CLUSTER_NAME) already exists, skipping"; \
	else \
	  kind create cluster \
	    --name $(CLUSTER_NAME) \
	    --config kind/cluster.yaml; \
	fi
else
	@echo "USE_EXISTING set — targeting existing context '$(KUBE_CONTEXT)' (no kind create)"
	@$(KUBECTL) cluster-info >/dev/null 2>&1 || { \
	  echo "ERROR: cannot reach cluster context '$(KUBE_CONTEXT)'"; \
	  echo "       set KUBE_CONTEXT=<ctx> or check 'kubectl config get-contexts'"; \
	  exit 1; }
endif

# Operator is preferable only when running multiple instances and leveraging many Grafana CRDs
# Operator does not provide sidecar to auto-discover dashboards and datasources
grafana:
	$(HELM) upgrade --install grafana oci://ghcr.io/grafana-community/helm-charts/grafana \
	  --namespace $(NAMESPACE) \
	  --create-namespace \
	  --values grafana/values.yaml \
	  --timeout 10m \
	  --wait

	# loki dashboards exceed last-applied-config limit, SSA tracks ownership in managedFields
	$(KUBECTL) apply --server-side --force-conflicts -k grafana/

## Create the ESO bootstrap secret holding the static IAM keys ESO uses to
## authenticate to AWS Secrets Manager (skips if it already exists)
# eso-secret:
# 	@if $(KUBECTL) get secret eso-aws-creds -n $(NAMESPACE) \
# 	      --ignore-not-found -o name | grep -q .; then \
# 	  echo "eso-aws-creds already exists, skipping"; \
# 	else \
# 	  echo "Creating ESO bootstrap secret ..."; \
# 	  read -p "ESO AWS_ACCESS_KEY_ID: " key; \
# 	  read -sp "ESO AWS_SECRET_ACCESS_KEY: " secret; echo; \
# 	  $(KUBECTL) create secret generic eso-aws-creds \
# 	    -n $(NAMESPACE) \
# 	    --from-literal=access-key-id=$$key \
# 	    --from-literal=secret-access-key=$$secret; \
# 	fi

## Install External Secrets Operator and wire AWS Secrets Manager into the
## aws-credentials secret consumed by Loki and Mimir (CRDs install by default)
# eso: eso-secret
# 	$(HELM) repo add external-secrets https://charts.external-secrets.io
# 	$(HELM) repo update external-secrets
# 	$(HELM) upgrade --install external-secrets \
# 	  external-secrets/external-secrets \
# 	  --namespace external-secrets \
# 	  --create-namespace \
# 	  --wait
# 	$(KUBECTL) apply -f external-secrets/secret-store.yaml
# 	$(KUBECTL) apply -f external-secrets/external-secret.yaml
# 	$(KUBECTL) wait --for=condition=Ready \
# 	  externalsecret/aws-credentials \
# 	  -n $(NAMESPACE) \
# 	  --timeout=120s

k8s-creds-secret:
	@if $(KUBECTL) get secret aws-credentials -n $(NAMESPACE) \
	      --ignore-not-found -o name | grep -q .; then \
	  echo "aws-credentials already exists, skipping"; \
	else \
	  echo "Creating AWS credentials secret ..."; \
	  read -p "AWS_ACCESS_KEY_ID: " key; \
	  read -sp "AWS_SECRET_ACCESS_KEY: " secret; echo; \
	  $(KUBECTL) create secret generic aws-credentials \
	    -n $(NAMESPACE) \
	    --from-literal=AWS_ACCESS_KEY_ID=$$key \
	    --from-literal=AWS_SECRET_ACCESS_KEY=$$secret; \
	fi

## Install Loki and Mimir (Tempo deferred — re-add when needed)
stack: k8s-creds-secret
	$(HELM) repo add grafana https://grafana.github.io/helm-charts
	$(HELM) repo update grafana
	$(HELM) upgrade --install loki grafana/loki \
	  --namespace $(NAMESPACE) \
	  --values loki/values.yaml \
	  --wait
	$(HELM) upgrade --install mimir grafana/mimir-distributed \
	  --namespace $(NAMESPACE) \
	  --values mimir/values.yaml \
	  --wait
#	$(HELM) upgrade --install tempo grafana/tempo-distributed \
#	  --namespace $(NAMESPACE) \
#	  --values tempo/values.yaml \
#	  --wait

## Deploy Fluent Bit (logs → Loki) and Prometheus (metrics → Mimir)
collectors:
	$(HELM) repo add fluent      https://fluent.github.io/helm-charts
	$(HELM) repo add prometheus  https://prometheus-community.github.io/helm-charts
	$(HELM) repo update fluent prometheus
	$(HELM) upgrade --install fluent-bit fluent/fluent-bit \
	  --namespace $(NAMESPACE) \
	  --values fluent-bit/values.yaml \
	  --wait

# using operator to support e.g. loki chart providing ServiceMonitor for scrape targets
# treat as metrics stack 
	$(HELM) upgrade --install kube-prometheus-stack prometheus/kube-prometheus-stack \
	  --namespace $(NAMESPACE) \
	  --values kube-prometheus-stack/values.yaml \
	  --wait

# enable kubectl top and HPA
metrics-server:
	$(HELM) repo add metrics-server https://kubernetes-sigs.github.io/metrics-server/
	$(HELM) repo update metrics-server
	$(HELM) upgrade --install metrics-server metrics-server/metrics-server \
	  --namespace kube-system \
	  --values metrics-server/values.yaml \
	  --wait

podinfo:
	$(HELM) upgrade --install backend oci://ghcr.io/stefanprodan/charts/podinfo \
	  --namespace demo-app \
	  --values podinfo/values.yaml \
 	  --values podinfo/backend-values.yaml \
	  --create-namespace \
	  --wait
	$(HELM) upgrade --install frontend oci://ghcr.io/stefanprodan/charts/podinfo \
	  --namespace demo-app \
	  --values podinfo/values.yaml \
	  --values podinfo/frontend-values.yaml \
	  --wait

podinfo-load:
	$(KUBECTL) run podinfo-load --rm -i --restart=Never --image=curlimages/curl -n $(NAMESPACE) -- \
	  sh -c 'while true; do \
	    curl -s -o /dev/null -XPOST http://frontend-podinfo.$(NAMESPACE):9898/echo -d load; \
	    curl -s -o /dev/null -XPOST http://backend-podinfo.$(NAMESPACE):9898/cache/k -d v; \
	    curl -s -o /dev/null http://backend-podinfo.$(NAMESPACE):9898/cache/k; \
	    for p in delay/0 delay/1 status/200 status/200 status/404 status/500; do \
	      curl -s -o /dev/null http://frontend-podinfo.$(NAMESPACE):9898/$$p; \
	    done; \
	  done'

destroy:
ifdef KIND_MODE
	kind delete cluster --name $(CLUSTER_NAME)
else
	@echo "USE_EXISTING set — refusing to delete existing cluster '$(KUBE_CONTEXT)'. No-op."
	@echo "Uninstall the deployed releases manually if desired (helm uninstall ...)."
endif
