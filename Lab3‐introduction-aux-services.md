# 🔹 Introduction aux Services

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
kubectl create deployment webapp --image=nginx:1.25
kubectl scale deployment webapp --replicas=3
Vérifiez les Pods :

bash
kubectl get pods -o wide
👉 Vous verrez 3 Pods avec chacun une IP différente (par ex. 10.244.0.12, 10.244.0.13, 10.244.0.14). Ces IPs sont temporaires et peuvent changer si les Pods sont recréés.

2. Sans Service
Pour accéder à l’application, il faudrait cibler directement l’IP d’un Pod :

bash
curl http://10.244.0.12
👉 Problème : si ce Pod est supprimé ou recréé, son IP change et la commande ne fonctionne plus.

3. Avec Service
Créez un Service qui regroupe les Pods grâce au label app=webapp :

bash
kubectl expose deployment webapp --port=80 --target-port=80 --name=webapp-service
Vérifiez le Service :

bash
kubectl get svc
👉 Vous obtenez une ClusterIP stable (par ex. 10.96.0.1). Cette IP ne change pas, même si les Pods sont recréés.

4. Tester l’accès via le Service
Lancez un Pod temporaire pour tester :

bash
kubectl run test-client --rm -it --image=busybox -- /bin/sh
Depuis ce Pod :

bash
wget -qO- http://webapp-service:80
👉 Vous accédez à l’application via une adresse unique et stable, et Kubernetes répartit automatiquement les requêtes entre les 3 Pods disponibles.

🧠 À retenir
Les Pods sont temporaires → leurs IP ne sont pas stables.

Les Services offrent une couche de stabilité et de scalabilité.

Ils sont indispensables pour toute application qui doit être accessible de manière fiable.