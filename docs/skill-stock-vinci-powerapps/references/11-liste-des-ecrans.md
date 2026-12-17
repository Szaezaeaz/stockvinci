# Liste des écrans (avec captures)

Captures prises sur la version web, **avec des données fictives**, au format tablette. Elles sont dans `captures/`. Le détail des règles de chaque écran est dans les fichiers 05 à 08.

| # | Écran | Capture | Ce qu'il fait |
|---|---|---|---|
| 1 | **Connexion** | `captures/01-connexion.jpg` | Choisir son nom (ceux déjà connectés sur la tablette sont proposés) et taper son code PIN sur le pavé. En Power Apps, la connexion Microsoft le remplace. |
| 2 | **Appareil non autorisé** | `captures/02-appareil-non-autorise.jpg` | Une tablette inconnue demande l'autorisation, puis affiche un code qu'un admin approuve. Inutile en Power Apps (accès géré par le partage). |
| 3 | **Accueil / Stock** | `captures/03-accueil-stock.jpg` | Bandeau « stock faible ». Boutons Retour matériels / Sortie accessoires / Réception stock. Stats (unités, ruptures, faibles). Recherche. Sections PC / Téléphones / Accessoires avec barres de niveau ; sous-lignes Occasion et coques. |
| 4 | **Recherche d'appareil** | `captures/04-recherche-appareil.jpg` | La recherche d'accueil trouve les appareils par n° de série, détenteur ou commentaire. Bloc « 🔎 Appareils », un toucher ouvre la fiche. |
| 5 | **Fiche d'une ligne + fiche appareil** | `captures/05-fiche-ligne-et-appareil.jpg` | Pour une ligne suivie par S/N (ex. G11 Neuf) : compteurs en stock / attribués, recherche, liste des appareils. Un appareil déplié montre le modèle précis, le commentaire modifiable, les événements et « Supprimer ». |
| 6 | **Réception stock (scan)** | `captures/06-reception-stock-scan.jpg` | Onglets Quantités / Scanner. Choix du modèle (raccourci « 🖥️ Écrans »), puis scan à la chaîne. Chaque PC demande Neuf ou Occasion, puis « Ajouter N au stock ». |
| 7 | **Sortie accessoires** | `captures/07-sortie-accessoires.jpg` | Bénéficiaire NOM + Prénom, Prêt temporaire / Don, cartes des accessoires avec leur stock, commentaire et commentaires types. |
| 8 | **Attribution, volet Remis** | `captures/08-attribution-remis.jpg` | Une carte par personne : matériel (modèle + S/N), date de remise, 💬 commentaire, « Retour matériel ». Recherche et filtres par commentaire. |
| 9 | **Attribution, volet À remettre** | `captures/09-attribution-a-remettre.jpg` | Matériel préparé non remis, avec son commentaire. « ✓ Remis à … » ouvre la confirmation de remise, avec un commentaire facultatif. |
| 10 | **Attribuer du matériel** | `captures/10-attribuer-du-materiel.jpg` | Collaborateur, scan unique PC / téléphone / écran, liste ajoutée, « Choisir dans le stock », accessoires cochés par défaut, commentaire, puis « Attribuer (N appareils) ». |
| 11 | **Appareil absent de la base** | `captures/11-appareil-inconnu.jpg` | S/N inconnu scanné : PC, téléphone ou écran ? Choix du modèle (ou « 🖥️ C'est un écran »), puis Neuf / Occasion pour un PC. L'appareil est créé puis ajouté à la liste. |
| 12 | **Retour matériels** | `captures/12-retour-materiels.jpg` | Personne, puis sections Retour PC / Téléphone / Écran avec ce qu'elle a déjà coché, scan pour en ajouter, matériel secondaire « attribué », commentaire. « Valider le retour (N) ». |
| 13 | **Historique** | `captures/13-historique.jpg` | Période, export CSV, recherche, filtres par type avec leurs compteurs. Mois et jours. Chaque ligne : type, personne, détails (S/N cliquable), commentaire, « par X », delta. |
| 14 | **Menu utilisateur** | `captures/14-menu-utilisateur.jpg` | Verrouiller, changer son code et, pour un admin : gérer l'équipe, appareils autorisés, sauvegardes du serveur. En Power Apps, il reste surtout le nom de la personne connectée. |
| 15 | **Quelles données garder ?** | `captures/15-choix-donnees.jpg` | Premier lancement d'une tablette qui a ses propres données : « Garder le cloud » en grand, remplacer protégé par la saisie de REMPLACER. Propre à la version web. |

Navigation : barre du bas Stock / Attribution / Historique. Les formulaires s'ouvrent en fenêtres par-dessus l'écran.
