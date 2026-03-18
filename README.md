# Kubernetes Hello Project

Projeto simples para demonstrar conhecimento básico em Kubernetes.

## Tecnologias

- Kubernetes
- kubectl
- kind
- Docker

## Funcionalidades

- Deployment com 2 réplicas
- Service para acesso interno
- ConfigMap para HTML
- Namespace isolado

## Como rodar

```bash
kind create cluster --name portfolio-cluster
kubectl apply -f k8s/app.yaml
kubectl port-forward svc/web-service 8080:80 -n portfolio-demo
