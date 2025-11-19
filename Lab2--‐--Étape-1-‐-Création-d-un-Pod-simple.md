# Création d’un Pod simple

Dans cette première étape pratique, vous allez créer votre tout premier **Pod** dans Kubernetes. Un Pod est l’unité de base d’exécution : il encapsule un ou plusieurs conteneurs, leur stockage, leur réseau et leur configuration.

Nous allons déployer un serveur web **Nginx** dans un Pod unique, en utilisant un fichier manifest YAML.

---

## 📝 Écriture d’un manifest YAML pour un Pod Nginx

Créez un fichier nommé `pod.yaml` avec le contenu suivant :

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-pod
  labels:
    app: nginx
spec:
  containers:
    - name: nginx
      image: nginx:1.25
      ports:
        - containerPort: 80
```
> Remarque : Vous pouvez remplacer nginx:1.25 par l’image de votre propre application si vous l’avez construite et poussée sur un registre  > Docker (Docker Hub, GitHub Container Registry, etc.). Par exemple :

```yaml
image: mon-registre/mon-app:latest
```
## Ce manifest définit :

Un Pod nommé nginx-pod

Un conteneur basé sur l’image officielle nginx:1.25

Une exposition du port 80

## Déploiement du Pod
Appliquez le manifest avec la commande suivante :

```bash
kubectl apply -f pod.yaml
```
Vous devriez voir une sortie du type :

```Code
bakayokobrahima@MacBook-Pro-de-BAKAYOKO kubernetes-de-a-z % kubectl apply -f pod.yaml 
pod/nginx-pod created
```
🔍 Vérification du Pod
Pour vérifier que le Pod est bien lancé :

```bash
kubectl get pods
```
Exemple de sortie :

```Code
NAME         READY   STATUS    RESTARTS   AGE
bakayokobrahima@MacBook-Pro-de-BAKAYOKO kubernetes-de-a-z % kubectl get pods
NAME                   READY   STATUS    RESTARTS   AGE
nginx-pod              1/1     Running   0          3m39s
```
> Si le statut est ContainerCreating ou ImagePullBackOff, utilisez kubectl describe pod nginx-pod pour diagnostiquer.

## Observation du statut et des logs
Pour voir les détails du Pod :

```bash
kubectl describe pod nginx-pod
```
Pour afficher les logs du conteneur Nginx :

```bash
kubectl logs nginx-pod
```
👉 Passez maintenant à l’[Étape 2 – Création d’un Deployment](Lab2--‐--Étape-2--‐-Création-d-un-Deployment) pour industrialiser le déploiement de votre application.