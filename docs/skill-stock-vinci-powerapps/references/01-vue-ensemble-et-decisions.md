# Vue d'ensemble et décisions de l'équipe

## 1. À quoi sert l'appli

Gérer le stock et le parc du **support informatique** : ce qui est en stock (PC, téléphones, écrans, accessoires), à qui le matériel est attribué, et tout ce qui entre et sort.

- **Qui l'utilise** : uniquement l'équipe support (quelques personnes), sur des **tablettes partagées** au support, avec une **douchette** (lecteur code-barres / QR en mode clavier : elle « tape » le code puis Entrée).
- **Pourquoi** : remplacer le suivi papier / Excel, savoir qui a quel PC, retrouver un appareil par son n° de série, préparer un audit.
- **Les trois onglets** : **Stock** (accueil), **Attribution**, **Historique**.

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
