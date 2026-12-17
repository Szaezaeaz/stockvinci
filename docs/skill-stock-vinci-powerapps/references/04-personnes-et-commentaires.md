# Personnes (noms, suggestions, alerte nouvelle personne) et commentaires

### 2.6 Personnes
- Format du nom : **« NOM Prénom »**, avec le NOM en majuscules. La saisie se fait dans deux champs, NOM et Prénom.
- **Même personne** quand le nom ne diffère que par les accents, les majuscules ou la ponctuation. La clé de comparaison est le nom sans accents, en minuscules, avec la ponctuation remplacée par des espaces.
- On garde l'orthographe déjà connue d'une personne.
- **Suggestions pendant la saisie** : les personnes connues dont le NOM ou le prénom contient ce qui est tapé (celles qui commencent par la saisie d'abord).
- **Alerte « nouvelle personne »** : avant d'attribuer ou de sortir du matériel pour un nom inconnu, l'appli demande « « DUPONT Jean » n'existe pas encore dans l'appli ». Elle propose jusqu'à 3 noms proches : faute de frappe (distance de Levenshtein ≤ 2), même NOM avec la même initiale de prénom, ou NOM et prénom inversés. Boutons : **Corriger le nom** / **Oui, créer**.
- **Personnes connues** : celles qui ont une attribution, un appareil attribué ou une ligne dans l'historique.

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
