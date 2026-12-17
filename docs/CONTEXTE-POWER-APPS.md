# Vinci IT Inventory : contexte complet pour la refaire en Power Apps / Power Automate

> **À l'attention de Claude (ou de toute personne qui reprend le projet).**
> Ce document décrit entièrement l'appli « Vinci IT Inventory » telle qu'elle existe en décembre 2026, en version web (React, hébergée sur Vercel). L'objectif est de la **reconstruire dans Microsoft Power Apps (application canevas) et Power Automate**, avec les données dans **des listes SharePoint**.
> Tout ce qu'il faut savoir est ici : les fonctions, les règles métier, les données et les décisions déjà prises avec l'équipe. La partie 6 propose une traduction vers Power Platform.
> Réponds en français. Le demandeur, Yanis, travaille au support informatique. Il n'est pas développeur, mais il est à l'aise avec l'outil : explique les manipulations clic par clic dans Power Apps / Power Automate / SharePoint, et donne les formules Power Fx complètes.

---

## 1. À quoi sert l'appli

Gérer le stock et le parc du **support informatique** : ce qui est en stock (PC, téléphones, écrans, accessoires), à qui le matériel est attribué, et tout ce qui entre et sort.

- **Qui l'utilise** : uniquement l'équipe support (quelques personnes), sur des **tablettes partagées** au support, avec une **douchette** (lecteur code-barres / QR en mode clavier : elle « tape » le code puis Entrée).
- **Pourquoi** : remplacer le suivi papier / Excel, savoir qui a quel PC, retrouver un appareil par son n° de série, préparer un audit.
- **Les trois onglets** : **Stock** (accueil), **Attribution**, **Historique**.

---

## 2. Vocabulaire et objets

### 2.1 Articles de stock (« lignes de stock »)
Chaque article a une **quantité en stock**. Liste exacte :

| Section | Articles |
|---|---|
| PC portables | `G11 Neuf`, `G11 Occasion`, `G8/G10 Occasion`, `X360 Neuf`, `X360 Occasion`, `Zbook Neuf`, `Zbook Occasion` |
| Téléphones | `iPhone 16e`, `iPhone 17`, `Samsung XCOVER 7`, `Samsung A36` |
| Coques / vitres | `Coque+Vitre iPhone 16e`, `Coque+Vitre iPhone 17`, `Coque+Vitre Samsung A36`, `Coque Samsung XCOVER 7`, `Vitre Samsung XCOVER 7` |
| Accessoires | `Casque`, `Clavier`, `Souris`, `Sacoche`, `Sac à Dos`, `Écran`, `Chargeur USB-C`, `Ancien chargeur`, `Chargeur téléphone`, `Dock` |

À l'accueil :
- les PC **Occasion** s'affichent en sous-ligne sous leur modèle Neuf (G11, X360, Zbook) ;
- `G8/G10` n'existe qu'en Occasion et a sa propre ligne ;
- les coques et vitres s'affichent en sous-ligne sous leur téléphone.

### 2.2 Seuils (alerte stock faible) et maximums
`max` sert à la longueur de la barre de niveau. En dessous du `seuil`, l'article est **en alerte** : bandeau rouge en haut de l'accueil, couleur orange. À 0, il est **en rupture** (rouge).

