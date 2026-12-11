# Guide d'installation et de prise en main — Aéria AirFresh

## 1. Prérequis

- Un navigateur web moderne à jour (Chrome, Edge, Firefox ou Safari).
- **Python 3** (ou une extension de serveur local type *VS Code Live Server* / `npx serve`).
- **Git** installé localement pour le suivi des versions.

> **Pourquoi un serveur HTTP local est-il nécessaire ?**
> Les navigateurs appliquent la politique de sécurité CORS aux balises `<script type="module">` ainsi qu'aux requêtes `fetch('./js/data/products.json')`. Ouvrir `index.html` directement par double-clic (`file:///...`) bloque le chargement des modules JavaScript ES6.

---

## 2. Récupération et lancement local

### Étape 1 : Récupérer le dépôt

```bash
git clone <URL_DU_DEPOT_GITHUB>
cd Aeria-AirFresh
```

### Étape 2 : Démarrer un serveur local

#### Avec Python 3

```bash
python -m http.server 8090
```

> Le port `8080` est souvent déjà occupé par un autre service (Oracle, autre projet Python). Le projet utilise donc `8090` par défaut dans la configuration VS Code. Pour changer de port, remplacez `8090` dans `python -m http.server 8090`, dans `.vscode/tasks.json` et dans `.vscode/launch.json`.

#### Avec la configuration VS Code fournie (F5)

1. Ouvrir **le dossier `Aeria-AirFresh`** comme racine du workspace (et non le dossier parent).
2. Appuyer sur **F5** et choisir **« Lancer Aéria AirFresh (serveur local 8090) »**.
3. La tâche `serveur-local` démarre Python sur le port `8090`, puis Chrome ouvre automatiquement `http://localhost:8090/index.html`.

La tâche est aussi accessible via **Terminal → Exécuter la tâche… → serveur-local** (`Ctrl + Maj + B`).

#### Avec VS Code Live Server

1. Ouvrir le dossier `Aeria-AirFresh` dans Visual Studio Code.
2. Cliquer sur **Go Live** dans la barre d'état ou effectuer un clic droit sur `index.html` → **Open with Live Server**.

### Étape 3 : Ouvrir dans le navigateur

Accéder à :
- Accueil : `http://localhost:8090/index.html`
- Catalogue : `http://localhost:8090/pages/products.html`
- Fiche produit : `http://localhost:8090/pages/product-detail.html?id=diff-bois-cedre`
- À propos : `http://localhost:8090/pages/about.html`
- Contact : `http://localhost:8090/pages/contact.html`

> Si vous utilisez Live Server, remplacez `8090` par le port affiché dans la barre d'état (généralement `5500`).

---

## 3. Dépannage rapide

| Symptôme | Cause probable | Solution |
| :--- | :--- | :--- |
| Le catalogue reste figé ou `product-detail.html` affiche « Chargement… » | Ouverture directe en `file://` | Lancer le serveur HTTP local (`python -m http.server 8090`) ou la tâche VS Code `serveur-local` |
| F5 ouvre une page `ERR_CONNECTION_REFUSED` | Aucun serveur ne tourne sur le port configuré | Vérifier que la tâche `serveur-local` démarre bien sur `8090` et que le port n'est pas occupé |
| `Address already in use` au démarrage | Un autre processus utilise le port `8090` | Choisir un autre port dans `tasks.json` et `launch.json` |
| Les favoris disparaissent à la fermeture | Mode navigation privée bloquant `localStorage` | Tester dans une fenêtre standard |
| Les modifications CSS ne s'affichent pas | Cache navigateur | Recharger avec `Ctrl + F5` (ou vider le cache dans DevTools) |
