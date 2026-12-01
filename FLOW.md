# Fluxo End-to-End da Demo

Este documento descreve o passo a passo operacional para construir, implantar e demonstrar o autoscaling da aplicação.

## Diagrama de Sequência do Fluxo

```mermaid
sequenceDiagram
    autonumber
    participant Dev
    participant Docker
    participant K8s
    participant Pod
    participant Svc
    participant HPA
    participant MS
    
    Note over Dev,Docker: FASE 1: BUILD LOCAL
    Dev->>Docker: docker build -t demo-app:local
    Docker-->>Dev: Image criada
    Dev->>Docker: docker run -p 8080:8080
    Docker->>Pod: Container rodando
    Dev->>Pod: curl localhost:8080/health
    Pod-->>Dev: 200 OK
    Dev->>Docker: CTRL+C
    
    Note over Dev,K8s: FASE 2: DEPLOY NO CLUSTER
    Dev->>K8s: kubectl apply -f k8s/
    K8s->>K8s: Criar ConfigMap e Secret
    K8s->>Pod: Criar Deployment com 2 replicas
    Pod->>Pod: readinessProbe GET /health
    Pod-->>K8s: Ready
    K8s->>Svc: Criar Service NodePort 30080
    Svc->>Pod: Registrar endpoints
    Note over Dev,Svc: macOS: kubectl port-forward
    
    Note over Dev,MS: FASE 3: INSTALAR METRICAS
    Dev->>K8s: kubectl apply metrics-server
    K8s->>MS: Instalar metrics-server
    Dev->>K8s: kubectl patch (kubelet-insecure-tls)
    MS->>Pod: Coletar metricas CPU e Memoria
    Dev->>MS: kubectl top pods
    MS-->>Dev: CPU: 10m, Mem: 50Mi
    
    Note over Dev,HPA: FASE 4: HABILITAR AUTOSCALING
    Dev->>K8s: kubectl apply -f k8s/hpa.yaml
    K8s->>HPA: Criar HPA (CPU 50%, 2-5 replicas)
    HPA->>MS: Consultar metricas
    MS-->>HPA: CPU atual: 10%
    Dev->>HPA: kubectl get hpa -w
    HPA-->>Dev: TARGETS: 10%/50%, REPLICAS: 2
    
    Note over Dev,HPA: FASE 5: TESTE DE CARGA
    Dev->>Pod: seq 2000 | xargs curl /cpu?ms=100
    Pod->>Pod: Processamento intensivo CPU
    MS->>HPA: CPU: 180% (media dos pods)
    HPA->>K8s: Scale UP para 5 replicas
    K8s->>Pod: Criar 3 novos Pods
    Pod->>Pod: readinessProbe /health
    Pod-->>Svc: Novos endpoints registrados
    Note over Pod,Svc: Carga distribuida entre 5 pods
    MS->>HPA: CPU: 40% (normalizado)
    
    Note over Dev,HPA: FASE 6: SCALE DOWN (apos 3 min)
    Note over Dev: Carga cessou
    MS->>HPA: CPU: 20%
    HPA->>K8s: Scale DOWN para 2 replicas
    K8s->>Pod: Terminar 3 Pods (graceful shutdown)
    Pod-->>Svc: Endpoints removidos
    Dev->>HPA: kubectl get hpa
    HPA-->>Dev: TARGETS: 20%/50%, REPLICAS: 2
```

## Visão Geral do Fluxo
1. Build da imagem Docker da aplicação Node.js.
2. Teste local do container (porta 8080).
3. Deploy no Kubernetes (Docker Desktop): Deployment, Service (NodePort), ConfigMap, Secret.
4. Instalação do metrics-server para habilitar métricas.
5. Aplicação do HPA (CPU-based, 2–5 réplicas, alvo 50%).
6. Geração de carga no endpoint `/cpu` para elevar o uso de CPU.
7. Observação do scale-out/scale-in pelo HPA.
8. Limpeza (cleanup) do ambiente.

## Passos Detalhados

### 1) Build Docker
```bash
docker build -t demo-app:local .
```

### 2) Teste local
```bash
docker run --rm -p 8080:8080 demo-app:local
# novo terminal
curl http://localhost:8080/health
curl http://localhost:8080/
# CTRL+C para encerrar
```

### 3) Deploy no Kubernetes (Docker Desktop)
Certifique-se de usar o contexto `docker-desktop`.
```bash
kubectl config use-context docker-desktop
```
Aplique os manifests essenciais:
```bash
kubectl apply -f k8s/configmap.yaml
kubectl apply -f k8s/secret.yaml
kubectl apply -f k8s/deployment.yaml
kubectl apply -f k8s/service.yaml
```
Valide:
```bash
kubectl get pods -l app=demo-app -w
kubectl get svc demo-app -o wide

# ⚠️ macOS: use port-forward para acessar o service
kubectl port-forward svc/demo-app 30080:80
# Em outro terminal:
curl http://localhost:30080/health
```

### 4) Instalar métricas (metrics-server)
```bash
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
kubectl -n kube-system patch deployment metrics-server --type='json' \
  -p='[{"op":"add","path":"/spec/template/spec/containers/0/args/-","value":"--kubelet-insecure-tls"}]'

kubectl -n kube-system rollout status deploy/metrics-server
kubectl top pods || echo "Sem metrics-server?"
```

### 5) Aplicar HPA
```bash
kubectl apply -f k8s/hpa.yaml
kubectl get hpa demo-app -w
```

### 6) Gerar carga (CPU)
Opção local (50 concorrentes, 2000 req):
```bash
seq 2000 | xargs -n1 -P50 -I{} curl -s "http://localhost:30080/cpu?ms=100" >/dev/null
```
Opção no cluster (por 60s):
```bash
kubectl run load --restart=Never --image=busybox -- \
  /bin/sh -c 'end=$((`date +%s`+60)); while [ `date +%s` -lt $end ]; do wget -q -O- http://demo-app.default.svc.cluster.local/cpu?ms=100 >/dev/null; done'
```

### 7) Observar o autoscaling
```bash
kubectl get hpa demo-app -w
kubectl get pods -l app=demo-app -w
kubectl top pods
```
A tendência esperada é aumento das réplicas até o limite do HPA quando a utilização de CPU ultrapassa a meta, e redução gradual quando a carga cessa.

### 8) Rollout e escala manual (opcional)
```bash
kubectl set env deploy/demo-app VERSION=v2
kubectl rollout status deploy/demo-app
kubectl scale deploy demo-app --replicas=2
```

### 9) Cleanup
```bash
kubectl delete -f k8s/hpa.yaml --ignore-not-found
kubectl delete -f k8s/ --ignore-not-found
kubectl delete -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml --ignore-not-found
docker image rm -f demo-app:local || true
```

## Critérios de Sucesso
- `kubectl top` retorna métricas de pods.
- `kubectl get hpa` mostra TARGETS variando e REPLICAS escalando (ex.: `cpu: 300%/50% -> 5 réplicas`).
- Serviço acessível via port-forward: `kubectl port-forward svc/demo-app 30080:80` (macOS) ou diretamente em `http://localhost:30080` (Linux).
