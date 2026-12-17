# Traduction Power Platform : listes SharePoint, appli canevas, flux, pièges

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

## 7. Comment travailler avec ce document
1. Commencer par créer les listes SharePoint (6.1) et charger les articles de 2.1 avec leurs seuils de 2.2.
2. Construire l'appli écran par écran, dans cet ordre : Stock → Réception → Attribution → Retour → Historique → Sortie accessoires → Import.
3. Pour chaque écran, reprendre exactement les règles de la partie 3.
4. Migrer les données (5) à la fin, après des tests avec des données fictives.
5. En cas de doute sur une règle, demander à Yanis plutôt que d'inventer.
