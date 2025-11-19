# 🧪 Étape 3 – Scaling horizontal

L’un des grands avantages de Kubernetes est sa capacité à adapter dynamiquement le nombre de Pods en fonction de la charge. Cette étape vous montre comment effectuer un **scaling horizontal** sur un Deployment, c’est-à-dire augmenter ou réduire le nombre de réplicas.

---

## 🔧 Modification du nombre de réplicas

Vous avez déployé un serveur Nginx avec 2 réplicas. Imaginons que vous souhaitiez en avoir 4 pour absorber plus de trafic.

Utilisez la commande suivante :

```bash
kubectl scale deployment nginx-deployment --replicas=4
```
Sortie attendue :

```Code
deployment.apps/nginx-deployment scaled
```
🔍 Observation du scaling en temps réel
Vérifiez que Kubernetes a bien lancé les nouveaux Pods :

```bash
kubectl get pods
```
Vous devriez voir 4 Pods avec le label app=nginx, tous dans le statut Running.

Exemple :

```Code
NAME                                READY   STATUS    RESTARTS   AGE
nginx-deployment-xxxxx-abcde        1/1     Running   0          10s
nginx-deployment-xxxxx-fghij        1/1     Running   0          10s
nginx-deployment-xxxxx-klmno        1/1     Running   0          2m
nginx-deployment-xxxxx-pqrst        1/1     Running   0          2m
```
💡 Astuce : vous pouvez aussi observer le nombre de réplicas via :

```bash
kubectl get deployment nginx-deployment
```
Et voir les détails avec :

```bash
kubectl describe deployment nginx-deployment
```
👉 Passez maintenant à l’Étape 4 – Rolling Update pour apprendre à mettre à jour votre application sans interruption.