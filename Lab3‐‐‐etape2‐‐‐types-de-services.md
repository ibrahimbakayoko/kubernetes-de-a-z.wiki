Nous savons désormais que les Services assurent stabilité et fiabilité. Voyons ensemble les types de Services disponibles dans Kubernetes et comment chacun répond à un besoin spécifique.

---

## 1. ClusterIP (par défaut)

- **Usage** : communication interne au cluster uniquement.  
- **Caractéristiques** :
  - Donne une IP stable accessible uniquement depuis l’intérieur du cluster.
  - Idéal pour les microservices qui doivent échanger entre eux.

### Démonstration
```bash
kubectl expose deployment webapp --port=80 --target-port=80 --name=webapp-clusterip --type=ClusterIP
bakayokobrahima@MacBook-Pro-de-BAKAYOKO kubernetes-de-a-z % kubectl get svc webapp-clusterip
NAME               TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)   AGE
webapp-clusterip   ClusterIP   10.43.114.103   <none>        80/TCP    23s
```
👉 Vous verrez une ClusterIP attribuée (10.43.114.103). Accessible uniquement depuis un autre Pod du cluster.

## 2. NodePort
- **Usage** : exposition de l’application sur un port du nœud.  
- **Caractéristiques** :
  - Attribue un port compris entre 30000-32767.
  - Permet d’accéder à l’application depuis l’extérieur via NodeIP:NodePort.

## Démonstration
```bash
kubectl expose deployment webapp --port=80 --target-port=80 --name=webapp-nodeport --type=NodePort
kubectl get svc webapp-nodeport
NAME              TYPE       CLUSTER-IP    EXTERNAL-IP   PORT(S)        AGE
webapp-nodeport   NodePort   10.43.9.245   <none>        80:30220/TCP   22s
```
👉 Vous verrez un NodePort attribué (30220). Accessible depuis l’extérieur via :

```bash
curl http://<NodeIP>:30220
```

## 3. LoadBalancer
> ℹ️ Nota Bene : Pour que l’IP externe soit réellement fonctionnelle, il faut disposer :
>    soit d’un cloud provider (AWS, GCP, Azure, etc.) qui provisionne automatiquement un load balancer,
>    soit d’un load balancer local configuré (par exemple avec MetalLB dans un cluster Kubernetes installé sur vos machines).

- **Usage** : exposition via un load balancer externe (souvent fourni par le cloud provider).  
- **Caractéristiques** :
  - Crée automatiquement un load balancer.
  - Idéal pour les applications accessibles publiquement.

## Démonstration
```bash
kubectl expose deployment webapp --port=80 --target-port=80 --name=webapp-lb --type=LoadBalancer
kubectl get svc webapp-lb
```
👉 Vous verrez une EXTERNAL-IP attribuée (si vous êtes sur un cloud provider comme GCP, AWS ou Azure). Accessible directement via cette IP publique.


🧠 À retenir
- **ClusterIP** : communication interne au cluster.
- **NodePort** : exposition sur un port du nœud.
- **LoadBalancer** : exposition via un load balancer externe.

👉 Maintenant que nous avons vu les différents types de Services, passons à l’[Étape 3 – Création d’un Service](Lab3‐‐‐etape3‐‐‐création-dun-service) pour apprendre à écrire un manifest YAML et associer un Service à des Pods via les labels.