# Deploy de Aplicação Fullstack no Kubernetes

## Aluno
- Victor Henrique Santos Ferreira

## Objetivo do Projeto
Realizar o deploy completo de uma aplicação fullstack composta por Frontend (React + Nginx), Backend (API REST em Flask) e Banco de Dados (PostgreSQL) em um cluster Kubernetes (Kind), garantindo alta disponibilidade, isolamento por namespaces, configuração via ConfigMap e Secrets, persistência de dados com PVC e roteamento externo via NGINX Ingress Controller.

## Arquitetura da Solução
- **Namespace `database`:** Executa um `StatefulSet` do PostgreSQL 15 associado a um `PersistentVolumeClaim` (`postgres-pvc`) e um `Secret` (`postgres-secret`), exposto internamente pelo `Service` `postgres-service` na porta `5432`.
- **Namespace `app`:**
  - **Backend (`backend`):** `Deployment` com 2 réplicas da API Flask (`victor1hnq/backend:latest`) conectada ao banco via DNS interno (`postgres-service.database.svc.cluster.local`), utilizando `ConfigMap` e `Secret`, exposto pelo `Service` `backend-service` na porta `5000`.
  - **Frontend (`frontend`):** `Deployment` com 2 réplicas da interface React servida via Nginx (`victor1hnq/frontend:latest`), exposto pelo `Service` `frontend-service` na porta `80`.
  - **Ingress (`app-ingress`):** Roteia o tráfego HTTP do domínio `victor.local`, enviando `/` para o `frontend-service` e `/api` para o `backend-service`.

## Pré-requisitos
- Docker
- Kind
- `kubectl`

## Como Aplicar o Projeto

1. **Clone este repositório:**
   ```bash
   git clone https://github.com/vito-hnq/projeto-kube.git
   cd projeto-kube
   ```

2. **Crie o cluster Kind e instale o NGINX Ingress Controller:**
   ```bash
   kind create cluster --config kind-config.yaml
   kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/kind/deploy.yaml
   kubectl wait --namespace ingress-nginx --for=condition=ready pod --selector=app.kubernetes.io/component=controller --timeout=180s
   ```

3. **Aplique os manifestos Kubernetes:**
   ```bash
   kubectl apply -f namespace.yaml
   kubectl apply -f database/
   kubectl apply -f backend/
   kubectl apply -f frontend/
   kubectl apply -f ingress/
   ```

4. **Verifique o status dos recursos:**
   ```bash
   kubectl get pods,pvc -n database
   kubectl get pods,svc,ingress -n app
   ```

5. **Configure a resolução local do domínio:**
   Adicione a linha abaixo ao arquivo `/etc/hosts` (Linux/WSL) ou `C:\Windows\System32\drivers\etc\hosts` (Windows):
   ```text
   127.0.0.1 victor.local
   ```

## Endereço de Acesso
Após a inicialização dos Pods e configuração do arquivo `hosts`, acesse no navegador:
- **Aplicação Web (Frontend):** `http://victor.local`
- **Healthcheck da API (Backend):** `http://victor.local/api/health`
