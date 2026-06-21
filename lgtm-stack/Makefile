SHELL := /bin/bash

CLUSTER_NAME     ?= lgtm
OPERATOR_VERSION ?= v5.15.1
NAMESPACE        ?= monitoring

# kind uses podman on this machine
export KIND_EXPERIMENTAL_PROVIDER = podman

KUBECTL = kubectl --context kind-$(CLUSTER_NAME)
HELM    = helm --kube-context kind-$(CLUSTER_NAME)

.PHONY: all cluster operator grafana eso eso-secret stack collectors metrics-server destroy

## Bootstrap everything in order
all: cluster operator grafana stack collectors metrics-server

## Create the kind cluster (skips if it already exists)
cluster:
	@if kind get clusters | grep -qx "$(CLUSTER_NAME)"; then \
	  echo "cluster $(CLUSTER_NAME) already exists, skipping"; \
	else \
	  kind create cluster \
	    --name $(CLUSTER_NAME) \
	    --config kind/cluster.yaml; \
	fi

## Install the Grafana Operator via Helm (OCI registry)
operator:
	$(HELM) upgrade --install grafana-operator \
	  oci://ghcr.io/grafana/helm-charts/grafana-operator \
	  --version $(OPERATOR_VERSION) \
	  --namespace $(NAMESPACE) \
	  --create-namespace \
	  --values grafana/operator-values.yaml \
	  --wait

## Deploy the Grafana instance, datasources, and dashboards
grafana:
	$(KUBECTL) apply -k grafana/

## Create the ESO bootstrap secret holding the static IAM keys ESO uses to
## authenticate to AWS Secrets Manager (skips if it already exists)
eso-secret:
	@if $(KUBECTL) get secret eso-aws-creds -n $(NAMESPACE) \
	      --ignore-not-found -o name | grep -q .; then \
	  echo "eso-aws-creds already exists, skipping"; \
	else \
	  echo "Creating ESO bootstrap secret ..."; \
	  read -p "ESO AWS_ACCESS_KEY_ID: " key; \
	  read -sp "ESO AWS_SECRET_ACCESS_KEY: " secret; echo; \
	  $(KUBECTL) create secret generic eso-aws-creds \
	    -n $(NAMESPACE) \
	    --from-literal=access-key-id=$$key \
	    --from-literal=secret-access-key=$$secret; \
	fi

## Install External Secrets Operator and wire AWS Secrets Manager into the
## aws-credentials secret consumed by Loki and Mimir (CRDs install by default)
eso: eso-secret
	$(HELM) repo add external-secrets https://charts.external-secrets.io
	$(HELM) repo update external-secrets
	$(HELM) upgrade --install external-secrets \
	  external-secrets/external-secrets \
	  --namespace external-secrets \
	  --create-namespace \
	  --wait
	$(KUBECTL) apply -f external-secrets/secret-store.yaml
	$(KUBECTL) apply -f external-secrets/external-secret.yaml
	$(KUBECTL) wait --for=condition=Ready \
	  externalsecret/aws-credentials \
	  -n $(NAMESPACE) \
	  --timeout=120s

## Install Loki and Mimir (Tempo deferred — re-add when needed)
stack: eso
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

	$(HELM) upgrade --install prometheus prometheus/prometheus \
	  --namespace $(NAMESPACE) \
	  --values prometheus/values.yaml \
	  --wait

# enable kubectl top and HPA
metrics-server:
	$(HELM) repo add metrics-server https://kubernetes-sigs.github.io/metrics-server/
	$(HELM) repo update metrics-server
	$(HELM) upgrade --install metrics-server metrics-server/metrics-server \
	  --namespace kube-system \
	  --values metrics-server/values.yaml \
	  --wait

## Tear down the cluster entirely
destroy:
	kind delete cluster --name $(CLUSTER_NAME)
