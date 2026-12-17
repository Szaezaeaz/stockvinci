---
name: stock-vinci-powerapps
description: Contexte complet de l'appli « Stock Vinci » (Vinci IT Inventory, gestion du stock et du parc du support informatique Vinci) pour la reconstruire dans Power Apps, Power Automate et SharePoint. À utiliser dès que Yanis parle de Stock Vinci, de l'appli de stock du support, ou de son portage en Power Apps / Power Automate / listes SharePoint.
---

# Stock Vinci → Power Apps

**Objectif** : reconstruire l'appli web « Vinci IT Inventory » (React, version de décembre 2026) dans **Power Apps** (appli canevas, format tablette) et **Power Automate**, avec les données dans des **listes SharePoint**.

**Comment travailler** :
- Répondre en français.
- Yanis (support informatique) n'est pas développeur : donner les manipulations clic par clic et les formules Power Fx complètes. Dans Power Fx en français, le séparateur des arguments est `;`.
- En cas de doute sur une règle, lui demander plutôt que d'inventer.

## Lire seulement ce qui sert à la tâche
Les détails sont dans `references/`. **N'ouvrir que les fichiers utiles** à la tâche en cours.

| Fichier | Contenu | Sections citées dans les fichiers |
|---|---|---|
| `references/01-vue-ensemble-et-decisions.md` | Rôle de l'appli, utilisateurs, **décisions de l'équipe à respecter** | 1, 4 |
| `references/02-donnees-et-objets.md` | Articles de stock, seuils et max, appareils suivis par S/N, familles et modèles, attributions, historique | 2.1 à 2.4, 2.7, 2.8 |
| `references/03-douchette-et-qr.md` | Contenu des QR codes, reconnaissance du modèle, appareil inconnu | 2.5 |
| `references/04-personnes-et-commentaires.md` | Format des noms, suggestions, alerte « nouvelle personne », commentaires et commentaires types | 2.6, 3.6 |
| `references/05-stock-reception-sortie.md` | Écran Stock (accueil, recherche, fiches), Réception stock, Sortie accessoires | 3.1 à 3.3 |
| `references/06-attribution-et-retour.md` | Attribuer du matériel, remise, volets Remis / À remettre, Retour matériels | 3.4, 3.5 |
| `references/07-historique-import-sauvegardes.md` | Historique (filtres, CSV), import Excel, retour en arrière | 3.7 à 3.9 |
| `references/08-securite-et-tablette.md` | Sécurité de la version web, confort tablette, ce qui disparaît avec Power Apps | 3.10, 3.11 |
| `references/09-power-platform.md` | **Listes SharePoint proposées**, organisation de l'appli, flux, licences, délégation, accès simultanés, ordre de construction | 6, 7 |
| `references/10-migration-des-donnees.md` | Forme des données actuelles (JSON) et migration | 5 |
| `references/11-liste-des-ecrans.md` | **Liste des 15 écrans** et ce que fait chacun, avec le nom de la capture | — |

Captures d'écran (données fictives, format tablette) : dans `captures/`. N'ouvrir une image que pour voir la mise en page d'un écran précis.

**Code source de la version web** : dépôt GitHub privé `yaniscones/stockvinci` (React).
- Fichiers clés : `src/hooks/useInventory.js` (toutes les règles de stock), `src/components/*` (écrans), `src/utils/models.js` (modèles), `src/config/*` (articles, seuils, commentaires types).
- La version en ligne (https://stockvinci.vercel.app) demande un compte et un appareil approuvé : elle n'est pas consultable par Claude.

Exemples :
- « crée les listes SharePoint » → 09, puis 02 ;
- « fais l'écran Attribution » → 11 (pour la mise en page), 06, puis 04 et 03 au besoin ;
- « le flux d'alerte stock faible » → 09 et 02 (seuils).

## L'essentiel en bref
- **Trois onglets** : Stock (accueil), Attribution, Historique. Tablettes partagées au support, avec une **douchette** qui tape le code puis Entrée.
- **PC, téléphones et écrans** sont suivis **un par un par n° de série**. Les accessoires sont suivis en quantités.
- **Familles de PC** : G11, G8/G10 (Occasion seulement), X360, Zbook, chacune en Neuf et Occasion. **Téléphones** : iPhone 16e, iPhone 17, Samsung XCOVER 7, Samsung A36, avec leurs coques et vitres. **Écrans** : une seule ligne « Écran », sans modèle.
- **Mouvements** :
  - Réception stock (+) ;
  - Sortie accessoires, en prêt ou en don (−) ;
  - Attribution (−), puis Remise (0) ;
  - Retour matériels (+), où **un PC rendu repasse toujours en Occasion**.
- **Commentaire facultatif** sur chaque changement d'état. L'historique indique **qui** a fait l'action.

## Règles à ne jamais oublier
1. Seule l'équipe support doit accéder à l'appli et aux données. Avec Power Apps : connexion Microsoft, et appli et listes partagées avec le seul groupe support.
2. Ne jamais écraser ni supprimer de données par mégarde : demander une confirmation explicite et garder une sauvegarde (historique des versions SharePoint).
3. Demander confirmation avant de créer une **nouvelle personne**, en proposant les noms proches (fautes de frappe).
4. Écrans : **n° de série seulement**. Leur QR code ne contient que le S/N.
5. Données personnelles : le classeur d'inventaire et les vraies données contiennent des noms d'employés. Travailler avec des **données fictives**, et ne jamais les mettre en dur dans l'appli.
6. Montrer un aperçu de tout travail visuel avant la mise en service.
7. Les alertes mail de stock faible sont à refaire plus tard (flux Power Automate), seulement si Yanis le demande.
