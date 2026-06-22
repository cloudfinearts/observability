SHELL := /bin/bash

CLUSTER_NAME    ?= kafka-strimzi
NAMESPACE       ?= monitoring
KAFKA_NAMESPACE ?= kafka

# Pinned chart versions (resolve newer ones with `helm search repo <chart>`)
KPS_VERSION     ?= 86.3.2
LOKI_VERSION    ?= 7.0.0
STRIMZI_VERSION ?= 1.0.1
OTEL_VERSION    ?= 0.158.2

# kind uses podman on this machine
export KIND_EXPERIMENTAL_PROVIDER = podman

KUBECTL = kubectl --context kind-$(CLUSTER_NAME)
HELM    = helm --kube-context kind-$(CLUSTER_NAME)

.PHONY: all cluster prometheus loki strimzi otel port-forward destroy

## Bootstrap everything in order
all: cluster prometheus loki strimzi otel

## Create the 2-node kind cluster
cluster:
	kind create cluster \
	  --name $(CLUSTER_NAME) \
	  --config kind/cluster.yaml

## Install kube-prometheus-stack (Prometheus, Alertmanager, Grafana, exporters)
prometheus:
	$(HELM) repo add prometheus-community https://prometheus-community.github.io/helm-charts
	$(HELM) repo update prometheus-community
	$(HELM) upgrade --install kube-prometheus-stack \
	  prometheus-community/kube-prometheus-stack \
	  --version $(KPS_VERSION) \
	  --namespace $(NAMESPACE) \
	  --create-namespace \
	  --values kube-prometheus-stack/values.yaml \
	  --wait

## Install Loki (single-binary, filesystem storage)
loki:
	$(HELM) repo add grafana https://grafana.github.io/helm-charts
	$(HELM) repo update grafana
	$(HELM) upgrade --install loki grafana/loki \
	  --version $(LOKI_VERSION) \
	  --namespace $(NAMESPACE) \
	  --create-namespace \
	  --values loki/values.yaml \
	  --wait

## Install the Strimzi Kafka operator (operator only — no Kafka CRs)
strimzi:
	$(HELM) repo add strimzi https://strimzi.io/charts/
	$(HELM) repo update strimzi
	$(HELM) upgrade --install strimzi-kafka-operator \
	  strimzi/strimzi-kafka-operator \
	  --version $(STRIMZI_VERSION) \
	  --namespace $(KAFKA_NAMESPACE) \
	  --create-namespace \
	  --wait

## Install the OpenTelemetry Collector (logs -> Loki, metrics -> Prometheus)
otel:
	$(HELM) repo add open-telemetry https://open-telemetry.github.io/opentelemetry-helm-charts
	$(HELM) repo update open-telemetry
	$(HELM) upgrade --install opentelemetry-collector \
	  open-telemetry/opentelemetry-collector \
	  --version $(OTEL_VERSION) \
	  --namespace $(NAMESPACE) \
	  --create-namespace \
	  --values otel/values.yaml \
	  --wait

## Tear down the cluster entirely
destroy:
	kind delete cluster --name $(CLUSTER_NAME)
