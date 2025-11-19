# Rolling Update

Kubernetes permet de mettre à jour vos applications **sans interruption de service** grâce au mécanisme de **rolling update**. Cela signifie que les Pods sont mis à jour progressivement, un par un, tout en maintenant la disponibilité de l’application.

Dans cette étape, vous allez mettre à jour l’image Nginx de votre Deployment, suivre le déroulement de la mise à jour, puis apprendre à revenir en arrière si besoin.

---

## 🔄 Mise à jour de l’image Nginx dans le Deployment

Pour mettre à jour l’image utilisée par le Deployment, utilisez la commande suivante :

```bash
kubectl set image deployment/nginx-deployment nginx=nginx:1.25
```
💡 Cette commande modifie le conteneur nommé nginx dans le Deployment pour qu’il utilise l’image nginx:1.25.

📈 Suivi de la mise à jour
Pour suivre l’état de la mise à jour en temps réel :

```bash
kubectl rollout status deployment/nginx-deployment
```
Exemple de sortie :

```Code
deployment "nginx-deployment" successfully rolled out
```
Vous pouvez également observer les nouveaux Pods créés avec :

```bash
kubectl get pods -l app=nginx
```

↩️ Retour arrière (rollback)
Si la mise à jour pose problème, vous pouvez revenir à la version précédente avec :

```bash
kubectl rollout undo deployment/nginx-deployment
```
Et vérifier que le rollback a bien été effectué :

```bash
kubectl rollout history deployment/nginx-deployment
```
👉 Passez maintenant à l’[Étape 5 – Nettoyage](Lab2--‐-Étape-5-‐--Nettoyage) pour supprimer proprement les ressources créées pendant ce lab.