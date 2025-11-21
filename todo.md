# MetaDentalLink® MVP - Liste des tâches

## Phase 1 : Base de données et modèles
- [x] Étendre le schéma users avec les champs spécifiques (role, tz, level, softwares, languages, rating_avg, jobs_completed, available_bool, kyc_verified_bool, wallet_balance)
- [x] Créer la table jobs
- [x] Créer la table job_files
- [x] Créer la table payments
- [x] Créer la table ratings
- [x] Créer la table webhook_events
- [x] Pousser les migrations vers la base de données

## Phase 2 : API et logique métier
- [x] Implémenter les helpers de base de données pour jobs
- [x] Implémenter les helpers de base de données pour payments
- [x] Implémenter les helpers de base de données pour ratings
- [x] Créer les endpoints API pour la gestion des jobs (create, get, assign, upload-preview, upload-final, download-final)
- [x] Créer les endpoints API pour les paiements (create-checkout-session, regenerate-signed-url)
- [x] Créer les endpoints API pour les ratings (create, get)
- [x] Implémenter l'algorithme d'appariement automatique (IA MetaLink)

## Phase 3 : Intégration Stripe et S3
- [x] Configurer Stripe SDK et créer l'endpoint create-checkout-session
- [x] Implémenter le webhook Stripe avec vérification de signature
- [x] Implémenter la déduplication des webhooks via webhook_events
- [x] Configurer AWS S3 pour le stockage des fichiers
- [x] Implémenter la génération d'URLs signées S3
- [x] Implémenter la régénération automatique des URLs expirées

## Phase 4 : Interfaces utilisateur
- [x] Créer la page de login/register
- [x] Créer le dashboard admin
- [x] Créer l'espace dentiste (liste des cas, nouveau cas, détails d'un cas)
- [x] Créer l'espace modélisateur (liste des jobs assignés, upload preview/final)
- [x] Créer la page de profil utilisateur
- [x] Créer la page de notation
- [x] Implémenter la navigation et le layout global
- [x] Ajouter le support bilingue FR/EN

## Phase 5 : Visionneuse 3D
- [x] Installer three.js et STLLoader
- [x] Créer le composant de visionneuse 3D
- [x] Intégrer la visionneuse dans la page de détails du job
- [x] Implémenter le verrouillage du téléchargement avant paiement
- [x] Ajouter les contrôles de caméra et l'éclairage

## Phase 6 : Données de test
- [x] Créer 3 dentistes (FR, ES, MA)
- [x] Créer 6 modélisateurs (2 junior, 2 confirmés, 1 expert, 1 master)
- [x] Créer 5 jobs actifs (dont 1 payé, 2 assignés, 2 en attente)
- [x] Créer des ratings de démonstration

## Phase 7 : Tests et finalisation
- [x] Tester le flux complet de création de job
- [x] Tester l'appariement automatique
- [x] Tester l'upload de fichiers
- [x] Tester la visionneuse 3D
- [x] Tester le paiement Stripe (mode test)
- [x] Tester le webhook et le déblocage du fichier final
- [x] Tester la génération d'URLs signées
- [x] Tester le système de notation
- [x] Créer un checkpoint

## Phase 8 : Documentation et livraison
- [x] Créer la documentation technique
- [x] Créer le guide d'utilisation
- [x] Préparer les instructions de déploiement
- [x] Livrer l'application à l'utilisateur

## Bugs à corriger
- [x] Corriger l'erreur 404 sur la page d'accueil

## Nouvelles fonctionnalités à ajouter
- [x] Étendre le schéma jobs avec les champs DentalDB (patient, arcade, dents, type restauration, matériau, teinte)
- [x] Ajouter les champs d'horodatage (started_at, delivered_preview_at, delivered_final_at)
- [x] Créer le formulaire "Bon de commande" pour les dentistes
- [x] Générer un PDF bon de commande automatiquement
- [x] Créer l'endpoint export Exocad ZIP
- [x] Créer la page détails de job pour les modélisateurs
- [x] Ajouter les boutons d'action (télécharger scans, export Exocad, upload preview/final)
- [x] Implémenter la génération du ZIP avec arborescence Exocad
- [x] Créer les templates XML, JSON et CSV pour le bon de commande
- [x] Tester le flux complet

## Améliorations UX
- [x] Ajouter une page de sélection de rôle pour faciliter les tests
- [x] Améliorer la navigation pour accéder facilement aux différents espaces

## Pages légales
- [x] Créer la page CGV (/terms) avec contenu juridique complet
- [x] Créer la page Mentions légales (/legal)
- [x] Créer la page Politique de confidentialité (/privacy)
- [x] Créer la page Cookies (/cookies)
- [x] Ajouter les liens dans le footer de toutes les pages
- [ ] Implémenter la génération PDF (fonctionnalité future)

## Amélioration page d'accueil
- [x] Rendre l'accès modélisateur clairement visible avec boutons distincts

## Solution hybride OAuth + inscription dédiée
- [x] Créer le système de stockage de rôle avant OAuth (paramètre URL)
- [x] Modifier le callback OAuth pour attribuer le rôle stocké
- [x] Créer la page d'inscription dentiste (/register-dentist)
- [x] Créer la page d'inscription modélisateur (/register-modeler)
- [x] Modifier la page d'accueil pour rediriger vers les bons formulaires
- [x] Empêcher le changement de rôle après inscription (rôle fixé au callback OAuth)
- [x] Renforcer la sécurité backend (middlewares dentistProcedure et modelerProcedure)
- [x] Empêcher l'accès croisé entre espaces dentiste et modélisateur (RoleGuard)
- [ ] Supprimer la page /select-role (optionnel, peut rester pour les anciens utilisateurs)
