# 🧪 Étape 0 – Pré-requis

Avant de plonger dans la création de Pods et Deployments, assurons-nous que votre environnement est prêt. Cette étape est essentielle pour garantir que toutes les commandes du lab fonctionneront correctement.

---

## 🧰 Outils nécessaires

Voici les outils à installer sur votre machine :

- **kubectl** : l’interface en ligne de commande pour interagir avec Kubernetes  
  👉 [Guide officiel d’installation](https://kubernetes.io/docs/tasks/tools/)

- **Cluster local Kubernetes** : choisissez l’un des environnements suivants :
  - **k3d** : Kubernetes dans Docker, léger et rapide  
    👉 [Documentation officielle](https://k3d.io/)
  - **Minikube** : Kubernetes dans une VM locale  
    👉 [Documentation officielle](https://minikube.sigs.k8s.io/docs/)
  - **k3s** : Distribution Kubernetes allégée  
    👉 [Documentation officielle](https://docs.k3s.io/)

- *(Optionnel)* **Helm** : gestionnaire de packages Kubernetes, utile pour les labs suivants  
  👉 [Installer Helm](https://helm.sh/docs/intro/install/)

---

## ✅ Vérification du cluster

Une fois votre cluster lancé, vérifiez qu’il est bien opérationnel :

```bash
kubectl get nodes
```
Vous devriez voir au moins un nœud avec le statut Ready. Exemple de sortie :

```Code
NAME       STATUS   ROLES                  AGE   VERSION
k3d-lab2   Ready    control-plane,worker   5m    v1.27.4+k3s1
```
💡 Si vous voyez NotReady, vérifiez que le cluster est bien démarré et que kubectl est configuré correctement.

🧪 Test rapide
Pour tester que tout fonctionne :

```bash
kubectl version --short
```
Et pour voir les pods système :

```bash
kubectl get pods -n kube-system
```
👉 Une fois ces vérifications faites, vous pouvez passer à l’[Étape 1 – Création d’un Pod simple](Lab2--‐--Étape-1-‐-Création-d-un-Pod-simple).