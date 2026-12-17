# Sécurité de la version web et confort tablette (ce qui change en Power Apps)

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
