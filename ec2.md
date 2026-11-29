# Cluster na AWS (EC2 + kubeadm)

Cluster de lab com **1 control-plane `t3.small` + 2 workers `t3.micro`**, montado com kubeadm. Ligado só para estudar (cerca de 1 h por dia), custa por volta de **US$ 0,62 por mês** com o Free Tier da conta (750 h de `t3.micro`, 750 h de IPv4 público e 30 GB de EBS).

Preços on-demand em `us-east-1`, a conferir na [calculadora da AWS](https://calculator.aws) antes de subir.

## 1. Antes de tudo: alerta de gasto

Console da AWS → **Billing and Cost Management → Budgets → Create budget**:

- Template: **Zero spend budget** (avisa no primeiro centavo) ou **Monthly cost budget** de **US$ 1**
- E-mail para o alerta

Use sempre a mesma região: **`us-east-1` (N. Virginia)**.

## 2. Key pair (chave SSH)

**EC2 → Key Pairs → Create key pair**: nome `k8s-lab`, tipo ED25519, formato `.pem`. Salve no WSL e proteja:

```bash
mkdir -p ~/.ssh && mv /mnt/c/Users/Pichau/Downloads/k8s-lab.pem ~/.ssh/
chmod 400 ~/.ssh/k8s-lab.pem
```

## 3. Security Group

**EC2 → Security Groups → Create security group**, nome `k8s-lab`, na VPC padrão.

Inbound rules:

| Tipo | Porta | Origem | Para quê |
|---|---|---|---|
| SSH | 22 | **My IP** | acessar as instâncias |
| All traffic | todas | o próprio SG `k8s-lab` | os nodes conversarem entre si (API, kubelet, etcd, rede dos pods) |

A segunda regra se cria depois de salvar o SG (editar e escolher o próprio `sg-...` como origem). Não abra a 6443 para a internet: o acesso à API pelo PC é por túnel SSH ([passo 9](#9-kubectl-do-pc-opcional)).

> Se o seu IP de casa mudar, o SSH para de conectar. É só editar a regra 22 e escolher **My IP** de novo.

## 4. Criar as 3 instâncias

**EC2 → Launch instance**, uma vez para o control-plane e outra para os workers (com **Number of instances: 2**):

| | Control-plane | Workers |
|---|---|---|
| Nome | `k8s-cp` | `k8s-worker` |
| AMI | Ubuntu Server 24.04 LTS (**Free tier eligible**) | igual |
| Tipo | `t3.small` | `t3.micro` |
| Key pair | `k8s-lab` | `k8s-lab` |
| Rede | VPC padrão, **mesma subnet** nas 3 | igual |
| Auto-assign public IP | Enable | Enable |
| Security group | `k8s-lab` | `k8s-lab` |
| Disco | **10 GB gp3** | **10 GB gp3** |
| Advanced → Credit specification | **Standard** | **Standard** |

- **Mesma subnet:** tráfego entre zonas de disponibilidade diferentes é cobrado.
- **10 GB cada:** 3 x 10 = 30 GB, o limite do Free Tier.
- **Credit specification Standard:** no modo Unlimited (padrão das t3), CPU alta por muito tempo gera cobrança extra. No Standard a instância só fica mais lenta.

Anote o **IP público** (para o SSH) e o **IP privado** (o cluster usa esse) de cada uma.

```bash
ssh -i ~/.ssh/k8s-lab.pem ubuntu@<IP-publico>
```

## 5. Preparar os 3 nodes

Rodar **nas 3 instâncias**. Primeiro o nome de cada uma (`k8s-cp`, `k8s-w1`, `k8s-w2`):

```bash
sudo hostnamectl set-hostname k8s-cp
```

Depois, o mesmo bloco nas 3. Confira a versão estável atual em [kubernetes.io/releases](https://kubernetes.io/releases/) e ajuste o `K8S_VERSION`:

```bash
K8S_VERSION=v1.37

# swap desligado (o kubelet exige por padrão)
sudo swapoff -a
sudo sed -i '/ swap / s/^/#/' /etc/fstab

# módulos e rede do kernel para os containers
cat <<MOD | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
MOD
sudo modprobe overlay
sudo modprobe br_netfilter

cat <<SYS | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
SYS
sudo sysctl --system

# container runtime: containerd com cgroup do systemd
sudo apt-get update
sudo apt-get install -y containerd apt-transport-https ca-certificates curl gpg
sudo mkdir -p /etc/containerd
containerd config default | sudo tee /etc/containerd/config.toml > /dev/null
sudo sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml
sudo systemctl restart containerd
sudo systemctl enable containerd

# kubeadm, kubelet e kubectl
sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://pkgs.k8s.io/core:/stable:/${K8S_VERSION}/deb/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
echo "deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/${K8S_VERSION}/deb/ /" | sudo tee /etc/apt/sources.list.d/kubernetes.list
sudo apt-get update
sudo apt-get install -y kubelet kubeadm kubectl
sudo apt-mark hold kubelet kubeadm kubectl
sudo systemctl enable kubelet
```

O `apt-mark hold` impede que um `apt upgrade` atualize o Kubernetes sozinho. Upgrade de cluster se faz com `kubeadm upgrade`.

## 6. Iniciar o control-plane

Só no **`k8s-cp`**:

```bash
sudo kubeadm init \
  --pod-network-cidr=10.244.0.0/16 \
  --apiserver-cert-extra-sans=127.0.0.1
```

- `--pod-network-cidr`: faixa de IPs dos pods, a que o Flannel usa.
- `--apiserver-cert-extra-sans=127.0.0.1`: inclui `127.0.0.1` no certificado da API, para o túnel SSH do [passo 9](#9-kubectl-do-pc-opcional).

No fim, ele imprime um comando `kubeadm join ...`. **Copie**, é o que os workers usam.

Configurar o kubectl no próprio control-plane:

```bash
mkdir -p $HOME/.kube
sudo cp /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```

Instalar a rede dos pods (CNI Flannel):

```bash
kubectl apply -f https://github.com/flannel-io/flannel/releases/latest/download/kube-flannel.yml
kubectl get nodes        # k8s-cp passa para Ready em uns 30s
```

## 7. Juntar os workers

Nos **`k8s-w1`** e **`k8s-w2`**, o comando que o `init` imprimiu (com `sudo`):

```bash
sudo kubeadm join <IP-privado-do-cp>:6443 --token <token> --discovery-token-ca-cert-hash sha256:<hash>
```

Perdeu o comando ou passou de 24 h (o token expira)? Gere outro no control-plane:

```bash
sudo kubeadm token create --print-join-command
```

## 8. Conferir

No `k8s-cp`:

```bash
kubectl get nodes -o wide                    # 3 nodes Ready, com os IPs privados
kubectl get pods -n kube-system              # apiserver, etcd, scheduler, controller-manager, coredns, kube-proxy
kubectl get pods -n kube-flannel
ls /etc/kubernetes/manifests                 # os static pods do control-plane
kubectl create deployment web --image=nginx --replicas=3
kubectl get pods -o wide                     # pods espalhados nos workers
```

## 9. kubectl do PC (opcional)

Para usar o kubectl do WSL sem abrir a porta 6443, copie o kubeconfig e use um túnel SSH:

```bash
scp -i ~/.ssh/k8s-lab.pem ubuntu@<IP-publico-cp>:.kube/config ~/.kube/aws-lab
sed -i 's#server: https://.*:6443#server: https://127.0.0.1:6443#' ~/.kube/aws-lab
```

Toda vez que for usar, abra o túnel num terminal (e deixe aberto):

```bash
ssh -i ~/.ssh/k8s-lab.pem -N -L 6443:localhost:6443 ubuntu@<IP-publico-cp>
```

E em outro terminal:

```bash
KUBECONFIG=~/.kube/aws-lab kubectl get nodes
```

O kind não atrapalha: ele expõe a API dele numa porta aleatória do PC, não na 6443.

## Ligar e desligar (todo dia)

**Desligar ao terminar:** EC2 → selecionar as 3 → **Instance state → Stop instance**.

- Parada, a instância não cobra processamento nem IP público. O disco continua contando, mas os 30 GB estão no Free Tier.
- Use **Stop**, nunca **Terminate** (terminate apaga a instância e o disco).

**Ligar para estudar:** selecionar as 3 → **Start instance**.

- O **IP público muda** a cada start. Pegue o novo no console para o SSH e o túnel.
- O **IP privado não muda**, e é ele que o cluster usa. O kubelet sobe sozinho e o cluster volta em 1 ou 2 minutos.

## Apagar tudo (fim do lab)

1. EC2 → selecionar as 3 → **Terminate instance** (os discos vão junto).
2. Apagar o Security Group `k8s-lab` e o key pair.
3. Conferir em **EC2 → Elastic IPs** e **Volumes** que não sobrou nada.
4. Conferir na fatura em **Billing → Bills** no mês seguinte.

## Custos (us-east-1, on-demand)

| | 1 h por dia (30 h/mês) | 24 h por dia |
|---|---|---|
| `t3.small` (US$ 0,0208/h) | US$ 0,62 | ~US$ 15 |
| 2 `t3.micro` (US$ 0,0104/h, 750 h grátis) | US$ 0 | ~US$ 7 |
| 3 IPv4 públicos (US$ 0,005/h, 750 h grátis) | US$ 0 | ~US$ 7 |
| 30 GB de EBS gp3 (grátis) | US$ 0 | US$ 0 |
| **Total** | **~US$ 0,62** | **~US$ 30** |

**Não criar:** EKS (US$ 0,10/h só o control-plane), Load Balancer, NAT Gateway, Elastic IP solto.

## Problemas

**`kubeadm init` reclama de memória ou CPU:** o control-plane precisa de 2 vCPU e 2 GB. Confira se é `t3.small` (a `t3.micro` só serve de worker).

**Node fica `NotReady`:** o CNI ainda não subiu. Veja `kubectl get pods -n kube-flannel`. Se o pod do Flannel der erro, confira a regra "All traffic do próprio SG" no Security Group.

**Worker não junta (`join` trava):** a regra do SG entre os nodes está faltando ou o token expirou (`kubeadm token create --print-join-command`).

**SSH dá timeout:** o IP de casa mudou (atualize a regra 22) ou o IP público da instância mudou depois de um start.
