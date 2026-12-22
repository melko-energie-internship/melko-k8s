# Melko Kubernetes (`melko-k8s`)

[![Validate Kubernetes Manifests](https://github.com/melko-energie-internship/melko-k8s/actions/workflows/validate.yml/badge.svg)](https://github.com/melko-energie-internship/melko-k8s/actions/workflows/validate.yml)

Manifestes Kubernetes gérés avec **Kustomize** pour déployer l'API `melko-dossiers-api` en environnement local (**kind**) et en production sur **AWS EKS**.

Ce dépôt fait partie de la plateforme [`melko-energie-internship`](https://github.com/melko-energie-internship) *(voir le [README global de l'organisation](https://github.com/melko-energie-internship))* :

| Dépôt | Rôle | Lien |
| :--- | :--- | :--- |
| **`melko-dossiers-api`** | API FastAPI, console web `/`, tests `pytest`, `Dockerfile` non-root, CI/CD | [`melko-energie-internship/melko-dossiers-api`](https://github.com/melko-energie-internship/melko-dossiers-api) |
| **`melko-k8s`** | Manifestes Kubernetes Kustomize (`base`, `kind`, `eks`) | *(ce dépôt)* |
| **`melko-infra`** | Infrastructure AWS en Terraform (VPC, ECR, EKS, IRSA, OIDC) | [`melko-energie-internship/melko-infra`](https://github.com/melko-energie-internship/melko-infra) |

---

## Architecture globale

![Architecture Cloud, Kubernetes et DevSecOps — Melko Énergie](docs/melko-platform-architecture.png)

---

## Structure Kustomize

```text
melko-k8s/
├── base/
│   ├── kustomization.yaml
│   ├── namespace.yaml         # Namespace melko-api (Pod Security Standard: restricted)
│   ├── deployment.yaml        # Probes, resources, securityContext strict
│   └── service.yaml           # ClusterIP (80 -> 8000)
└── overlays/
    ├── kind/                  # Local : 1 réplica, tag 1.0.0, imagePullPolicy: IfNotPresent
    └── eks/                   # Prod AWS : 2 réplicas, image ECR, topologySpread, HPA, Ingress ALB
```

---

## Déploiement local sur `kind` (copier-coller)

### Prérequis
- `docker`, `kind`, `kubectl` installés en local.
- Le dépôt [`melko-dossiers-api`](https://github.com/melko-energie-internship/melko-dossiers-api) cloné à côté de `melko-k8s`.

### Étapes pas à pas

```bash
# 1. Construire l'image Docker depuis melko-dossiers-api
docker build -t melko-dossiers-api:1.0.0 ../melko-dossiers-api

# 2. Créer un cluster Kubernetes local avec kind
kind create cluster --name melko

# 3. Charger l'image locale dans le cluster kind (aucun registre distant requis)
kind load docker-image melko-dossiers-api:1.0.0 --name melko

# 4. Déployer les manifestes Kustomize de l'overlay kind
kubectl apply -k overlays/kind

# 5. Vérifier le déploiement et attendre que le Pod soit prêt
kubectl -n melko-api wait --for=condition=ready pod -l app.kubernetes.io/name=melko-dossiers-api --timeout=90s
kubectl -n melko-api get pods,svc
```

### Tester l'API via `port-forward`

Dans un premier terminal :

```bash
kubectl -n melko-api port-forward svc/melko-dossiers-api 8080:80
```

Dans un second terminal :

```bash
# Sondes de santé
curl -s http://localhost:8080/healthz
curl -s http://localhost:8080/readyz

# Lister les dossiers CEE pré-remplis
curl -s http://localhost:8080/api/v1/dossiers | python3 -m json.tool

# Créer un nouveau dossier
curl -s -X POST http://localhost:8080/api/v1/dossiers \
  -H "Content-Type: application/json" \
  -d '{
    "client": "Copropriété Haussmann",
    "type_dossier": "RENOVATION_THERMIQUE",
    "surface_m2": 1850,
    "dpe_actuel": "G"
  }' | python3 -m json.tool
```

Nettoyage local :

```bash
kind delete cluster --name melko
```

---

## Déploiement sur AWS EKS (`overlays/eks` + Ingress ALB via IRSA)

L'infrastructure cible (cluster EKS, dépôt ECR et rôle IRSA `eks_alb_controller_irsa_role_arn`) est provisionnée par [`melko-infra`](https://github.com/melko-energie-internship/melko-infra).

Contrairement au local (`kind` via `port-forward`), la production EKS expose l'API via un **AWS Application Load Balancer (ALB)** piloté par l'**AWS Load Balancer Controller** authentifié par **IRSA** :

```bash
# 1. Configurer kubeconfig vers le cluster EKS
aws eks update-kubeconfig --region eu-west-3 --name melko-eks-cluster

# 2. Installer AWS Load Balancer Controller avec le rôle IRSA (sans clé statique)
helm repo add eks https://aws.github.io/eks-charts && helm repo update eks
helm upgrade --install aws-load-balancer-controller eks/aws-load-balancer-controller \
  -n kube-system \
  --set clusterName=melko-eks-cluster \
  --set region=eu-west-3 \
  --set vpcId=<VPC_ID> \
  --set serviceAccount.create=true \
  --set serviceAccount.name=aws-load-balancer-controller \
  --set 'serviceAccount.annotations.eks\.amazonaws\.com/role-arn=<ALB_IRSA_ROLE_ARN>'

# 3. Pointer vers l'image ECR réelle (remplacer <ACCOUNT_ID> et <SHA_TAG>)
cd overlays/eks
kustomize edit set image \
  melko-dossiers-api=<ACCOUNT_ID>.dkr.ecr.eu-west-3.amazonaws.com/melko-dossiers-api:<SHA_TAG>
cd ../..

# 4. Appliquer l'overlay production EKS (2 réplicas + HPA + Ingress ALB)
kubectl apply -k overlays/eks

# 5. Vérifier les pods, le service, le HPA et récupérer l'URL publique de l'ALB
kubectl -n melko-api get deployments,pods,svc,hpa,ingress
```

![Pods et Ingress ALB sur Amazon EKS](https://raw.githubusercontent.com/melko-energie-internship/.github/main/assets/demo-eks-pods-ingress.png)

Nettoyage avant `terraform destroy` (important pour supprimer l'ALB et ses ENIs avant le VPC) :

```bash
kubectl delete -k overlays/eks
helm uninstall aws-load-balancer-controller -n kube-system
```

---

## Choix techniques

- **Kustomize natif plutôt que duplication YAML** : `base/` définit le socle sécurisé unique ; `overlays/kind` et `overlays/eks` n'apportent que les différences par environnement (`replicas`, image ECR, `HPA`, `topologySpreadConstraints`).
- **Durcissement Pod Security (`restricted`)** :
  - `runAsNonRoot: true` avec UID/GID `10001` aligné sur le `Dockerfile` de `melko-dossiers-api`.
  - `readOnlyRootFilesystem: true`, `allowPrivilegeEscalation: false`, `capabilities.drop: ["ALL"]`, `seccompProfile: RuntimeDefault` et `automountServiceAccountToken: false`.
- **Sondes découplées** : `startupProbe` protège les démarrages à froid, `livenessProbe` (`/healthz`) détecte les blocages de processus et `readinessProbe` (`/readyz`) contrôle l'injection dans le `Service`.
- **Dimensionnement & HPA** : `requests` et `limits` CPU/mémoire définis explicitement pour permettre au `HorizontalPodAutoscaler` (`autoscaling/v2`, `2` à `6` réplicas) de calculer l'utilisation CPU/RAM.

---

## Améliorations futures (production)

- **GitOps continu avec ArgoCD** : synchronisation automatique du cluster EKS sur la branche `main` de `melko-k8s`, avec mise à jour automatique du tag d'image après chaque push ECR dans `melko-dossiers-api`.
- **Base de données managée (Amazon RDS PostgreSQL)** : injection sécurisée de la chaîne de connexion via **External Secrets Operator** connecté à **AWS Secrets Manager** (et authentification IRSA / Pod Identity).
- **Observabilité complète** : exposition d'un endpoint `/metrics` sur l'API, collecte via **Prometheus** (`ServiceMonitor`) et tableaux de bord **Grafana** (latence, taux d'erreur, saturation CPU/RAM).
- **Exposition HTTPS/TLS sécurisée** : ajout d'un nom de domaine **Route53**, d'un certificat TLS géré par **ACM** (redirection `80 -> 443`) et de règles **AWS WAF** sur l'**AWS ALB** existant.
- **Résilience réseau & disponibilité** : ajout d'une `NetworkPolicy` (isolation stricte du namespace `melko-api`) et d'un `PodDisruptionBudget` (`minAvailable: 1`) pour les maintenances de nœuds EKS.

