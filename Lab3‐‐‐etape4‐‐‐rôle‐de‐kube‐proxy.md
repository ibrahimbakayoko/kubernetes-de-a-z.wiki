
## Rôle de kube-proxy

Le composant **kube-proxy** joue un rôle essentiel dans Kubernetes :  
il assure la **gestion du routage et du trafic réseau** entre les Services et les Pods.

---

## ⚙️ Fonctionnement

- **kube-proxy** s’exécute sur chaque nœud du cluster.  
- Il intercepte les requêtes réseau destinées aux Services.  
- Il met en place des règles de routage (via **iptables** ou **IPVS**) pour rediriger le trafic vers les Pods correspondants.  
- Il garantit que les Services restent accessibles même si les Pods changent d’IP ou sont recréés.

👉 En résumé : kube-proxy est le “pont” qui relie l’IP stable d’un Service aux IP dynamiques des Pods.

---

## 🔀 Gestion du routage et du trafic

- Lorsqu’un client envoie une requête à un Service (ex. `webapp-service`), kube-proxy :
  - **Intercepte la requête** grâce aux règles réseau.  
  - **Sélectionne un Pod cible** parmi ceux associés au Service (load balancing).  
  - **Redirige le trafic** vers l’IP du Pod choisi.  

- Modes de fonctionnement :
  - **iptables** : kube-proxy configure des règles de filtrage/routage dans le noyau Linux.  
  - **IPVS** : kube-proxy utilise le module IP Virtual Server pour une gestion plus performante du trafic.

---

## Démonstration pratique

### 1. Vérifier kube-proxy
Listez les Pods dans le namespace `kube-system` :
```bash
kubectl get pods -n kube-system
```
👉 Vous verrez un Pod kube-proxy sur chaque nœud.

2. Observer les règles iptables
Sur un nœud du cluster, exécutez :

```bash
sudo iptables -L -t nat | grep webapp-service
```
👉 Vous verrez les règles créées par kube-proxy pour rediriger le trafic vers les Pods du Service.

3. Vérifier le routage
Envoyez plusieurs requêtes au Service :

```bash
kubectl run test-client --rm -it --image=busybox -- /bin/sh
wget -qO- http://webapp-service:80
```
👉 kube-proxy répartira automatiquement les requêtes entre les différents Pods disponibles.

## À retenir
kube-proxy est responsable du routage réseau des Services.

Il traduit l’IP stable d’un Service en IPs dynamiques de Pods.

Il utilise iptables ou IPVS pour gérer le trafic.

Il assure la répartition de charge et la résilience des communications dans le cluster.

➡️ Maintenant que nous avons compris le rôle de kube-proxy, passons à l’[Étape 5 – Exposition d’une application](Lab3‐‐‐etape5‐‐‐exposition‐dune‐application) pour voir comment rendre une application accessible à l’extérieur du cluster.