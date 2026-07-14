# Guide Technique : KEYS OPTIQO
## Configuration, Architecture et Scripts de Compilation

Ce guide s'adresse aux développeurs et administrateurs système en charge de la maintenance, de la personnalisation ou du déploiement de la suite applicative **KEYS OPTIQO**.

---

### 1. Spécifications du Profil Technique (Stack)

- **Framework Front-End** : React 18+ (avec TypeScript pour un typage statique rigoureux des modèles patient/prescription/inventaire).
- **Assembleur / Bundler** : Vite (configuré en mode HashRouter de `react-router-dom` pour assurer une compatibilité optimale avec les navigateurs tiers dans les conteneurs d'iFrame).
- **Charte Graphique & Styles** : Tailwind CSS avec des icônes issues de la bibliothèque standard `lucide-react`.
- **Composants d'Interface** : Composants hautement modifiés et personnalisés à partir de la charte de boutons, tableaux et dialogues shadcn/ui.
- **Notifications App** : Librairie de toasts élégants `sonner`.

---

### 2. Base de Données Persistante : Firebase Firestore

KEYS OPTIQO intègre une base de données cloud NoSQL Firestore structurée selon trois collections principales et des règles de sécurité par utilisateur :

#### Schéma des Collections (`firebase-blueprint.json`) :
- **`products`** : Enregistrement de l'inventaire avec typage strict :
  - `name`: string
  - `type`: 'Solaire' | 'Correcteur' | 'Accessoire' | 'Lentille'
  - `price`: number (FCFA)
  - `stock`: number
  - `minStock`: number (default: 5)
  - `maxStock`: number (default: 50)
  - `reorderQuantity`: number (default: 15)
  - `userId`: string
- **`patients`** : Enregistrement des clients du magasin d'optique.
- **`prescriptions`** : Enregistrement des ordonnances cliniques.
- **`sales`** : Comptabilisation des ventes.
- **`shops`** : Informations de l'enseigne de la boutique.

#### Règles de Sécurité (`firestore.rules`) :
Chaque utilisateur (magasinier ou opticien) est isolé dans son espace de travail. Les requêtes en lecture, écriture et suppression requièrent d'être authentifié, et contrôlent que l'attribut `userId` correspond exactement à l'ID de session (`request.auth.uid`).

---

### 3. Commandes et Scripts Disponibles

L'ensemble des dépendances et scripts est orchestré par le gestionnaire de paquets NPM (`package.json`) :

- **Installation des dépendances** :
  ```bash
  npm install
  ```
- **Lancer le serveur de développement local** :
  Assure un chargement rapide avec rafraîchissement au changement de code :
  ```bash
  npm run dev
  ```
- **Compiler le projet de manière optimisée pour la production** :
  Vérifie les types TypeScript et génère les fichiers statiques HTML/JS compressés dans le répertoire `/dist/` :
  ```bash
  npm run build
  ```
- **Lancer le validateur de syntaxe (Linter)** :
  Exécute les règles d'analyse statique d'ESLint pour garantir qu'aucune dépendance cyclique ou variable inutilisée ne perturbe l'application :
  ```bash
  npm run lint
  ```
