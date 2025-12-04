##  Introduction aux Services

Dans Kubernetes, les **Pods** sont des unités éphémères :  
- Chaque Pod reçoit une **adresse IP unique** lors de sa création.  
- Mais cette IP peut changer si le Pod est recréé (par exemple après un crash ou un redéploiement).  
- Résultat : il est difficile pour d’autres Pods ou pour des clients externes de communiquer de manière fiable avec une application si l’on se base uniquement sur l’IP du Pod.

👉 C’est là qu’interviennent les **Services**.

---

## 🎯 Rôle des Services

Un Service est une **abstraction réseau** qui :
- Fournit une **IP stable** et un **nom DNS** pour accéder à une application.  
- Permet de **regrouper plusieurs Pods** derrière une seule adresse (grâce aux labels).  
- Assure la **répartition de charge** (load balancing) entre les Pods disponibles.  
- Simplifie la communication interne et externe au cluster.

---

## 📌 Exemple concret avec démonstration

Imagine que vous avez déployé une application web avec **3 Pods répliqués** :

### 1. Créer un Deployment avec 3 Pods
```bash
kubectl create deployment webapp --image=nginx:1.25 --replicas=3
```
Vérifiez les Pods :

```bash
kubectl get pods 
bakayokobrahima@MacBook-Pro-de-BAKAYOKO kubernetes-de-a-z % kubectl get pods -o wide
NAME                     READY   STATUS    RESTARTS   AGE   IP            NODE                      NOMINATED NODE   READINESS GATES
webapp-cbb5d9dc6-bf6mq   1/1     Running   0          93s   10.42.2.126   k3d-gitops-lab-server-0   <none>           <none>
webapp-cbb5d9dc6-cxkw5   1/1     Running   0          93s   10.42.0.71    k3d-gitops-lab-agent-0    <none>           <none>
webapp-cbb5d9dc6-rcfgk   1/1     Running   0          93s   10.42.1.92    k3d-gitops-lab-agent-1    <none>           <none>
```
👉 Vous verrez 3 Pods avec chacun une IP différente (10.42.2.126, 10.42.0.71, 10.42.1.92 ). Ces IPs sont temporaires et peuvent changer si les Pods sont recréés.

2. Sans Service
Pour accéder à l’application, il faudrait cibler directement l’IP d’un Pod :

```bash
bakayokobrahima@MacBook-Pro-de-BAKAYOKO kubernetes-de-a-z % kubectl exec webapp-cbb5d9dc6-bf6mq -it -- /bin/bash
root@webapp-cbb5d9dc6-bf6mq:/# curl http://10.42.2.126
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
👉 Problème : si ce Pod est supprimé ou recréé, son IP change et la commande ne fonctionne plus.

3. Avec Service
Créez un Service qui regroupe les Pods grâce au label app=webapp :

```bash
kubectl expose deployment webapp --port=80 --target-port=80 --name=webapp-service
```
Vérifiez le Service :

```bash
kubectl get svc
NAME         TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)   AGE
kubernetes   ClusterIP   10.43.0.1      <none>        443/TCP   38d
webapp       ClusterIP   10.43.62.133   <none>        80/TCP    12s
```
👉 Vous obtenez une ClusterIP stable (par ex. 10.43.62.133). Cette IP ne change pas, même si les Pods sont recréés.

4. Tester l’accès via le Service
Lancez un Pod temporaire pour tester :

```bash
kubectl run test-client --rm -it --image=busybox -- /bin/sh
```
Depuis ce Pod :

```bash
wget -qO- http://webapp-service:80
```
👉 Vous accédez à l’application via une adresse unique et stable, et Kubernetes répartit automatiquement les requêtes entre les 3 Pods disponibles.

# À retenir
Les Pods sont temporaires → leurs IP ne sont pas stables.

Les Services offrent une couche de stabilité et de scalabilité.

Ils sont indispensables pour toute application qui doit être accessible de manière fiable.

👉 Maintenant que nous avons compris l’importance des Services et leur rôle, passons à la section suivante : [Types de Services](Lab3‐‐‐etape2‐‐‐types-de-services) pour découvrir les différentes manières d’exposer vos applications dans Kubernetes.