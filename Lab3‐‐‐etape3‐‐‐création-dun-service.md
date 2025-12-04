# Création d’un Service

Après avoir découvert les différents types de Services, voyons maintenant **comment créer un Service à partir d’un manifest YAML** et l’associer à des Pods grâce aux labels.

---

## 1. Manifest YAML pour un Service

Voici un exemple de Service de type **ClusterIP** qui expose une application web sur le port 80 :
> Sur votre serveur, créez un fichier nommé **webapp-service.yaml** avec ce contenu puis enregistrez :
```yaml
apiVersion: v1
kind: Service
metadata:
  name: webapp-service
spec:
  selector:
    app: webapp
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
  type: ClusterIP
```

## Explications :
selector.app: webapp → permet de cibler les Pods qui ont le label app=webapp.

port: 80 → port exposé par le Service.

targetPort: 80 → port sur lequel l’application écoute dans le Pod.

type: ClusterIP → Service interne au cluster.

## 2. Association avec les Pods via les labels
Pour que le Service fonctionne, les Pods doivent avoir le label correspondant (app=webapp). Exemple de Deployment avec ce label :
> Sur votre serveur, créez un fichier nommé **webapp-deployment.yaml** avec ce contenu puis enregistrez :
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: webapp
spec:
  replicas: 3
  selector:
    matchLabels:
      app: webapp
  template:
    metadata:
      labels:
        app: webapp
    spec:
      containers:
        - name: nginx
          image: nginx:1.25
          ports:
            - containerPort: 80
```
👉 Ici, les Pods créés par le Deployment auront automatiquement le label app=webapp. Le Service pourra donc les découvrir et les associer grâce au selector.

## 3. Déploiement et vérification
Appliquez les deux manifests :

```bash
kubectl apply -f webapp-deployment.yaml
kubectl apply -f webapp-service.yaml
```
Vérifiez :  

```bash
kubectl get pods  
NAME                      READY   STATUS    RESTARTS   AGE
webapp-7ddc6c864c-ds4w7   1/1     Running   0          3m42s
webapp-7ddc6c864c-sf8h4   1/1     Running   0          3m35s
webapp-7ddc6c864c-vh9xg   1/1     Running   0          3m48s
---
kubectl get svc  
NAME              TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)        AGE
webapp-service    ClusterIP   10.43.151.188   <none>        80/TCP         115s
```
👉 Vous verrez vos Pods et le Service avec une ClusterIP stable.

## À retenir
Un Service se définit via un manifest YAML.

Les labels sont essentiels : ils permettent au Service de cibler les Pods.

Sans correspondance entre selector et labels, le Service ne saura pas vers quels Pods rediriger le trafic.

➡️ Maintenant que nous savons créer un Service et l’associer aux Pods, passons à l’[Étape 4 – Rôle de kube-proxy](Lab3‐‐‐etape4‐‐‐rôle‐de‐kube‐proxy) pour comprendre comment Kubernetes gère le routage et la distribution du trafic.