| Article | Max | Seuil |
|---|---|---|
| G11 Neuf | 50 | 30 |
| X360 Neuf | 4 | 1 |
| Zbook Neuf | 4 | 2 |
| iPhone 16e (et sa coque) | 15 | 5 |
| iPhone 17 (et sa coque) | 2 | 1 |
| Samsung XCOVER 7 (et coque, vitre) | 20 | 5 |
| Samsung A36 (et sa coque) | 5 | 2 |
| Casque / Clavier | 10 | 2 |
| Sacoche / Souris | 20 | 6 |
| Sac à Dos | 5 | 1 |
| Dock | 10 | 3 |
| Écran | 10 | 3 |
| Chargeur USB-C | 20 | 6 |
| Chargeur téléphone | 20 | 5 |
| Ancien chargeur | 50 | 0 (pas d'alerte : on les écoule sans en racheter) |

Les PC d'occasion et les autres modèles n'ont ni seuil ni max : leur barre est pleine à 20, et seule la rupture (0) est signalée.

Les stats en haut de l'accueil sont : unités en stock (total), nombre de références, nombre de **ruptures**, nombre d'articles **faibles**.

### 2.3 Appareils suivis par n° de série
**PC, téléphones et écrans** sont suivis **un par un, par n° de série (S/N)**. Chaque appareil a :
- `serial` : n° de série, normalisé (majuscules, espaces retirés) ; c'est l'identifiant unique ;
- `kind` : `pc` | `phone` | `screen` ;
- `model` : la **ligne de stock** qui le compte (ex. `G11 Occasion`, `iPhone 16e`, `Écran`) ;
- `exactModel` : le modèle précis (ex. « HP EliteBook 660 16 inch G11 Notebook PC »), facultatif ;
- `modelName` / `productId` : ce que contenait le QR code (voir 2.5) ;
- `status` : `stock` (en stock) ou `assigned` (attribué) ;
- `holder` : la personne qui l'a (« NOM Prénom ») si attribué ;
- `note` : commentaire en cours (ex. « Mis de côté : l'utilisateur revient ») ;
- `events` : les 20 derniers événements, de la forme `{ date, action, person, note }`. Les actions possibles : Réception, Attribution, Remise, Retour, Commentaire, Import.

Règles :
- **La quantité d'une ligne de stock = les appareils en stock de cette ligne + d'éventuelles unités « sans n° de série »** (stock ancien, d'avant le suivi). La fiche d'une ligne montre l'écart et permet de « retirer du stock » les unités sans n° de série une fois les vrais appareils scannés.
- **Un PC rendu par un collaborateur repasse toujours en Occasion** (`G11 Neuf` → `G11 Occasion`).
- **Écrans** : suivis par n° de série **sans modèle**. Leur QR code ne contient que le S/N, et rien sur le carton ne donne le modèle : c'est vérifié. Ils ont tous le modèle et la ligne `Écran`. Les écrans donnés autrefois comme simple accessoire (sans S/N) se rendent encore avec une case « Écran sans n° de série ».

### 2.4 Modèles : « modèle précis » contre « ligne de l'appli »
Les familles de l'accueil regroupent plusieurs modèles précis. Un appareil garde son modèle précis, mais il est compté et affiché sous sa famille :

| Ligne (famille) | Modèles précis (nom de l'inventaire) |
|---|---|
| G11 | HP EliteBook 660 16 inch G11 Notebook PC |
| G8/G10 (Occasion seulement) | HP EliteBook 650 15.6 inch G10 Notebook PC, HP EliteBook 850 G8 Notebook PC |
| X360 | HP Elite x360 830 13 inch G11 / G10 2-in-1 Notebook PC, HP EliteBook x360 830 G8 Notebook PC, HP EliteBook x360 830 G6 |
| Zbook | HP ZBook Fury 16 G11 / G10 Mobile Workstation PC, HP ZBook Fury 17.3 inch G8, HP ZBook Fury 17 G7, HP ZBook Fury 15 G7, HP ZBook 17 G6 |
| iPhone 16e / iPhone 17 | iPhone 16e / iPhone 17 |
| Samsung XCOVER 7 / Samsung A36 | Samsung Galaxy XCover 7 / Samsung Galaxy A36 5G |

Autres modèles du parc, qui ont leur propre ligne de stock sans être affichés à l'accueil :
- **PC HP** : EliteBook 6 G1i 16 et 14 pouces, EliteBook 640 G11 et G10, EliteBook 850 G7 et G6, EliteBook 8 Flip G1i, Dragonfly G4, Elite Dragonfly G3, EliteBook 840 G8 et G7, EliteOne 800 G4 AiO ;
- **iPhone** : SE 2e et 3e génération, 13, 16, 16 Pro, 17 Pro ;
- **Samsung Galaxy** : XCover 5, A33, A34, A35, A37, A53, A54, S22, S23, S25.

Affichage : on montre la **famille** à l'accueil (« G11 ») et le **nom court du modèle précis** ailleurs : « EliteBook 660 16" G11 », sans « HP » ni « Notebook PC ».

### 2.5 La douchette et le contenu des codes
- **QR code d'un PC HP** : `NUMÉRO_DE_SÉRIE,RÉFÉRENCE_PRODUIT,NOM_MODÈLE_COMPACT,...`, par exemple `5CG1234ABC,#902F6AV,HPELITEBOOK660G11`.
  - Le modèle est reconnu en comparant le nom compact aux modèles du catalogue (mêmes mots collés, mentions génériques facultatives).
  - Si le nom est inconnu ou ambigu, on choisit le modèle à la main, et ce choix est **retenu** (alias « nom QR → modèle », ou « référence produit → modèle » quand le nom est ambigu).
- **Téléphone, écran ou simple code-barres** : le code ne contient **que le n° de série**. Il faut donc choisir le type ou le modèle avant de scanner, ou au moment où l'appli demande.
- Un code-barres de carton n'est pas forcément le S/N HP : on enregistre tel quel ce qui est scanné ou tapé.
- **Un n° de série inconnu** scanné pendant une attribution ouvre « Appareil absent de la base » : on demande si c'est un **PC, un téléphone ou un écran** (bouton « 🖥️ C'est un écran »), puis le modèle, puis, pour un PC, **Neuf ou Occasion**. L'appareil est créé, et compté en stock, avant d'être attribué.
- La douchette agit comme un clavier : le champ de scan doit avoir le focus, et la touche **Entrée** valide le code.

### 2.6 Personnes
- Format du nom : **« NOM Prénom »**, avec le NOM en majuscules. La saisie se fait dans deux champs, NOM et Prénom.
- **Même personne** quand le nom ne diffère que par les accents, les majuscules ou la ponctuation. La clé de comparaison est le nom sans accents, en minuscules, avec la ponctuation remplacée par des espaces.
- On garde l'orthographe déjà connue d'une personne.
- **Suggestions pendant la saisie** : les personnes connues dont le NOM ou le prénom contient ce qui est tapé (celles qui commencent par la saisie d'abord).
- **Alerte « nouvelle personne »** : avant d'attribuer ou de sortir du matériel pour un nom inconnu, l'appli demande « « DUPONT Jean » n'existe pas encore dans l'appli ». Elle propose jusqu'à 3 noms proches : faute de frappe (distance de Levenshtein ≤ 2), même NOM avec la même initiale de prénom, ou NOM et prénom inversés. Boutons : **Corriger le nom** / **Oui, créer**.
- **Personnes connues** : celles qui ont une attribution, un appareil attribué ou une ligne dans l'historique.

### 2.7 Attributions (« loans »)
Une attribution est le **paquet de matériel remis à une personne** en une fois : `{ id, name, date, items[], serials[], pickedUpAt?, note? }`.
- `items` : les lignes de stock sorties, par exemple `["G11 Neuf", "Souris", "Sacoche"]` ;
- `serials` : les n° de série des appareils de ce paquet ;
- `pickedUpAt` : date de **remise**. Vide = « À remettre » : le matériel est préparé mais pas encore remis.
- Un « Prêt temporaire » d'accessoires crée aussi une attribution, voir 3.5.

### 2.8 Historique (« mouvements »)
Chaque mouvement est de la forme `{ id, date, category, delta, recipient, details[], note?, by? }`.
- `category` : `Attribution`, `Remise`, `Retour matériels`, `Réception stock`, `Import inventaire`, `Sortie accessoires · prêt`, `Sortie accessoires · don`, `Suppression appareil`, `Ajustement stock` ;
- `delta` : +N pour une entrée, −N pour une sortie, 0 pour une remise (pas de mouvement de stock) ;
- `details` : par exemple `["G11 Neuf (S/N 5CG1234ABC)", "Souris"]` ;
- `by` : la personne du support qui a fait l'action.

L'historique garde les 500 derniers mouvements. Sur SharePoint, on pourra tout garder.

---

## 3. Écrans et fonctionnalités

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

### 3.4 Onglet Attribution
- En-tête avec « Importer » (import Excel, voir 3.8) et « + Attribuer du matériel ».
- Trois volets : **Remis (N)**, **À remettre (N)**, **Tout**.
- Recherche sur la personne, le n° de série, le matériel et le commentaire.
- **Filtre commentaires** : une pastille « 💬 Avec commentaire (N) », plus une pastille par commentaire utilisé (les 8 plus fréquents), par exemple « Déposé chez les assistantes (3) ».
- **Formulaire « Attribuer du matériel »** :
  1. Collaborateur : NOM et Prénom, avec suggestions.
  2. Matériel : un champ de scan unique (« Scanne un PC, un téléphone ou un écran… »).
     - Un appareil en stock est ajouté à la liste.
     - Un appareil déjà attribué est refusé (« déjà attribué à X »).
     - Un appareil inconnu ouvre la création (voir 2.5).
     - On peut aussi utiliser « Choisir dans le stock » : recherche, cartes des appareils en stock (avec leur commentaire, pour voir qu'un PC est « mis de côté »), et des boutons « + <ligne> sans n° de série (N en stock) » pour l'ancien stock.
  3. Accessoires (cases) : Souris ✔ et Sacoche ✔ par défaut, puis Sac à dos, Casque, Dock et Clavier. Si la liste contient un téléphone : « Coque + Vitre » (iPhone 16e, iPhone 17 et A36, vendues ensemble) ou « Coque » et « Vitre » (XCover 7, séparées), cochées par défaut.
  4. Commentaire facultatif.
  5. **Attribuer (N appareils)**. Vérifications : nom complet, au moins un appareil, chaque appareil toujours en stock, alerte nouvelle personne, stock suffisant pour tous les articles. Sinon : « Stock insuffisant ».
  6. Résultat : −1 pour chaque article ; les appareils passent en « attribué » à la personne (événement Attribution, commentaire) ; création d'une attribution non remise et d'une ligne d'historique « Attribution ».
- **Volet À remettre** : une carte par attribution non remise, avec le nom, « Préparé le … », les pastilles du matériel (modèle court + S/N + état) et le commentaire, modifiable. Le bouton **« ✓ Remis à NOM Prénom »** ouvre une petite fenêtre avec un commentaire facultatif (« Remis en main propre », « Déposé chez les assistantes ») et « Confirmer la remise ». Cela enregistre la date de remise, ajoute l'événement « Remise » sur les appareils et une ligne d'historique « Remise » (delta 0).
- **Volet Remis** : **une carte par personne**, triée par nom et paginée par 40.
  - Une seule attribution : la date « Remis le … », le bouton 💬 (commentaire) et le bouton « Retour matériel » sont sur la ligne du nom.
  - Plusieurs attributions : une ligne par attribution.
  - Les appareils attribués sans attribution (venus de l'import Excel) apparaissent aussi, avec « Attribué le … ».
  - « Retour matériel » ouvre le formulaire de retour **pré-rempli** avec la personne et le matériel de cette attribution.

### 3.5 Retour matériels
Formulaire « Retour matériels » :
1. **Personne qui rend** : NOM et Prénom. Si elle est connue : « Personne connue · 2 PC · 1 téléphone · 3 matériel secondaire », plus « Tout sélectionner / désélectionner ».
2. **Sections « Retour PC », « Retour Téléphone » et « Retour Écran »** :
   - le matériel **attribué à cette personne apparaît déjà coché** (on décoche ce qu'elle garde) ;
   - un champ de scan par section permet d'ajouter un appareil : s'il est attribué à quelqu'un d'autre, il sera retiré de sa fiche ; s'il est inconnu, il est créé (modèle à choisir ; un PC entre en Occasion) ;
   - un appareil du mauvais type est refusé : « X est un téléphone : utilise Retour Téléphone ».
3. **Matériel secondaire rendu** : cases pour chaque accessoire, avec la mention « attribué » sur ce que la personne avait reçu (cochées par défaut), et « Coque + Vitre » si un téléphone rendu en a.
4. Commentaire facultatif : « Mis de côté : l'utilisateur revient », « À réinstaller », « En panne / SAV ».
5. **Valider le retour (N)** :
   - chaque appareil revient en stock (**PC → Occasion**), sans détenteur, avec l'événement « Retour » ;
   - +1 pour chaque article ;
   - le matériel rendu est retiré des attributions de la personne (une attribution vide est supprimée) ;
   - une ligne d'historique « Retour matériels ».

### 3.6 Commentaires
- Commentaire facultatif à chaque changement d'état : attribution, remise, retour, sortie, fiche d'un appareil.
- Il est gardé sur l'attribution, sur les appareils (`note`, plus l'événement) et dans l'historique.
- Il est affiché en jaune (💬) partout : cartes, fiches, recherche, choix dans le stock.
- **Commentaires types** : des phrases proposées d'un toucher (voir ci-dessous), plus celles que **l'équipe enregistre** (« + Enregistrer comme commentaire type », retirables avec ×). Elles sont partagées entre toutes les tablettes.
- Deux cas réels qui ont motivé la fonction :
  - un PC remis aux assistantes alors que l'utilisateur vient le chercher au support : le commentaire « Déposé chez les assistantes » permet de le retrouver ;
  - un PC mis de côté pour quelqu'un qui revient dans 2 mois : le commentaire s'affiche quand on choisit ce PC dans le stock, donc personne ne le donne par erreur.

Phrases proposées par défaut :
- **Attribution** : « Déposé chez les assistantes », « À récupérer au support », « Prêt temporaire » ;
- **Remise** : « Remis en main propre », « Déposé chez les assistantes » ;
- **Retour** : « Mis de côté : l'utilisateur revient », « À réinstaller », « En panne / SAV » ;
- **Fiche d'un appareil** : « Mis de côté : l'utilisateur revient », « Chez les assistantes », « En panne / SAV » ;
- **Sortie accessoires** : « À rendre », « Remplacement (casse) ».

### 3.7 Onglet Historique
- **Période** : du 1er du mois à aujourd'hui par défaut, avec deux champs date. Bouton **📥 CSV**, avec séparateur « ; » et BOM UTF-8 pour Excel. Colonnes : Date, Heure, Type, Mouvement, Bénéficiaire, Quantité, Détails, Commentaire, Par.
- **Recherche** sur le nom, le n° de série, le matériel, le commentaire et l'auteur. Une recherche porte sur **tout** l'historique, sans tenir compte des dates.
- **Filtres par type**, avec le nombre de chaque : Tous, 👤 Attributions, 🤝 Remises, ↩ Retours, ↓ Réceptions (avec l'import), ↑ Sorties, ⚙ Autres.
- **Présentation** :
  - groupes par mois (le plus récent déplié), puis par jour ;
  - chaque ligne affiche l'heure, l'icône du type, le type, 👤 la personne, les détails, 💬 le commentaire, « par X », et le delta (+ vert, − rouge, ✓ bleu pour une remise) ;
  - les **n° de série sont cliquables** et ouvrent la fiche de l'appareil ;
  - les mouvements identiques faits à moins de 3 minutes d'écart sont regroupés.

### 3.8 Import d'un inventaire Excel
L'appli lit un classeur existant du parc :
- **Repérage du tableau** : dans chaque feuille, elle cherche une ligne d'en-têtes contenant « série / serial / S/N / IMEI », « modèle / model / matériel / désignation » et éventuellement « utilisateur / collaborateur / nom / attribué / affecté ».
- **Type d'appareil** : déduit du nom de la feuille (« PC », « iPhone », « Android/XCover ») ou du modèle.
- **Personne** : une valeur vide, « - », « stock », « non attribué », etc. veut dire « en stock ».
- **Avant d'importer, l'appli montre** :
  - les appareils déjà connus, qui seront ignorés ;
  - les lignes sans S/N ;
  - les **modèles inconnus** ;
  - les **conflits** (même S/N pour plusieurs personnes) : on choisit pour chacun.
- **Import** : chaque appareil est créé avec l'événement « Import ». Un appareil avec une personne est attribué à cette personne, sans créer d'attribution « paquet ». Un appareil sans personne va en stock (PC en Occasion).
- **Confidentialité** : ce classeur contient des noms d'employés. Il ne doit jamais être mis dans le code ni partagé.

### 3.9 Revenir en arrière
- **Rollback local** : les 10 dernières actions de la tablette. On peut revenir à l'état d'avant n'importe laquelle, ce qui annule aussi celles qui ont suivi.
- **Sauvegardes du serveur** (admins) : au plus une toutes les 15 minutes d'activité (gardée 3 jours), une par jour (31 jours), une avant chaque restauration et une avant un « remplacement par un appareil » (7 jours). Elles sont restaurables.
- En Power Apps : **l'historique des versions de SharePoint** remplace en grande partie ces mécanismes (voir 6).

### 3.10 Sécurité (version web)
- **Accès** :
  - comptes personnels avec un code PIN de 6 à 12 chiffres ;
  - seuls les **appareils approuvés** par un administrateur peuvent se connecter (code à vérifier, par ex. `K7F-2QM`) ;
  - verrouillage après **15 min** sans activité ;
  - 5 essais faux par compte, ou 20 par appareil, bloquent 15 min.
- **Rôles** : admin (gère l'équipe, les appareils et les sauvegardes) et membre.
- **Traçabilité** : l'historique enregistre **qui** a fait chaque action.
- **Code maître** : il sert seulement à créer ou récupérer un administrateur.
- **Premier lancement sur une tablette qui a déjà ses propres données** : « Garder le cloud » est le gros bouton. Remplacer les données de l'équipe par celles de la tablette demande de **taper REMPLACER**, et le serveur fait une sauvegarde avant.
- En Power Apps, **tout cela est remplacé par la connexion Microsoft (Entra ID) de Vinci** et par le partage de l'appli avec les seules personnes du support (voir 6).

### 3.11 Confort sur tablette
- **Clavier AZERTY propre à l'appli**, avec le bouton ⌨ dans chaque champ texte. Il existe parce que le clavier de la tablette disparaît quand la douchette est branchée.
- Le NOM se met en majuscules tout seul, et le Prénom prend une majuscule au début.
- Les champs de scan gardent le focus.
- Un bandeau « Nouvelle version disponible · Mettre à jour » s'affiche quand une mise à jour est sortie.

---

## 4. Décisions déjà prises avec l'équipe (à respecter)
1. Tout PC rendu passe en **Occasion**. L'option « Remettre en Neuf » a été évoquée, mais pas décidée.
2. Les noms des familles de PC sont **G11** et **G8/G10**, sans préfixe (pas « 660 G11 »).
3. Les écrans se suivent **par S/N seulement, sans modèle**, dans tous les onglets, comme les PC et les téléphones.
4. Le nom d'une personne s'écrit « NOM Prénom » en deux champs, sans tenir compte des accents ni des majuscules.
5. **Alerte avant de créer une nouvelle personne**, pour éviter les doublons dus aux fautes de frappe.
6. Les **alertes mail de stock faible** ont été supprimées (02/11/2026). Elles sont à refaire plus tard, probablement avec un flux Power Automate. Le bandeau d'alerte dans l'appli reste.
7. **Accès réservé à l'équipe support.**
8. **Ne jamais écraser les données de l'équipe par mégarde** : toute action destructrice demande une confirmation explicite et prévoit une sauvegarde.
9. Montrer un aperçu de tout travail visuel avant de le mettre en production.
10. Les captures et les tests se font avec des **données fictives**.

---

## 5. Données actuelles et comment les récupérer
- Aujourd'hui, toutes les données (stock, appareils, attributions, historique, commentaires types, alias QR) sont **un seul document JSON** stocké dans Upstash Redis, compressé. On le lit via l'API de l'appli web.
- Forme du document :
  ```
  {
    stock: { "<ligne de stock>": quantité },
    devices: { "<S/N>": { serial, kind, model, exactModel, modelName, productId, status, holder, note, events[] } },
    loans: [ { id, name, date, items[], serials[], pickedUpAt, note } ],
    history: [ { id, date, category, delta, recipient, details[], note, by } ],
    modelAliases: { "<NOM QR COMPACT ou #RÉFÉRENCE>": "<modèle>" },
    notePresets: [ "phrase", ... ]
  }
  ```
- **Pour migrer** : exporter ce JSON une fois (Claude Code, dans le projet de l'appli web, peut le faire), le convertir en fichiers CSV ou Excel (un par liste, voir 6.1), puis les importer dans les listes SharePoint. Ne pas coller de vraies données personnelles dans une conversation sans nécessité.

---

## 6. Proposition de traduction en Power Platform

### 6.1 Listes SharePoint (les « tables »)
| Liste | Colonnes principales | Remarques |
|---|---|---|
| **Articles** | Title (ligne de stock), Section (PC / Téléphones / Accessoires / Coques), Quantité (nombre), Seuil, Max, SuiviParSN (oui/non), LigneParente (ex. G11 Occasion → G11 Neuf ; coque → téléphone), Ordre, Icône | Une ligne par article de 2.1 |
| **Appareils** | Title (S/N, **unique, indexé**), Type (choix PC / Téléphone / Écran), LigneStock (texte ou recherche vers Articles), ModèleExact, NomQR, RéférenceProduit, Statut (choix Stock / Attribué), Détenteur (texte « NOM Prénom »), Commentaire | Plusieurs milliers de lignes possibles : voir la délégation (6.4) |
| **ÉvénementsAppareil** | SerialNumber (texte, indexé), Date, Action, Personne, Commentaire, Par | Remplace `events[]` |
| **Attributions** | Title (« NOM Prénom »), DateAttribution, Articles (texte multiligne ou JSON), NumérosSérie (texte), RemisLe (date, vide = à remettre), Commentaire, Type (Attribution / Prêt) | |
| **Mouvements** (historique) | Date, Type (choix, voir 2.8), Bénéficiaire, Delta (nombre), Détails (multiligne), Commentaire, Par (personne ou texte) | « Créé par » de SharePoint donne aussi l'auteur |
| **Personnes** (facultatif mais conseillé) | Title (« NOM Prénom »), NOM, Prénom, CléNom (sans accents ni majuscules, indexée) | Pour les suggestions et l'alerte nouvelle personne |
| **CommentairesTypes** | Title (phrase), Contexte (Attribution / Remise / Retour / Appareil / Sortie / Équipe) | |
| **CatalogueModèles** | Title (modèle exact), Type, Groupe, Ligne | Voir 2.4 |
| **AliasQR** | Title (nom QR compact ou #référence), Modèle | Choix retenus |

Activer l'**historique des versions** sur ces listes et **restreindre leurs autorisations à l'équipe support**.

### 6.2 L'appli canevas (Power Apps)
- **Format tablette.** Écrans : Accueil/Stock, Fiche ligne, Fiche appareil, Réception (deux onglets), Sortie accessoires, Attribution (trois volets), Attribuer (formulaire), Retour, Historique.
- **Douchette** : un `TextInput` qui reçoit la frappe de la douchette, avec `OnChange` ou un bouton invisible déclenché par Entrée. Garder le focus avec `SetFocus()`. Sinon, le contrôle **Barcode reader** (caméra) de Power Apps est une alternative sans douchette.
- **Analyse du QR** : `Split(code; ",")`. Premier élément = S/N, deuxième = référence produit, troisième = nom compact. Ensuite, recherche dans AliasQR, puis dans CatalogueModèles.
- **Écritures groupées** : pour une attribution ou un retour, utiliser `Patch()` sur plusieurs listes, dans l'ordre suivant :
  1. vérifier le stock ;
  2. mettre à jour les Appareils ;
  3. mettre à jour les Quantités ;
  4. créer l'Attribution ;
  5. créer le Mouvement ;
  6. créer les événements.

  Ou bien confier l'opération à un **flux Power Automate** appelé depuis l'appli, pour que tout soit fait côté serveur, en une fois.
- **Personne connectée** : `User().FullName` et `User().Email` pour la colonne « Par ». La connexion Vinci remplace les comptes, les PIN et l'approbation des appareils.
- **Accès réservé** : partager l'appli et les listes uniquement avec le groupe du support.

### 6.3 Flux Power Automate utiles
1. **Alerte stock faible** (à refaire) : quand un article d'Articles est modifié et que Quantité < Seuil (Seuil > 0), envoyer un mail ou un message Teams. Ne l'envoyer qu'au franchissement du seuil.
2. **Export CSV / Excel de l'historique** sur une période.
3. **Import du classeur d'inventaire** (une fois) : lire le tableau Excel, puis créer les Appareils.
4. *(facultatif)* une sauvegarde quotidienne des listes en Excel dans une bibliothèque.

### 6.4 Points d'attention Power Platform
- **Licences** : les listes SharePoint, Power Apps et Power Automate avec des **connecteurs standard** sont en général incluses dans Microsoft 365. Dataverse ou des connecteurs premium demanderaient des licences en plus. Vérifier ce que Vinci autorise.
- **Délégation** : avec SharePoint, les filtres et recherches non délégables sont limités à 500 lignes par défaut, 2000 au maximum. Il faut :
  - indexer `Title` (S/N), `Statut`, `Détenteur` et `LigneStock` ;
  - utiliser des filtres délégables (`Filter` avec `=` et `StartsWith`) ;
  - éviter `Search()` et `in` sur les grandes listes.
- **Accès simultanés** : plusieurs tablettes écrivent en même temps. Pour les quantités, relire juste avant d'écrire ou passer par un flux. Ou bien ne pas stocker les quantités des lignes suivies par S/N et les **calculer** : `CountRows(Filter(Appareils; LigneStock = X; Statut = "Stock"))` + unités sans S/N.
- **Unicité du S/N** : activer « Appliquer des valeurs uniques » sur la colonne de la liste Appareils.

---

## 7. Comment travailler avec ce document
1. Commencer par créer les listes SharePoint (6.1) et charger les articles de 2.1 avec leurs seuils de 2.2.
2. Construire l'appli écran par écran, dans cet ordre : Stock → Réception → Attribution → Retour → Historique → Sortie accessoires → Import.
3. Pour chaque écran, reprendre exactement les règles de la partie 3.
4. Migrer les données (5) à la fin, après des tests avec des données fictives.
5. En cas de doute sur une règle, demander à Yanis plutôt que d'inventer.
