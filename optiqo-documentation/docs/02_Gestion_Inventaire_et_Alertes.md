# Guide d'Utilisation : KEYS OPTIQO
## Gestion de l'Inventaire & Alertes de Stock Avancées

Le module **Inventaire** de KEYS OPTIQO est doté d'une intelligence métier qui aide le gérant à éliminer les ruptures de stock critiques et le sur-stockage logistique coûteux.

---

### 1. Paramètres de Stockage Individuel

Chaque produit enregistré dans votre base possède des indicateurs d'approvisionnement personnalisables :
- **Seuil Minimum (Alerte Min)** : Dès que le niveau du stock atteint ou descend en dessous de ce nombre, le système place automatiquement l'article en état d'alerte et l'ajoute au tableau de bord des réapprovisionnements recommandés.
- **Seuil Maximum (Seuil Max)** : Indique la capacité de stockage physique ou budgétaire optimale pour l'article. Si le stock dépasse ce seuil, un indicateur de de sur-stockage violet apparaît.
- **Quantité de Restockage par Défaut (Qté Réac.)** : La quantité idéale généralement commandée au distributeur lorsque l'article entre en rupture de stock.

---

### 2. Les Différents Alertes de Stock

Sur la table de l'inventaire, des badges de couleur dynamique signalent visuellement l'état physique du rayon :
- 🔴 **Rupture Critique (Stock = 0)** : Le produit est complètement indisponible. Les ventes de cet article sont suspendues ou à traiter en précommande immédiate.
- 🟡 **Seuil Min Atteint** : Le niveau de stock est faible (inférieur ou égal au minimum configuré). Une action de réapprovisionnement est conseillée pour éviter la rupture.
- 🟢 **Sain / Correct** : Le stock se trouve dans le cadre idéal entre le minimum d'alerte et le maximum autorisé.
- 🟣 **Sur-stockage Max** : Le stock dépasse le seuil maximum. Aucune commande ne doit être passée pour ce produit pour le moment.

---

### 3. Ajustement Manuel Rapide

Dans la table de l'inventaire, vous pouvez directement ajuster le stock d'un produit d'une simple pression grâce aux boutons **Minus (-)** et **Plus (+)** du panneau de contrôle d'unités. 
Toute mise à jour qui fait passer un produit sous son seuil déclenchera instantanément une notification visuelle d'alerte sur l'interface de l'utilisateur.

---

### 4. Bon de Commande (Purchase Order) & Flux de Réapprovisionnement

Pour un gain de temps considérable, l'application intègre un outil de gestion des commandes d'approvisionnement :
- **Calculateur Recommandé** : Le bouton "Bon de commande" en haut à droite affiche le volume d'articles total requis pour ramener vos produits en alerte à leurs niveaux optimaux (Maximum).
- **Aperçu Imprimable officiel** : Un modèle de bon de commande soigné, aux normes du magasin "KEYS OPTIQO", est généré dynamiquement avec un numéro de référence unique et la date du jour. Vous pouvez directement l'exporter ou l'imprimer en un clic grâce au bouton "Imprimer le Bon".
- **Simulation d'Approvisionnement Automatique** : Le bouton de validation permet d'injecter instantanément les quantités recommandées directement dans la base de données Firestore à vocation de démonstration ou de restockage matériel réel.
