# Nettoyage

Bravo, vous êtes arrivé à la fin du Lab2 ! Vous avez créé des Pods, déployé une application avec un Deployment, effectué un scaling horizontal et testé une mise à jour continue. Avant de passer au prochain lab, il est important de **nettoyer votre cluster** pour éviter d’accumuler des ressources inutiles.

---

## 🧹 Suppression des ressources créées

Vous pouvez supprimer les Pods et Deployments que vous avez créés avec les commandes suivantes :

### Supprimer un Pod (si encore présent) :

```bash
kubectl delete pod nginx-pod
```
> Cette commande est utile si vous avez conservé le Pod créé manuellement au début du lab.

## Supprimer le Deployment et ses Pods associés :
```bash
kubectl delete deployment nginx-deployment
```
> En supprimant le Deployment, Kubernetes supprimera automatiquement les ReplicaSets et les Pods gérés par celui-ci.

## Vérification
Pour confirmer que les ressources ont bien été supprimées :

```bash
kubectl get pods
kubectl get deployments
kubectl get rs
```
Toutes les listes devraient être vides ou ne contenir que les composants système.

👉 Félicitations ! Vous pouvez maintenant passer au Lab3 – Services & Networking pour apprendre à exposer vos applications au réseau.