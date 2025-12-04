Dans ce troisième lab, nous allons explorer comment **exposer une application dans Kubernetes** et comprendre les mécanismes réseau qui permettent aux Pods de communiquer entre eux et avec l’extérieur.

## 🎯 Objectif du Lab3

Comprendre comment Kubernetes :
- Donne une **IP stable** à vos applications
- Permet la **communication entre Pods**
- Expose vos applications vers l’extérieur de manière sécurisée et scalable

---

## 📑 Sommaire du Lab3

1. [Introduction aux Services](Lab3‐‐‐etape1‐‐‐introduction-aux-services)
   - Pourquoi les Services sont nécessaires
   - Différence entre IP de Pod et IP stable

2. [Types de Services](Lab3‐‐‐etape2‐‐‐types-de-services)
   - `ClusterIP` : communication interne au cluster
   - `NodePort` : exposition sur un port du nœud
   - `LoadBalancer` : intégration avec un load balancer externe
   - (optionnel) `ExternalName`

3. [Création d’un Service](Lab3‐‐‐etape3‐‐‐création-dun-service)
   - Manifest YAML pour un Service
   - Association avec les Pods via les labels

4. [Rôle de kube-proxy](Lab3‐‐‐etape4‐‐‐rôle‐de‐kube‐proxy)
   - Fonctionnement
   - Gestion du routage et du trafic

5. [Exposition d’une application](Lab3‐‐‐etape5‐‐‐exposition‐dune‐application)
   - Exemple pratique avec Nginx
   - Test de l’accès interne et externe

6. [Nettoyage](Lab3‐‐‐etape6‐‐‐suppression)
   - Suppression des Services et Pods créés

---


À la fin de ce lab, vous saurez **créer, configurer et tester différents types de Services Kubernetes** pour exposer vos applications.
Sans plus tarder, commençons par l’[Étape 1 – Introduction aux Services](Lab3‐‐‐etape1‐‐‐introduction-aux-services).
