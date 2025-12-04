Dans ce TP, nous allons exposer une application **Nginx** avec un Service de type **ClusterIP** et utiliser un **port-forward** pour y accéder depuis votre machine locale.

---

##  Étape 1 – Préparer l’environnement

Sur votre serveur, créez un dossier pour ce TP :
```bash
mkdir lab3-service
cd lab3-service
```
## Étape 2 – Créer le fichier Deployment
Créez un fichier nommé nginx-deployment.yaml :

```bash
nano nginx-deployment.yaml
```
Collez ce contenu :

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
spec:
  replicas: 3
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
Enregistrez et quittez.

## Étape 3 – Créer le fichier Service
Créez un fichier nommé nginx-service.yaml :

```bash
nano nginx-service.yaml
```
Collez ce contenu :

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  selector:
    app: nginx
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
  type: ClusterIP
```
Enregistrez et quittez.

## Étape 4 – Appliquer les manifests
Appliquez les deux fichiers :

```bash
kubectl apply -f nginx-deployment.yaml
kubectl apply -f nginx-service.yaml
```
Vérifiez :

```bash
kubectl get pods
kubectl get svc
---
bakayokobrahima@MacBook-Pro-de-BAKAYOKO lab3-service % kubectl get pods
kubectl get svc
NAME                                READY   STATUS    RESTARTS   AGE
nginx-deployment-68489c4b5d-2npl8   1/1     Running   0          2m15s
nginx-deployment-68489c4b5d-lk59z   1/1     Running   0          2m15s
nginx-deployment-68489c4b5d-lwb8f   1/1     Running   0          2m16s

NAME              TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)        AGE
nginx-service     ClusterIP   10.43.69.118    <none>        80/TCP         16s


```
👉 Vous devriez voir vos Pods et le Service avec une ClusterIP stable.

## Étape 5 – Port Forward
Pour accéder à Nginx depuis votre machine locale :

```bash
kubectl port-forward svc/nginx-service 8080:80
```
👉 Cela redirige le port 8080 de votre machine vers le port 80 du Service.

## Étape 6 – Tester l’accès
Depuis votre ordinateur :

```bash
 curl http://localhost:8080
<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
<style>
html { color-scheme: light dark; }
body { width: 35em; margin: 0 auto;
font-family: Tahoma, Verdana, Arial, sans-serif; }
</style>
</head>
<body>
<h1>Welcome to nginx!</h1>
<p>If you see this page, the nginx web server is successfully installed and
working. Further configuration is required.</p>

<p>For online documentation and support please refer to
<a href="http://nginx.org/">nginx.org</a>.<br/>
Commercial support is available at
<a href="http://nginx.com/">nginx.com</a>.</p>

<p><em>Thank you for using nginx.</em></p>
</body>
</html>
```
ou deouis votre navigateur
Depuis votre ordinateur :

```bash
 http://localhost:8080
```
### Vous obtenez la page d’accueil Nginx 🎉

## À retenir
Les fichiers YAML permettent de définir vos ressources de manière déclarative.

Le Deployment crée et gère les Pods avec un label (app=nginx).

Le Service ClusterIP regroupe ces Pods derrière une IP stable.

Avec port-forward, vous pouvez tester l’application localement sans exposer de port externe.

Passez maintenant à l’[Étape 6 – Nettoyage pour supprimer proprement les ressources](Lab3‐‐‐etape6‐‐‐suppression) créées pendant ce TP.