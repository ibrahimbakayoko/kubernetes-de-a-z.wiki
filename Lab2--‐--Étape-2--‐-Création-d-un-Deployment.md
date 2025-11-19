# Création d’un Deployment

Maintenant que vous avez créé un Pod simple, il est temps de passer à une ressource plus puissante : le **Deployment**. Contrairement au Pod, le Deployment permet de gérer plusieurs réplicas, de faire des mises à jour sans interruption et d’assurer la résilience de votre application.

Dans cette étape, vous allez créer un Deployment Nginx, observer les ReplicaSets générés automatiquement, et explorer les commandes utiles pour le suivi.

---

## 📝 Création d’un fichier `deployment.yaml`

Créez un fichier nommé `deployment.yaml` avec le contenu suivant :

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
  labels:
    app: nginx
spec:
  replicas: 2
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
        - name: nginx
          image: nginx:1.25
          ports:
            - containerPort: 80
```
💡 Ce manifest définit :

Un Deployment nommé nginx-deployment

Deux réplicas de Pods Nginx

Un sélecteur basé sur le label app: nginx

## Déploiement avec kubectl apply
Appliquez le manifest avec la commande suivante :

```bash
kubectl apply -f deployment.yaml
```
Sortie attendue :

```Code
deployment.apps/nginx-deployment created
```
🔍 Vérification des ReplicaSets et Pods associés
Pour vérifier que le Deployment a bien créé les ressources attendues :

```bash
kubectl get deployments
kubectl get rs
kubectl get pods
```
Exemple de sortie :

```Code
NAME               READY   UP-TO-DATE   AVAILABLE   AGE
nginx-deployment   2/2     2            2           59s
------------------------------
NAME                          DESIRED   CURRENT   READY   AGE
nginx-deployment-85c99d5d69   2         2         2       60s
------------------------------
NAME                                READY   STATUS    RESTARTS   AGE
nginx-deployment-85c99d5d69-rdhxv   1/1     Running   0          60s
nginx-deployment-85c99d5d69-zns6n   1/1     Running   0          60s
nginx-pod                           1/1     Running   0          92m
bakayokobrahima@MacBook-Pro-de-BAKAYOKO kubernetes-de-a-z % 
```
Et pour voir le ReplicaSet généré :

```Code
NAME                          DESIRED   CURRENT   READY   AGE
nginx-deployment-xxxxx        2         2         2       30s
```
## Commandes utiles
Voir les détails du Deployment :

```bash
kubectl describe deployment nginx-deployment
```
Voir les détails du ReplicaSet :

```bash
kubectl describe rs <nom-du-replicaset>
```
💡 Astuce : utilisez kubectl get rs pour récupérer le nom exact du ReplicaSet.

👉 Passez maintenant à l’[Étape 3 – Scaling horizontal](Lab2--‐-Étape-3-‐--Scaling-horizontal) pour apprendre à adapter dynamiquement le nombre de Pods.