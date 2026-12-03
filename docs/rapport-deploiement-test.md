# Rapport de déploiement — environnement de test

**Projet :** Roadmap  
**Période :** 2–3 décembre 2026  
**État :** cluster K3s et Argo CD installés ; déploiement applicatif à terminer  
**Périmètre :** VPS de test uniquement. La production n’a pas été déployée.

## 1. Objectif et architecture retenue

Préparer un environnement Kubernetes de test pour déployer progressivement l’application Roadmap et documenter les étapes afin de pouvoir les reprendre pour la production.

Architecture cible :

```text
Dépôts applicatifs GitHub
        │
        └── Jenkins : tests, scans, build et publication des images
                              │
                              ▼
                         GHCR (à configurer)

Dépôt privé roadmap-gitops (GitHub)
        │
        └── Argo CD ──► K3s de test ──► SQL Server, backend, frontend
```

- **GitOps :** dépôt privé `https://github.com/mkd555/roadmap-gitops.git`.
- **Kubernetes :** K3s mono-nœud sur Ubuntu 24.04.5 LTS.
- **Ingress :** Traefik fourni par K3s ; Caddy n’est pas utilisé dans la cible Kubernetes.
- **Configuration :** Kustomize, avec les manifests communs sous `apps/roadmap/base` et les variantes d’environnement sous `apps/roadmap/overlays`.
- **Base de test :** SQL Server dans un StatefulSet avec une PVC de 20 Gi utilisant `local-path`.
- **Secrets :** conservés dans Kubernetes, pas dans Git.

Le dépôt contient les manifests initiaux de SQL Server :

- [Base Kustomize](../apps/roadmap/base/kustomization.yaml)
- [Service SQL Server](../apps/roadmap/base/sqlserver-service.yaml)
- [StatefulSet SQL Server](../apps/roadmap/base/sqlserver-statefulset.yaml)
- [Overlay de test](../apps/roadmap/overlays/test/kustomization.yaml)
- [Namespace de test](../apps/roadmap/overlays/test/namespace.yaml)

## 2. Caractéristiques du VPS

| Élément | Valeur constatée |
|---|---|
| Système | Ubuntu 24.04.5 LTS |
| CPU | 6 vCPU |
| Mémoire | 11 GiB |
| Disque système | 193 GB, environ 190 GB disponibles au contrôle initial |
| Docker | 29.10.1 |
| Docker Compose | 5.8.1 |
| K3s | v1.37.2+k3s1 |
| Runtime Kubernetes | containerd 2.3.7-k3s1 |
| Stockage par défaut | `local-path`, politique `Delete`, `WaitForFirstConsumer` |

Au contrôle initial, aucun conteneur Docker ne tournait et aucun processus n’écoutait sur les ports 80, 443, 6443 ou 8080. K3s a ensuite installé Traefik et son ServiceLB.

## 3. Préparation déjà effectuée sur le VPS

Ces commandes de préparation de l’arborescence avaient été exécutées avant l’installation K3s :

```bash
mkdir -p /opt/projects/smart-farm
mkdir -p /opt/storage/seaweedfs
mkdir -p /opt/secrets
mkdir -p /opt/backups/{daily,weekly,monthly}

chown -R sayzen:sayzen /opt/projects
chown -R sayzen:sayzen /opt/docker
chown -R sayzen:sayzen /opt/storage
chown -R sayzen:sayzen /opt/backups

chown root:root /opt/secrets
chmod 700 /opt/secrets
```

Les commandes `chown` et les permissions de `/opt/secrets` ont été répétées une seconde fois. L’arborescence initiale contenait notamment `/opt/docker/caddy`, `/opt/docker/monitoring`, `/opt/projects/erp` et `/opt/projects/sayzen-x`.

Le dossier dédié au déploiement Roadmap a ensuite été créé :

```bash
mkdir -p /opt/roadmap
ls -ld /opt/roadmap
```

Résultat constaté : `/opt/roadmap` appartient à `root:root` avec les permissions `755`. Le pipeline Jenkins historique référence ce chemin, mais la cible Argo CD/Kubernetes n’a pas besoin d’y cloner le dépôt GitOps.

## 4. Contrôles préalables

État système, ressources et versions :

```bash
printf '\n--- Ubuntu ---\n'; . /etc/os-release; echo "$PRETTY_NAME"
printf '\n--- CPU / mémoire / disque ---\n'; nproc; free -h; df -h /
printf '\n--- Docker ---\n'; docker --version 2>&1; docker compose version 2>&1
```

Vérification des conteneurs et des ports avant K3s :

```bash
docker ps -a --format 'table {{.Names}}\t{{.Image}}\t{{.Ports}}'
sudo ss -lntp | grep -E ':(80|443|6443|8080)([[:space:]]|$)' || true
```

Résultat : aucun conteneur et aucun port correspondant en écoute à ce moment-là.

## 5. Installation de K3s

Installateur officiel téléchargé puis exécuté sur le VPS :

```bash
curl -sfL https://get.k3s.io -o /tmp/install-k3s.sh &&
  INSTALL_K3S_CHANNEL=stable sh /tmp/install-k3s.sh
```

