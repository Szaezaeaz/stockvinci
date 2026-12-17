# Douchette, QR codes, appareil inconnu

### 2.5 La douchette et le contenu des codes
- **QR code d'un PC HP** : `NUMÉRO_DE_SÉRIE,RÉFÉRENCE_PRODUIT,NOM_MODÈLE_COMPACT,...`, par exemple `5CG1234ABC,#902F6AV,HPELITEBOOK660G11`.
  - Le modèle est reconnu en comparant le nom compact aux modèles du catalogue (mêmes mots collés, mentions génériques facultatives).
  - Si le nom est inconnu ou ambigu, on choisit le modèle à la main, et ce choix est **retenu** (alias « nom QR → modèle », ou « référence produit → modèle » quand le nom est ambigu).
- **Téléphone, écran ou simple code-barres** : le code ne contient **que le n° de série**. Il faut donc choisir le type ou le modèle avant de scanner, ou au moment où l'appli demande.
- Un code-barres de carton n'est pas forcément le S/N HP : on enregistre tel quel ce qui est scanné ou tapé.
- **Un n° de série inconnu** scanné pendant une attribution ouvre « Appareil absent de la base » : on demande si c'est un **PC, un téléphone ou un écran** (bouton « 🖥️ C'est un écran »), puis le modèle, puis, pour un PC, **Neuf ou Occasion**. L'appareil est créé, et compté en stock, avant d'être attribué.
- La douchette agit comme un clavier : le champ de scan doit avoir le focus, et la touche **Entrée** valide le code.
