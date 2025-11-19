# Scaling horizontal

L’un des grands avantages de Kubernetes est sa capacité à adapter dynamiquement le nombre de Pods en fonction de la charge. Ce mécanisme s’appelle le **scaling horizontal** : il consiste à augmenter ou réduire le nombre de réplicas d’un Deployment.

Dans cette étape, vous allez modifier le nombre de Pods Nginx pour simuler une montée en charge.

---

## Modification du nombre de réplicas

Par défaut, votre Deployment Nginx a été créé avec **2 réplicas**. Pour augmenter la capacité, vous pouvez passer à **4 réplicas** avec la commande suivante :

```bash
kubectl scale deployment nginx-deployment --replicas=4
```
Sortie attendue :

```Code
deployment.apps/nginx-deployment scaled
```

## Observation du scaling en temps réel
Pour vérifier que le scaling a bien été pris en compte, utilisez :

```bash
kubectl get deployment nginx-deployment
```
Vous devriez voir :

```Code
NAME               READY   UP-TO-DATE   AVAILABLE   AGE
nginx-deployment   4/4     4            4           5m
```
Puis listez les Pods :

```bash
kubectl get pods -l app=nginx
```
Exemple de sortie :

```Code
NAME                                READY   STATUS    RESTARTS   AGE
nginx-deployment-xxxxx-abcde        1/1     Running   0          1m
nginx-deployment-xxxxx-fghij        1/1     Running   0          1m
nginx-deployment-xxxxx-klmno        1/1     Running   0          5m
nginx-deployment-xxxxx-pqrst        1/1     Running   0          5m
```
💡 Astuce : vous pouvez aussi observer l’évolution en direct avec :

```bash
watch kubectl get pods -l app=nginx
```

👉 Passez maintenant à l’[Étape 4 – Rolling Update](Lab2--‐-Étape-4-‐--Rolling-Update) pour apprendre à mettre à jour votre application sans interruption.