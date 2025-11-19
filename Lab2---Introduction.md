# 🧪 Introduction

Bienvenue dans le deuxième lab de la série Kubernetes. Après avoir exploré l’architecture d’un cluster dans le Lab1, vous allez maintenant plonger dans les éléments fondamentaux du déploiement d’applications : les **Pods** et les **Deployments**.

Ces deux concepts sont au cœur de Kubernetes. Les Pods représentent les unités minimales d’exécution, tandis que les Deployments permettent de gérer leur cycle de vie, leur mise à l’échelle et leur mise à jour sans interruption.

Ce lab vous guidera pas à pas pour créer, observer et manipuler ces ressources essentielles.

---

## 🎯 Objectifs du Lab

- Comprendre ce qu’est un Pod et son rôle dans Kubernetes  
- Créer et déployer un Pod via un manifest YAML  
- Découvrir les Deployments et leur lien avec les ReplicaSets  
- Apprendre à scaler une application horizontalement  
- Réaliser une mise à jour continue (rolling update)  
- Nettoyer proprement les ressources créées

---

## ❓ Pourquoi Pods & Deployments ?

Dans Kubernetes, tout commence par le **Pod**. C’est l’unité de base qui encapsule un ou plusieurs conteneurs, leur stockage, leur réseau et leur configuration. Mais un Pod seul est éphémère et fragile.

C’est là qu’intervient le **Deployment** : il permet de gérer automatiquement la création, la mise à jour et la réplication des Pods. Grâce aux Deployments, vous pouvez :

- Assurer la haute disponibilité de votre application  
- Mettre à jour vos conteneurs sans interruption  
- Revenir à une version précédente en cas de problème  
- Adapter dynamiquement le nombre de Pods selon la charge

En maîtrisant ces deux ressources, vous posez les fondations solides pour déployer des applications robustes et scalables.

---

## 🧰 Présentation du cas d’usage : déploiement d’un serveur Nginx

Dans ce lab, vous allez déployer un serveur web **Nginx** en tant que Pod, puis en tant que Deployment. Ce cas d’usage simple mais concret vous permettra de :

- Visualiser la différence entre un Pod unique et un Deployment réplicable  
- Observer le comportement du cluster lors d’un scaling ou d’une mise à jour  
- Comprendre comment Kubernetes orchestre les ressources pour garantir la résilience

Nginx est léger, rapide et idéal pour illustrer les mécanismes de Kubernetes sans complexité inutile.

---

👉 Passez maintenant à l’[Étape 0 – Pré-requis](#Lab2---Étape-0---Pré-requis) pour préparer votre environnement.
