# Pods & Deployments

Bienvenue dans le deuxième lab de la série Kubernetes. Ce lab vous plonge au cœur du fonctionnement de Kubernetes en vous faisant découvrir les **Pods**, unités minimales d’exécution, et les **Deployments**, qui assurent la montée en charge, les mises à jour continues et l’auto-réparation des applications.

Vous allez manipuler vos premiers fichiers YAML, créer un Deployment Nginx, observer les ReplicaSets générés, et tester le scaling horizontal ainsi que les rolling updates.

À la fin, vous saurez déployer des applications stateless comme un pro ⚡.

---

##  Sommaire du Lab

- [Introduction](Lab2---Introduction)  
  - Objectifs du lab  
  - Pourquoi Pods & Deployments ?  
  - Présentation du cas d’usage : déploiement d’un serveur Nginx

- [Étape 0 – Pré-requis](Lab2---Étape-0---Pré-requis)  
  - Installation de kubectl, k3d, Minikube ou k3s  
  - (Optionnel) Installation de Helm  
  - Vérification du cluster

- [Étape 1 – Création d’un Pod simple](Lab2--‐--Étape-1-‐-Création-d-un-Pod-simple)  
  - Écriture d’un manifest YAML pour un Pod Nginx  
  - Commande `kubectl apply -f pod.yaml`  
  - Vérification avec `kubectl get pods`  
  - Observation du statut et des logs

- [Étape 2 – Création d’un Deployment](Lab2--‐--Étape-2--‐-Création-d-un-Deployment)  
  - Création d’un fichier `deployment.yaml`  
  - Déploiement avec `kubectl apply -f deployment.yaml`  
  - Vérification des ReplicaSets et Pods associés  
  - Commandes utiles : `kubectl get deployments`, `kubectl get rs`, `kubectl describe`

- [Étape 3 – Scaling horizontal](Lab2--‐-Étape-3-‐--Scaling-horizontal)  
  - Modification du nombre de réplicas  
  - Commande `kubectl scale deployment nginx-deployment --replicas=4`  
  - Observation du scaling en temps réel

- [Étape 4 – Rolling Update](Lab2--‐-Étape-4-‐--Rolling-Update)  
  - Mise à jour de l’image Nginx dans le Deployment  
  - Commande `kubectl set image deployment/nginx-deployment nginx=nginx:1.25`  
  - Suivi de la mise à jour avec `kubectl rollout status`  
  - Retour arrière avec `kubectl rollout undo`

- [Étape 5 – Nettoyage](Lab2--‐-Étape-5-‐--Nettoyage)  
  - Suppression des ressources créées  
  - Commandes : `kubectl delete pod`, `kubectl delete deployment`

---

## ✅ Résumé & Quiz

### Ce que vous avez appris

- La structure et le rôle d’un Pod  
- Le fonctionnement des Deployments et ReplicaSets  
- Comment scaler une application  
- Réaliser une mise à jour continue sans interruption  
- Nettoyer proprement un cluster

### Mini quiz (3 questions)

1. Quelle est la différence entre un Pod et un Deployment ?  
2. Que fait un ReplicaSet ?  
3. Quelle commande permet de revenir à la version précédente d’un Deployment ?

---

## 🗺️ Schéma visuel

Un diagramme illustrant le flux :


---

👉 Passez maintenant à l’[Introduction](Lab2---Introduction) pour commencer le lab.


