# Écrans Stock (accueil, fiches), Réception stock, Sortie accessoires

### 3.1 Onglet Stock (accueil)
- **Trois boutons d'action** : « ↩ Retour matériels », « ↑ Sortie accessoires », « ↓ Réception stock » (bouton principal).
- **Stats** : unités en stock, ruptures, articles faibles. Bandeau rouge « Stock faible sur … » quand un article est sous son seuil.
- **Recherche** sur les articles, les **n° de série** (3 caractères minimum), le nom de la personne qui a un appareil et les **commentaires**. Les appareils trouvés s'affichent dans un bloc « 🔎 Appareils » (20 maximum) : S/N, modèle, ligne, statut « En stock » ou « Attribué à X », et commentaire. Un toucher ouvre la fiche.
- **Sections** PC portables / Téléphones / Accessoires. Chaque ligne affiche une barre de niveau colorée et la quantité. Toucher une ligne suivie par n° de série ouvre la **liste de ses appareils**.
- **Fiche d'une ligne** (liste des appareils) :
  - compteurs « X en stock / Y attribués » ;
  - avertissement s'il y a des unités sans n° de série, avec le bouton « Retirer du stock » ;
  - recherche, puis une ligne par appareil (S/N, dernier événement, statut, commentaire) ;
  - au toucher : modèle précis, contenu du QR, **commentaire modifiable**, liste des événements, « Supprimer cet appareil » (confirmation qui précise l'effet sur le stock).
- **Un scan depuis l'accueil**, sans champ actif, ouvre la fiche de l'appareil s'il est connu, sinon la Réception stock avec ce code.

### 3.2 Réception stock (entrée en stock)
Deux onglets :
- **Quantités** : pour chaque accessoire non suivi par n° de série, des boutons − / + (avec le max affiché), puis Valider. Cela crée une ligne d'historique « Réception stock ».
- **Scanner PC / téléphones / écrans** :
  - on choisit d'abord le modèle des codes sans modèle (liste des modèles, ou raccourci « 🖥️ Écrans »), puis on scanne à la chaîne ;
  - chaque code ajoute une ligne : S/N, modèle (reconnu depuis le QR ou choisi), et pour un PC **Neuf / Occasion** à choisir, avec « Tout en Neuf / Tout en Occasion » ;
  - un S/N déjà connu est refusé (« déjà enregistré ») ;
  - le bouton « Ajouter N au stock » crée les appareils (statut stock, événement Réception), ajoute +1 à chaque ligne de stock et crée une ligne d'historique.

### 3.3 Sortie accessoires
Pour les accessoires seulement (pas les PC, téléphones ni écrans) :
- **Bénéficiaire** : NOM et Prénom, avec l'alerte nouvelle personne ;
- **Type** : **Prêt temporaire** (crée aussi une attribution) ou **Don (définitif)** ;
- choix des articles par cartes, en grisant ceux qui ne sont plus en stock ;
- commentaire facultatif.

L'appli retire 1 du stock de chaque article et crée une ligne d'historique « Sortie accessoires · prêt » ou « · don ».
