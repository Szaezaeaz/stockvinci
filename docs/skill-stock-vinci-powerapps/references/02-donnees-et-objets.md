# Données : articles, seuils, appareils, modèles, attributions, historique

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
