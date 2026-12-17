# Écrans Attribution (attribuer, remettre, volets) et Retour matériels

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