Vérifications effectuées :

```bash
systemctl is-active k3s
k3s --version
kubectl get nodes -o wide
kubectl get pods -A
```

Résultat : service `k3s` actif, nœud en état `Ready`, Traefik, CoreDNS, metrics-server et local-path-provisioner démarrés.

Stockage vérifié :

```bash
kubectl get storageclass
kubectl get pvc -A
```

Résultat : `local-path (default)` disponible ; aucune PVC préexistante.

## 6. Installation d’Argo CD

Création du namespace et première tentative d’installation :

```bash
kubectl create namespace argocd
kubectl apply -n argocd \
  -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl get pods -n argocd
```

La première application a échoué sur la CRD `applicationsets.argoproj.io` : la taille de l’annotation `kubectl.kubernetes.io/last-applied-configuration` dépassait la limite Kubernetes de 262144 octets.

Correction : réapplication côté serveur, qui a créé la CRD manquante et mis à jour les ressources déjà créées :

```bash
kubectl apply --server-side --force-conflicts -n argocd \
  -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl get crd applicationsets.argoproj.io
kubectl get pods -n argocd
```

Résultat constaté : les pods Argo CD sont ensuite tous `Running` et prêts. Le serveur Argo CD n’a pas été exposé directement sur Internet.

### Accès à l’interface

Port-forward lancé sur l’adresse loopback du VPS :

```bash
kubectl port-forward -n argocd svc/argocd-server 8443:443 --address 127.0.0.1
```

Tunnel local depuis PowerShell Windows, en utilisant la clé SSH du compte serveur :

```powershell
ssh -i "$env:USERPROFILE\.ssh\sayzen_vps" `
  -N -L 8443:127.0.0.1:8443 sayzen@VPS_TEST_HOST
```

L’interface est accessible à `https://localhost:8443`. Les deux sessions (port-forward et tunnel SSH) doivent rester ouvertes pendant l’utilisation.

Un premier essai sans `-i` a échoué avec `Permission denied (publickey)`. L’ajout de l’option `-i` a résolu le problème.

Le mot de passe administrateur Argo CD initial a été récupéré localement depuis le Secret Kubernetes, puis changé par l’utilisateur. **La valeur du mot de passe n’est pas consignée dans ce rapport.**

## 7. Dépôt GitOps et manifests

Dépôt GitHub cloné sur le poste Windows :

```powershell
Set-Location "$HOME\Documents\MyProject\GDP\transfert"
git clone https://github.com/mkd555/roadmap-gitops.git
Set-Location .\roadmap-gitops
git status
```

Le dépôt était initialement vide, sur la branche `main`.

Structure créée :

```powershell
New-Item -ItemType Directory -Force -Path `
  .\apps\roadmap\base, `
  .\apps\roadmap\overlays\test, `
  .\apps\roadmap\overlays\prod | Out-Null

Get-ChildItem .\apps\roadmap -Directory -Recurse |
  Select-Object -ExpandProperty FullName
```

Les manifests SQL Server ont été ajoutés dans `apps/roadmap/base` et l’overlay de test dans `apps/roadmap/overlays/test`. Le déploiement de test utilise le Secret Kubernetes `sqlserver-credentials`, clé `sa-password`, créé séparément.

Commit et publication sur GitHub demandés :

```powershell
git add .\apps\roadmap
git status
git commit -m "Add test SQL Server manifests"
git push -u origin main
```

L’utilisateur a confirmé que cette étape était terminée. Aucun identifiant de commit n’a été communiqué.

## 8. Secrets et accès GitHub

Namespace de test et Secret SQL Server créés sur le cluster. La saisie du mot de passe a été masquée :

```bash
kubectl create namespace roadmap-test

read -rsp "Saisis un mot de passe SA fort : " SA_PASSWORD
echo
kubectl create secret generic sqlserver-credentials \
  --namespace roadmap-test \
  --from-literal=sa-password="$SA_PASSWORD"
unset SA_PASSWORD
kubectl get secret sqlserver-credentials -n roadmap-test
```

La valeur du mot de passe SA n’est ni dans Git ni dans ce rapport.

### Incident de démarrage SQL Server et résolution

Le premier démarrage échouait parce que le Secret contenait une valeur vide (`sa-password: 0 bytes`). Les journaux SQL Server ont confirmé que le mot de passe était trop court. Une première tentative de correction n’a pas fonctionné, car la variable shell était vide au moment de créer le Secret.

La valeur initialement saisie pendant le dépannage a été traitée comme compromise et n’a pas été conservée. Un nouveau mot de passe a été saisi à l’invite masquée ; il n’est pas consigné ici. Le Secret affiche ensuite `sa-password: 20 bytes`.

Redémarrage et validation effectués :

```bash
kubectl rollout restart statefulset/sqlserver -n roadmap-test
kubectl rollout status statefulset/sqlserver -n roadmap-test --timeout=5m
kubectl -n roadmap-test get pods,pvc
```

Résultat constaté : `sqlserver-0` est `Running` et `Ready` (`1/1`), et `data-sqlserver-0` reste `Bound` avec 20 Gi. La PVC n’a pas été supprimée.

Une clé SSH Ed25519 dédiée à Argo CD a été créée sur le VPS. La clé publique a été ajoutée au dépôt GitHub comme Deploy Key en lecture seule ; la clé privée reste sur le VPS :

```bash
install -d -m 700 /root/.ssh
ssh-keygen -t ed25519 -C "argocd-roadmap-gitops-readonly" \
  -f /root/.ssh/argocd-roadmap-gitops -N ""
