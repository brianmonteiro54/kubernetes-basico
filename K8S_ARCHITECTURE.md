# 🏗️ Arquitetura do Kubernetes

> Guia completo sobre a arquitetura interna do Kubernetes: Control Plane, Worker Nodes e comunicação entre componentes

---

## 📚 Índice

1. [Visão Geral](#visão-geral)
2. [Control Plane (Master)](#control-plane-master)
3. [Worker Nodes](#worker-nodes)
4. [Addons](#addons)
5. [Fluxo de Comunicação](#fluxo-de-comunicação)
6. [Diagrama Visual](#diagrama-visual)

---

## Visão Geral

Kubernetes é um sistema distribuído para orquestração de containers. A arquitetura é dividida em:

- **Control Plane (Master)**: Cérebro do cluster, gerencia o estado desejado
- **Worker Nodes**: Executam as cargas de trabalho (Pods)
- **etcd**: Banco de dados distribuído que armazena todo o estado do cluster

```
┌─────────────────────────────────────────────────────────────────┐
│                        CONTROL PLANE                             │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐          │
│  │  kube-api    │  │   etcd       │  │  scheduler   │          │
│  │   server     │  │ (key-value)  │  │              │          │
│  └──────────────┘  └──────────────┘  └──────────────┘          │
│  ┌──────────────┐  ┌──────────────┐                             │
│  │  controller  │  │    cloud     │                             │
│  │   manager    │  │  controller  │                             │
│  └──────────────┘  └──────────────┘                             │
└─────────────────────────────────────────────────────────────────┘
                              │
                    ┌─────────┴─────────┐
                    │                   │
┌───────────────────▼─────┐   ┌─────────▼───────────────┐
│     WORKER NODE 1       │   │     WORKER NODE 2       │
│  ┌──────────────────┐   │   │  ┌──────────────────┐   │
│  │     kubelet      │   │   │  │     kubelet      │   │
│  └──────────────────┘   │   │  └──────────────────┘   │
│  ┌──────────────────┐   │   │  ┌──────────────────┐   │
│  │   kube-proxy     │   │   │  │   kube-proxy     │   │
│  └──────────────────┘   │   │  └──────────────────┘   │
│  ┌──────────────────┐   │   │  ┌──────────────────┐   │
│  │  Container       │   │   │  │  Container       │   │
│  │   Runtime        │   │   │  │   Runtime        │   │
│  │  (containerd)    │   │   │  │  (containerd)    │   │
│  └──────────────────┘   │   │  └──────────────────┘   │
│                         │   │                         │
│  ┌──────┐  ┌──────┐    │   │  ┌──────┐  ┌──────┐    │
│  │ Pod1 │  │ Pod2 │    │   │  │ Pod3 │  │ Pod4 │    │
│  └──────┘  └──────┘    │   │  └──────┘  └──────┘    │
└─────────────────────────┘   └─────────────────────────┘
```

---

## Control Plane (Master)

O Control Plane é responsável por tomar decisões globais sobre o cluster e detectar/responder a eventos.

### 1. **kube-apiserver** 🌐

**O que é:** Frontend do Control Plane. Expõe a API REST do Kubernetes.

**Responsabilidades:**
- Ponto central de comunicação de todos os componentes
- Valida e processa requisições REST
- Única interface que fala diretamente com o etcd
- Implementa autenticação, autorização e admission control

**Como funciona:**
```bash
# Todo comando kubectl passa pelo API Server
kubectl get pods
# ↓
# HTTP GET para kube-apiserver
# ↓
# kube-apiserver consulta etcd
# ↓
# Retorna lista de pods
```


**Principais features:**
- Horizontal scaling (pode rodar múltiplas instâncias)
- Stateless (todo estado está no etcd)
- Suporta HTTPS/TLS
- Integração com RBAC, OIDC, Webhooks

**Comandos úteis:**
```bash
# Ver logs do API Server
kubectl -n kube-system logs kube-apiserver-<pod-name>

# Verificar saúde
kubectl get --raw='/healthz'

# Ver versão da API
kubectl api-versions
```

---

### 2. **etcd** 🗄️

**O que é:** Banco de dados distribuído key-value que armazena TODO o estado do cluster.

**O que armazena:**
- Configuração do cluster
- Estado de todos os recursos (Pods, Services, ConfigMaps, Secrets, etc.)
- Metadata e informações de rede
- Configurações de RBAC

**Características:**
- Consistente (usa protocolo Raft para consensus)
- Alta disponibilidade (quorum de 3, 5 ou 7 nodes em produção)
- Watch API (notifica mudanças em tempo real)
- Snapshot e backup integrados


**Como funciona:**
```
┌──────────────┐
│ kube-apiserver│
└───────┬──────┘
        │ READ/WRITE
        ▼
┌───────────────┐
│     etcd      │ ◄──► Raft Consensus
│  (key-value)  │ ◄──► etcd Peer 2
└───────────────┘ ◄──► etcd Peer 3
```

**Comandos úteis:**
```bash
# Fazer backup do etcd
ETCDCTL_API=3 etcdctl snapshot save backup.db

# Restaurar backup
ETCDCTL_API=3 etcdctl snapshot restore backup.db

# Ver membros do cluster etcd
ETCDCTL_API=3 etcdctl member list

# Ver dados (cuidado em produção!)
ETCDCTL_API=3 etcdctl get / --prefix --keys-only
```

**⚠️ Crítico:**
- Se o etcd cair, o cluster para de funcionar
- Faça backup regular do etcd em produção
- Use número ímpar de nodes (3, 5, 7) para quorum

---

### 3. **kube-scheduler** 📅

**O que é:** Decide em qual Node cada Pod será executado.

**Responsabilidades:**
- Observa Pods recém-criados sem Node atribuído
- Escolhe o melhor Node baseado em múltiplos critérios
- Atualiza o Pod no API Server com o Node selecionado


**Critérios de decisão:**

1. **Filtering (Predicates):**
   - Node tem recursos suficientes? (CPU, memória)
   - Node aceita o Pod? (taints/tolerations)
   - Volumes podem ser montados?
   - NodeSelector/NodeAffinity match?
   - Port conflicts?

2. **Scoring (Priorities):**
   - Distribuição de Pods (spread)
   - Uso de recursos (preferir nodes menos carregados)
   - Afinidade/Anti-afinidade
   - Image locality (imagem já está no node?)

**Fluxo de scheduling:**
```
① Pod criado (sem node)
      ↓
② Scheduler detecta (via watch)
      ↓
③ Filtra nodes viáveis
      ↓
④ Pontua nodes restantes
      ↓
⑤ Escolhe node com maior pontuação
      ↓
⑥ Atualiza Pod no API Server (bind)
      ↓
⑦ kubelet detecta e cria container
```

**Comandos úteis:**
```bash
# Ver eventos de scheduling
kubectl get events --sort-by='.lastTimestamp' | grep Scheduled

# Ver por que um Pod não foi scheduled
kubectl describe pod <pod-name> | grep -A 10 Events

# Forçar Pod em um Node específico
kubectl run nginx --image=nginx --overrides='{"spec":{"nodeName":"node-1"}}'
```


---

### 4. **kube-controller-manager** 🎛️

**O que é:** Executa múltiplos controladores que regulam o estado do cluster.

**Principais Controllers:**

#### **Node Controller**
- Monitora saúde dos Nodes
- Marca Nodes como NotReady após timeout
- Evict Pods de Nodes com falha

#### **Replication Controller / ReplicaSet Controller**
- Garante número correto de réplicas de Pods
- Cria ou deleta Pods conforme necessário

#### **Endpoints Controller**
- Popula objetos Endpoints (conecta Services a Pods)
- Atualiza quando Pods são criados/deletados

#### **Service Account & Token Controller**
- Cria ServiceAccounts padrão para namespaces
- Gera tokens de API para ServiceAccounts

#### **Deployment Controller**
- Gerencia atualizações declarativas de Deployments
- Controla rollout e rollback

**Como funciona (Control Loop):**
```
Loop infinito:
  ① Observa estado atual (via API Server)
  ② Compara com estado desejado
  ③ Se diferente, toma ação para reconciliar
  ④ Aguarda intervalo (default: 5s)
  ⑤ Repete
```


**Exemplo prático:**
```bash
# Deployment deseja 3 réplicas
kubectl scale deployment nginx --replicas=3

# Replication Controller detecta
# - Estado atual: 1 Pod
# - Estado desejado: 3 Pods
# - Ação: Criar 2 novos Pods

# Um Pod morre
# - Controller detecta em ~5s
# - Cria novo Pod para manter 3 réplicas
```

**Comandos úteis:**
```bash
# Ver logs dos controllers
kubectl -n kube-system logs kube-controller-manager-<pod-name>

# Ver quais controllers estão rodando
kubectl -n kube-system get pods -l component=kube-controller-manager
```

---

### 5. **cloud-controller-manager** ☁️

**O que é:** Integra Kubernetes com APIs de cloud providers (AWS, GCP, Azure).

**Responsabilidades:**
- **Node Controller:** Verifica se nodes deletados na cloud foram removidos do cluster
- **Route Controller:** Configura rotas de rede na cloud
- **Service Controller:** Cria/atualiza Load Balancers da cloud
- **Volume Controller:** Cria/anexa/monta volumes da cloud

**Exemplo:**
```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-app
spec:
  type: LoadBalancer  # cloud-controller-manager cria ELB (AWS) ou ALB
  ports:
    - port: 80
```


**Nota:** Em clusters on-premise ou Docker Desktop, este componente não existe ou está desabilitado.

---

## Worker Nodes

Nodes executam containers e são gerenciados pelo Control Plane.

### 1. **kubelet** 🤖

**O que é:** Agente que roda em cada Node. Garante que os containers estão rodando conforme especificado.

**Responsabilidades:**
- Registra o Node no API Server
- Observa Pods atribuídos ao seu Node (via API Server)
- Inicia/para containers via Container Runtime (containerd, CRI-O)
- Monitora saúde dos Pods (liveness/readiness probes)
- Reporta status do Node e Pods ao API Server
- Monta volumes

**Como funciona:**
```
┌─────────────┐
│ API Server  │
└──────┬──────┘
       │ watch Pods (nodeName: node-1)
       ▼
┌─────────────┐
│   kubelet   │
│  (node-1)   │
└──────┬──────┘
       │ CRI (Container Runtime Interface)
       ▼
┌─────────────┐
│ containerd  │
└──────┬──────┘
       │ OCI (Open Container Initiative)
       ▼
┌─────────────┐
│  Containers │
└─────────────┘
```


**Fluxo de criação de Pod:**
```
① Scheduler atribui Pod ao Node
      ↓
② kubelet detecta novo Pod (via watch)
      ↓
③ kubelet puxa imagem (se necessário)
      ↓
④ kubelet cria container via containerd
      ↓
⑤ kubelet configura rede (CNI plugin)
      ↓
⑥ kubelet monta volumes
      ↓
⑦ kubelet inicia container
      ↓
⑧ kubelet monitora probes
      ↓
⑨ kubelet reporta status ao API Server
```

**Health Checks executados pelo kubelet:**
- **Liveness Probe:** Container está vivo? Se falhar, reinicia
- **Readiness Probe:** Container está pronto para receber tráfego? Se falhar, remove do Service
- **Startup Probe:** Container iniciou? Desabilita outras probes até passar

**Comandos úteis:**
```bash
# Ver logs do kubelet (systemd)
journalctl -u kubelet -f

# Ver configuração do kubelet
kubectl -n kube-system get cm kubelet-config -o yaml

# Ver certificados usados pelo kubelet
ls -la /var/lib/kubelet/pki/
```

**Configurações importantes:**
- `--pod-manifest-path`: Diretório para Pods estáticos
- `--max-pods`: Máximo de Pods por Node (default: 110)
- `--container-runtime-endpoint`: Socket do container runtime


---

### 2. **kube-proxy** 🌐

**O que é:** Proxy de rede que implementa o conceito de Service.

**Responsabilidades:**
- Mantém regras de rede em cada Node
- Permite comunicação de rede com Pods dentro/fora do cluster
- Implementa load balancing para Services
- Gerencia iptables/ipvs rules

**Modos de operação:**

#### **iptables mode (padrão)**
- Usa iptables para redirecionar tráfego
- Seleciona Pod aleatoriamente
- Baixa latência

#### **ipvs mode**
- Usa IPVS (IP Virtual Server) do kernel Linux
- Algoritmos de load balancing (round-robin, least connection, etc.)
- Melhor performance para muitos Services

#### **userspace mode (deprecated)**
- kube-proxy roda como proxy userspace
- Mais lento, usado apenas em sistemas antigos

**Como funciona (iptables mode):**
```
Cliente curl http://my-service:80
       ↓
iptables rule (gerenciada por kube-proxy)
       ↓
DNAT para IP do Pod (10.244.1.5:8080)
       ↓
Pod recebe requisição
```


**Exemplo de regra iptables:**
```bash
# Service: my-service (ClusterIP: 10.96.0.10:80)
# Pods: 10.244.1.5:8080, 10.244.2.7:8080

# Ver regras criadas pelo kube-proxy
sudo iptables -t nat -L KUBE-SERVICES | grep my-service

# Resultado (simplificado):
# -A KUBE-SERVICES -d 10.96.0.10/32 -p tcp -m tcp --dport 80 -j KUBE-SVC-XXX
# -A KUBE-SVC-XXX -m statistic --mode random --probability 0.5 -j KUBE-SEP-AAA
# -A KUBE-SVC-XXX -j KUBE-SEP-BBB
# -A KUBE-SEP-AAA -p tcp -j DNAT --to-destination 10.244.1.5:8080
# -A KUBE-SEP-BBB -p tcp -j DNAT --to-destination 10.244.2.7:8080
```

**Tipos de Service e kube-proxy:**

| Tipo | Como funciona |
|------|---------------|
| **ClusterIP** | kube-proxy cria iptables para IP virtual interno |
| **NodePort** | kube-proxy abre porta em TODOS os Nodes (30000-32767) |
| **LoadBalancer** | NodePort + cloud-controller-manager cria LB externo |
| **ExternalName** | Retorna CNAME DNS, sem proxy |

**Comandos úteis:**
```bash
# Ver modo do kube-proxy
kubectl -n kube-system logs kube-proxy-<pod-name> | grep "Using"

# Ver regras iptables
sudo iptables-save | grep KUBE

# Ver configuração do kube-proxy
kubectl -n kube-system get cm kube-proxy -o yaml
```


---

### 3. **Container Runtime** 🐳

**O que é:** Software responsável por rodar containers.

**Opções suportadas (via CRI - Container Runtime Interface):**

#### **containerd** (recomendado)
- Usado pelo Docker Desktop, k3s, GKE, EKS
- Leve e focado
- Graduado na CNCF

#### **CRI-O**
- Desenvolvido para Kubernetes
- Usado por OpenShift, alguns clusters bare-metal

#### **Docker Engine** (via dockershim - deprecated desde K8s 1.24)
- Docker agora usa containerd internamente

**Arquitetura CRI:**
```
┌─────────────┐
│   kubelet   │
└──────┬──────┘
       │ CRI gRPC
       ▼
┌─────────────┐
│ containerd  │
└──────┬──────┘
       │ OCI Runtime Spec
       ▼
┌─────────────┐
│    runc     │ (low-level runtime)
└──────┬──────┘
       │
       ▼
┌─────────────┐
│  Container  │
└─────────────┘
```

**Comandos úteis:**
```bash
# Listar containers (containerd)
sudo crictl ps

# Ver imagens (containerd)
sudo crictl images

# Logs de um container
sudo crictl logs <container-id>

# Inspecionar container
sudo crictl inspect <container-id>
```


---

## Addons

Componentes opcionais mas essenciais que estendem funcionalidades do cluster.

### 1. **CoreDNS** 🔍

**O que é:** Servidor DNS para descoberta de serviços dentro do cluster.

**Resolve:**
- Services: `my-service.default.svc.cluster.local` → ClusterIP
- Pods: `10-244-1-5.default.pod.cluster.local` → IP do Pod
- External names

**Como funciona:**
```bash
# Pod faz requisição
curl http://my-service

# CoreDNS resolve
my-service → my-service.default.svc.cluster.local → 10.96.0.10

# kube-proxy redireciona para Pod
10.96.0.10:80 → 10.244.1.5:8080
```

**Configuração (Corefile):**
```
.:53 {
    errors
    health
    ready
    kubernetes cluster.local in-addr.arpa ip6.arpa {
       pods insecure
       fallthrough in-addr.arpa ip6.arpa
    }
    forward . /etc/resolv.conf
    cache 30
    loop
    reload
    loadbalance
}
```


---

### 2. **CNI (Container Network Interface)** 🕸️

**O que é:** Plugin que configura networking entre Pods.

**Responsabilidades:**
- Atribuir IPs aos Pods
- Configurar rotas entre Nodes
- Implementar NetworkPolicies (firewall)

**Principais plugins:**

| Plugin | Características |
|--------|-----------------|
| **Calico** | NetworkPolicies, BGP routing, overlay/non-overlay |
| **Flannel** | Simples, overlay network (VXLAN) |
| **Weave** | Overlay, criptografia, multicast |
| **Cilium** | eBPF, alta performance, observabilidade |

**Como funciona:**
```
Pod criado
    ↓
kubelet chama CNI plugin
    ↓
CNI cria veth pair (virtual ethernet)
    ↓
Um lado no Pod, outro no Node
    ↓
CNI atribui IP ao Pod
    ↓
CNI configura rotas no Node
    ↓
Pod pode comunicar com outros Pods
```

**Comandos úteis:**
```bash
# Ver qual CNI está instalado
ls /etc/cni/net.d/

# Ver pods do CNI (exemplo: Calico)
kubectl -n kube-system get pods -l k8s-app=calico-node
```

---

### 3. **metrics-server** 📊

**O que é:** Coleta métricas de recursos (CPU, memória) dos Nodes e Pods.


**Usado por:**
- `kubectl top nodes/pods`
- Horizontal Pod Autoscaler (HPA)
- Vertical Pod Autoscaler (VPA)

**Como funciona:**
```
kubelet expõe métricas (/stats/summary)
        ↓
metrics-server coleta via Kubelet API
        ↓
metrics-server agrega e armazena (em memória)
        ↓
API Server expõe via Metrics API
        ↓
HPA / kubectl top consultam Metrics API
```

**Instalação:**
```bash
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml

# Docker Desktop: patch necessário
kubectl -n kube-system patch deployment metrics-server --type='json' \
  -p='[{"op":"add","path":"/spec/template/spec/containers/0/args/-","value":"--kubelet-insecure-tls"}]'
```

---

## Fluxo de Comunicação

### Criação de um Deployment (fluxo completo)

```
① Dev: kubectl apply -f deployment.yaml
        ↓
② kube-apiserver:
   - Valida YAML
   - Autentica usuário
   - Autoriza ação (RBAC)
   - Admission controllers (mutate/validate)
   - Salva no etcd
        ↓
③ Deployment Controller (controller-manager):
   - Detecta novo Deployment (via watch)
   - Cria ReplicaSet
        ↓
④ ReplicaSet Controller:
   - Detecta novo ReplicaSet
   - Cria Pods (3 réplicas)
        ↓
⑤ Scheduler:
   - Detecta Pods sem Node
   - Escolhe Nodes adequados
   - Atualiza Pods com nodeName
        ↓
⑥ kubelet (em cada Node selecionado):
   - Detecta Pod atribuído ao seu Node
   - Puxa imagem via containerd
   - Chama CNI para configurar rede
   - Cria containers
   - Monta volumes
   - Inicia containers
   - Executa probes
   - Reporta status ao API Server
        ↓
⑦ Endpoints Controller:
   - Detecta Pods Ready
   - Cria/atualiza Endpoints do Service
        ↓
⑧ kube-proxy (em cada Node):
   - Detecta novos Endpoints
   - Atualiza iptables/ipvs rules
        ↓
⑨ Service está acessível! 🎉
```

---

### Requisição HTTP para um Service

```
① Cliente: curl http://my-service:80
        ↓
② CoreDNS:
   - Resolve my-service → 10.96.0.10 (ClusterIP)
        ↓
③ kube-proxy (iptables):
   - Intercepta tráfego para 10.96.0.10:80
   - DNAT para IP de um Pod (10.244.1.5:8080)
        ↓
④ CNI:
   - Roteia pacote para o Node do Pod
        ↓
⑤ Pod:
   - Recebe requisição
   - Processa
   - Retorna resposta
        ↓
⑥ Resposta volta pelo caminho inverso
        ↓
⑦ Cliente recebe resposta 🎉
```


---

## Diagrama Visual

### Arquitetura Completa

```mermaid
graph TB
    subgraph ControlPlane["CONTROL PLANE"]
        API["kube-apiserver<br/>Port 6443"]
        ETCD["etcd<br/>Port 2379-2380"]
        SCHED["kube-scheduler"]
        CM["kube-controller-manager"]
        CCM["cloud-controller-manager"]
    end
    
    subgraph Node1["WORKER NODE 1"]
        KL1["kubelet"]
        KP1["kube-proxy"]
        CR1["containerd"]
        POD1A["Pod A"]
        POD1B["Pod B"]
    end
    
    subgraph Node2["WORKER NODE 2"]
        KL2["kubelet"]
        KP2["kube-proxy"]
        CR2["containerd"]
        POD2A["Pod C"]
        POD2B["Pod D"]
    end
    
    subgraph Addons["ADDONS"]
        DNS["CoreDNS"]
        CNI["CNI Plugin"]
        MS["metrics-server"]
    end
    
    API <--> ETCD
    API <--> SCHED
    API <--> CM
    API <--> CCM
    
    API <--> KL1
    API <--> KL2
    API <--> DNS
    API <--> MS
    
    KL1 --> CR1
    CR1 --> POD1A
    CR1 --> POD1B
    
    KL2 --> CR2
    CR2 --> POD2A
    CR2 --> POD2B
    
    KP1 -.-> POD1A
    KP1 -.-> POD1B
    KP2 -.-> POD2A
    KP2 -.-> POD2B
    
    CNI -.-> POD1A
    CNI -.-> POD1B
    CNI -.-> POD2A
    CNI -.-> POD2B
```


---

## Resumo dos Componentes

### Control Plane

| Componente | Função | Porta |
|------------|--------|-------|
| **kube-apiserver** | API REST, frontend do cluster | 6443 |
| **etcd** | Banco de dados distribuído | 2379-2380 |
| **kube-scheduler** | Decide onde Pods vão rodar | - |
| **kube-controller-manager** | Executa controllers (loops de controle) | - |
| **cloud-controller-manager** | Integração com cloud providers | - |

### Worker Node

| Componente | Função | Porta |
|------------|--------|-------|
| **kubelet** | Agente que gerencia Pods no Node | 10250 |
| **kube-proxy** | Proxy de rede para Services | - |
| **Container Runtime** | Executa containers (containerd, CRI-O) | - |

### Addons

| Componente | Função | Obrigatório? |
|------------|--------|--------------|
| **CoreDNS** | DNS para service discovery | Sim (prático) |
| **CNI Plugin** | Networking entre Pods | Sim |
| **metrics-server** | Coleta métricas de recursos | Não (mas essencial para HPA) |

---

## Portas Importantes

### Control Plane

- **6443**: kube-apiserver (HTTPS)
- **2379-2380**: etcd (client-server e peer-to-peer)
- **10257**: kube-controller-manager (health/metrics)
- **10259**: kube-scheduler (health/metrics)

### Worker Nodes

- **10250**: kubelet API
- **10256**: kube-proxy (health)
- **30000-32767**: NodePort range


---

## Comandos de Diagnóstico

### Verificar saúde do cluster

```bash
# Status geral dos componentes
kubectl get componentstatuses  # deprecated mas útil
kubectl get --raw='/healthz?verbose'

# Verificar nodes
kubectl get nodes
kubectl describe node <node-name>

# Verificar pods do sistema
kubectl -n kube-system get pods

# Ver eventos do cluster
kubectl get events --all-namespaces --sort-by='.lastTimestamp'
```

### Inspecionar componentes específicos

```bash
# API Server
kubectl -n kube-system logs kube-apiserver-<node-name>
kubectl cluster-info

# etcd
kubectl -n kube-system logs etcd-<node-name>
kubectl -n kube-system exec etcd-<node-name> -- etcdctl member list

# Scheduler
kubectl -n kube-system logs kube-scheduler-<node-name>

# Controller Manager
kubectl -n kube-system logs kube-controller-manager-<node-name>

# kubelet (via journalctl no Node)
journalctl -u kubelet -f

# kube-proxy
kubectl -n kube-system logs kube-proxy-<pod-name>

# CoreDNS
kubectl -n kube-system logs -l k8s-app=kube-dns

# metrics-server
kubectl -n kube-system logs -l k8s-app=metrics-server
kubectl top nodes
kubectl top pods --all-namespaces
```


---

## Principais Padrões de Design

### 1. **Reconciliation Loop (Control Loop)**

Todos os controllers seguem este padrão:

```go
for {
    estadoDesejado := lerEspecificacao()
    estadoAtual := observarRealidade()
    
    if estadoAtual != estadoDesejado {
        tomarAcaoParaReconciliar()
    }
    
    aguardar(5 * time.Second)
}
```

**Exemplo:**
- Deployment diz: "Quero 3 réplicas"
- ReplicaSet Controller vê: "Só tem 2 Pods"
- Ação: Criar 1 Pod

### 2. **Watch API**

Componentes não fazem polling, usam watch para receber notificações em tempo real:

```bash
# Exemplo: watch de Pods
kubectl get pods --watch

# Internamente, os controllers fazem:
watch := clientset.CoreV1().Pods(namespace).Watch(ctx, options)
for event := range watch.ResultChan() {
    switch event.Type {
    case watch.Added:
        // Pod criado
    case watch.Modified:
        // Pod atualizado
    case watch.Deleted:
        // Pod deletado
    }
}
```

### 3. **Declarativo vs Imperativo**

**Imperativo:** "Faça X, depois Y, depois Z"
```bash
kubectl run nginx --image=nginx
kubectl expose pod nginx --port=80
```

**Declarativo:** "Quero que o estado seja este"
```bash
kubectl apply -f deployment.yaml  # idempotente
```

Kubernetes prefere declarativo (GitOps, reconciliation loops).


---

## Alta Disponibilidade (HA)

### Control Plane HA

Para produção, rode múltiplas instâncias de cada componente:

```
┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐
│  MASTER NODE 1  │  │  MASTER NODE 2  │  │  MASTER NODE 3  │
│                 │  │                 │  │                 │
│  kube-apiserver │  │  kube-apiserver │  │  kube-apiserver │
│  (active)       │  │  (active)       │  │  (active)       │
│                 │  │                 │  │                 │
│  etcd (leader)  │  │  etcd (follower)│  │  etcd (follower)│
│                 │  │                 │  │                 │
│  scheduler      │  │  scheduler      │  │  scheduler      │
│  (leader)       │  │  (standby)      │  │  (standby)      │
│                 │  │                 │  │                 │
│  ctrl-mgr       │  │  ctrl-mgr       │  │  ctrl-mgr       │
│  (leader)       │  │  (standby)      │  │  (standby)      │
└─────────────────┘  └─────────────────┘  └─────────────────┘
         ▲                   ▲                   ▲
         └───────────────────┴───────────────────┘
                         │
                  Load Balancer
                    (port 6443)
```

**Leader Election:**
- Scheduler e Controller Manager usam leader election
- Apenas um ativo por vez (evita conflitos)
- Se o leader cair, outro assume (~15s)

**etcd Quorum:**
- 3 nodes: tolera 1 falha
- 5 nodes: tolera 2 falhas
- 7 nodes: tolera 3 falhas
- Fórmula: `(n-1)/2` falhas toleradas

---

## Segurança

### Autenticação (quem é você?)

- **Client Certificates**: Certificados X.509
- **Bearer Tokens**: ServiceAccount tokens
- **OIDC**: Integração com Google, Azure AD, Okta
- **Webhook**: Autenticação externa


### Autorização (o que você pode fazer?)

**RBAC (Role-Based Access Control)** - padrão atual

```yaml
# Role: define permissões
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-reader
rules:
- apiGroups: [""]
  resources: ["pods"]
  verbs: ["get", "list"]

---
# RoleBinding: atribui Role a usuário/grupo
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: read-pods
subjects:
- kind: User
  name: jose
roleRef:
  kind: Role
  name: pod-reader
```

### Admission Control (validação e mutação)

Plugins executados APÓS autenticação/autorização, ANTES de persistir no etcd:

**Validating Admission:**
- PodSecurityPolicy
- ResourceQuota
- LimitRanger

**Mutating Admission:**
- ServiceAccount injector (adiciona SA automaticamente)
- DefaultStorageClass (adiciona StorageClass padrão)

---

## Performance e Escalabilidade

### Limites por cluster (K8s 1.28)

| Recurso | Limite recomendado |
|---------|-------------------|
| Nodes | 5000 |
| Pods totais | 150000 |
| Pods por Node | 110 (default) |
| Containers por Pod | Sem limite (mas use poucos) |

### Dicas de otimização

1. **etcd:**
   - Use SSD
   - Monitore latência de disco (<10ms)
   - Compacte regularmente


2. **kube-apiserver:**
   - Use múltiplas instâncias (horizontal scaling)
   - Configure rate limiting
   - Use watch cache

3. **Networking:**
   - Use CNI com melhor performance (Cilium/Calico)
   - Configure ipvs mode no kube-proxy (melhor que iptables)

4. **Node:**
   - Ajuste `--max-pods` baseado em recursos
   - Use nodes menores e mais nodes (vs poucos nodes grandes)

---

## Glossário Rápido

| Termo | Definição |
|-------|-----------|
| **Control Plane** | Conjunto de componentes que gerenciam o cluster |
| **Worker Node** | Máquina que executa containers |
| **Pod** | Menor unidade deployável (1+ containers) |
| **kubelet** | Agente que roda em cada Node |
| **kube-proxy** | Gerencia regras de rede para Services |
| **etcd** | Banco de dados do cluster |
| **CRI** | Container Runtime Interface |
| **CNI** | Container Network Interface |
| **CSI** | Container Storage Interface |
| **Watch** | Mecanismo de notificação de mudanças |
| **Reconciliation** | Processo de alinhar estado atual com desejado |
| **Leader Election** | Apenas uma instância ativa de um controller |

---

## Recursos Adicionais

### Documentação Oficial
- [Kubernetes Docs - Architecture](https://kubernetes.io/docs/concepts/architecture/)
- [Kubernetes Components](https://kubernetes.io/docs/concepts/overview/components/)

### Livros Recomendados
- "Kubernetes: Up and Running" - Kelsey Hightower
- "Kubernetes in Action" - Marko Lukša
- "Programming Kubernetes" - Michael Hausenblas


### Cursos e Certificações
- **CKA** (Certified Kubernetes Administrator)
- **CKAD** (Certified Kubernetes Application Developer)
- **CKS** (Certified Kubernetes Security Specialist)

### Ferramentas de Aprendizado
- [Kubernetes Playground](https://labs.play-with-k8s.com/)
- [Katacoda Kubernetes Scenarios](https://www.katacoda.com/courses/kubernetes)
- [KillerCoda](https://killercoda.com/kubernetes)

---

## 🎓 Exercícios Práticos

### 1. Explorar componentes do Control Plane

```bash
# Ver todos os componentes do sistema
kubectl -n kube-system get pods

# Logs do API Server
kubectl -n kube-system logs kube-apiserver-<node-name> | head -50

# Ver configuração do scheduler
kubectl -n kube-system get cm kube-scheduler --export -o yaml
```

### 2. Testar comunicação entre componentes

```bash
# Criar Pod de teste
kubectl run test --image=nginx

# Observar eventos (scheduler, kubelet, etc.)
kubectl get events --sort-by='.lastTimestamp' | grep test

# Ver onde foi scheduled
kubectl get pod test -o wide

# Descrever (ver todo o fluxo)
kubectl describe pod test
```

### 3. Verificar regras do kube-proxy

```bash
# Criar service
kubectl expose pod test --port=80

# Ver endpoints criados
kubectl get endpoints test

# Ver regras iptables (SSH no node ou Docker Desktop)
sudo iptables-save | grep test
```

### 4. Testar DNS interno

```bash
# Criar Pod interativo
kubectl run debug -it --rm --image=busybox -- sh

# Dentro do Pod:
nslookup kubernetes.default
nslookup test.default.svc.cluster.local
wget -O- http://test
```

---

**🎉 Parabéns!** Você agora entende a arquitetura interna do Kubernetes, desde o Control Plane até o kubelet e kube-proxy nos Worker Nodes.

