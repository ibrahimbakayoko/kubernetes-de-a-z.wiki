## Étape 6 – Nettoyage

Après avoir testé l’exposition de votre application, il est important de **supprimer les ressources** afin de garder votre cluster propre et éviter toute consommation inutile.

---

##  Suppression des ressources

### 1. Supprimer le Service
```bash
kubectl delete -f nginx-service.yaml
```
### 2. Supprimer le Deployment
```bash
kubectl delete -f nginx-deployment.yaml
```
### 3. Vérifier que tout est supprimé
```bash
kubectl get pods
kubectl get svc
```
👉 Vous ne devriez plus voir ni Pods ni Services liés à nginx.

## Récapitulatif du Lab3
À travers ce TP, vous avez appris à :

✅ Comprendre le rôle des Services Kubernetes pour donner une IP stable aux applications.

✅ Découvrir les différents types de Services : ClusterIP, NodePort, LoadBalancer, et ExternalName.

✅ Créer un Service via un manifest YAML et l’associer aux Pods grâce aux labels.

✅ Explorer le rôle de kube-proxy dans le routage et la gestion du trafic.

✅ Exposer une application Nginx avec un Service (ClusterIP + port-forward).

✅ Tester l’accès interne et externe à l’application.

✅ Nettoyer correctement les ressources pour maintenir un cluster sain.

## Conclusion
Vous savez maintenant :

Créer et configurer un Deployment et un Service.

Comprendre les mécanismes réseau internes de Kubernetes.

Exposer vos applications de manière sécurisée et scalable.

Supprimer vos ressources proprement après vos tests.

**Félicitations, vous avez terminé le Lab3 – Services Kubernetes !**