chmod 600 /root/.ssh/argocd-roadmap-gitops
cat /root/.ssh/argocd-roadmap-gitops.pub
```

Une première saisie de `ssh-keygen` sans `-f` a ouvert l’invite de chemin par défaut ; elle a été annulée avant de générer la clé dédiée. La clé a ensuite été générée avec le chemin explicite ci-dessus.

Secret de dépôt Argo CD créé à partir de la clé privée locale :

```bash
kubectl create secret generic roadmap-gitops-repo \
  --namespace argocd \
  --from-literal=type=git \
  --from-literal=url=git@github.com:mkd555/roadmap-gitops.git \
  --from-file=sshPrivateKey=/root/.ssh/argocd-roadmap-gitops

kubectl label secret roadmap-gitops-repo \
  --namespace argocd \
  argocd.argoproj.io/secret-type=repository

kubectl get secret roadmap-gitops-repo -n argocd
```

Résultat confirmé : Secret créé et étiqueté, avec trois clés. La connexion du dépôt a été confirmée par l’utilisateur dans l’interface Argo CD.

## 9. État d’avancement

| Étape | État |
|---|---|
| Préparation VPS et dossier `/opt/roadmap` | Terminée |
| K3s, Traefik et stockage local | Installés et vérifiés |
| Argo CD | Installé ; pods prêts |
| Accès privé à l’interface Argo CD | Vérifié via tunnel SSH |
| Dépôt GitOps privé | Créé, cloné et manifests poussés selon confirmation utilisateur |
| Secret SQL Server | Créé selon confirmation utilisateur |
| Accès Argo CD en lecture seule au dépôt GitHub | Configuré et confirmé |
| Application Argo CD `roadmap-test` | Créée et synchronisée ; état de santé à rafraîchir dans l’interface |
| Pod SQL Server et PVC `Bound` | Vérifiés : pod `1/1 Running`, PVC `Bound` (20 Gi) |
| Images backend/frontend dans GHCR | Pas encore construites/publiées |
| Jenkins CI et liaison CI→GitOps | Pas encore configurés |
| Ingress applicatif et TLS | Pas encore configurés |
| Déploiement production | Non commencé |

L’application Argo CD `roadmap-test` a été créée avec le chemin `apps/roadmap/overlays/test`. La capture initiale indiquait `Synced` et `Progressing`. SQL Server étant désormais prêt, rafraîchir l’interface pour confirmer l’état de santé `Healthy`.

## 10. Points d’attention avant production

1. **Stockage SQL Server :** `local-path` convient au test mono-nœud, mais sa politique de récupération est `Delete`. Prévoir et tester des sauvegardes/restaurations avant toute donnée de production.
2. **Haute disponibilité :** le VPS actuel est un cluster à un seul nœud ; il ne fournit pas de haute disponibilité. Pour la production, considérer un cluster géré ou plusieurs nœuds.
3. **Base de données :** privilégier une base managée ou séparée pour la production si disponible ; ne pas recopier le Secret SQL de test.
4. **Secrets :** ne jamais committer `.env`, mots de passe, clés SSH ou tokens. Étudier une solution de secrets chiffrés ou managés avant la production.
5. **Images :** publier dans GHCR avec des tags immuables par commit ; faire pointer l’overlay de test sur une version précise, puis promouvoir explicitement cette version en production.
6. **CI/CD :** le pipeline Jenkins actuel utilise un déploiement SSH historique. Il faudra le faire publier les images et mettre à jour le dépôt GitOps, afin qu’Argo CD effectue le déploiement.
7. **Réseau et TLS :** configurer DNS, accès entrant limité à 80/443 et certificat TLS avant d’exposer l’application. Ne pas exposer l’interface Argo CD ou le port Kubernetes 6443 publiquement.
8. **Compte SSH historique :** le Jenkinsfile existant référence l’utilisateur SSH `roadmap`, tandis que le compte utilisé sur le VPS est `sayzen`. Avec le flux GitOps, Jenkins ne devrait plus déployer par SSH ; cette ancienne étape devra être remplacée ou clairement désactivée.

## 11. Prochaines étapes de test

1. Rafraîchir Argo CD et capturer l’application `roadmap-test` en état `Synced` et `Healthy`.
2. Vérifier le StatefulSet, le pod SQL Server et le volume (déjà vérifiés après correction) :

   ```bash
   kubectl -n roadmap-test get statefulset,pods,pvc,services
   ```

3. Configurer Jenkins et GHCR, puis construire et publier les images frontend et backend.
4. Ajouter les manifests backend/frontend et un Ingress Traefik avec TLS.
5. Valider le parcours applicatif en test avant de préparer un overlay production distinct.
