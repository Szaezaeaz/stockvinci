# Historique, import Excel, retour en arrière / sauvegardes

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
