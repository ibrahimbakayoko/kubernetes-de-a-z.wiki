
---

## 🧱 Wiki GitHub – Pages prêtes à créer

Voici les titres et contenus suggérés pour chaque page du Wiki :

### 1. **Introduction**
- Objectifs du lab
- Pourquoi Kubernetes ?
- Présentation du cluster local utilisé

### 2. **Étape 0 – Pré-requis**
- Installation de `kubectl`, `k3d`, `Minikube`
- Vérification du cluster

### 3. **Étape 1 – Explorer le cluster**
- Commande `kubectl get nodes`
- Explication des colonnes
- Différence master / worker
- 📸 *Capture d’écran recommandée*

### 4. **Étape 2 – Composants système**
- Liste des pods dans `kube-system`
- Rôle de chaque composant
- Particularités de k3s/k3d
- 💡 *Astuce : pourquoi certains composants sont fusionnés*

### 5. **Étape 3 – Namespaces**
- Commande `kubectl get ns`
- Explication simple
- Utilisation du contexte
- 📌 *Tips : éviter `-n` à chaque commande*

### 6. **Étape 4 – Déploiement d’un pod**
- Commande `kubectl run nginx-test`
- Analyse du placement
- Accès au pod avec `kubectl exec`
- 📸 *Capture d’écran du pod en Running*

### 7. **Étape 5 – Nettoyage**
- Suppression du pod
- Bonnes pratiques

### 8. **Résumé & Quiz**
- Ce que vous avez appris
- Mini quiz (3 questions)
- Lien vers Lab2

### 9. **Schéma visuel**
- Image du cluster (déjà générée)
- Explication du flux `kubectl → kubeconfig → API Server → scheduler → nodes`

---

Souhaites-tu que je t’aide à rédiger les premières pages du Wiki ou à créer le quiz de fin de lab ? Je peux aussi t’aider à publier tout ça sur GitHub avec une structure propre et des liens fonctionnels.
