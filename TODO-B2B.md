# MetaDentalLink® B2B - Transformation Laboratoires ↔ Modélisateurs

## Phase 1 : Schéma de base de données
- [ ] Modifier les rôles : `dentist` → `lab_client`
- [ ] Ajouter la table `pricing_catalog`
- [ ] Étendre la table `users` avec `company_name`, `kyc_verified`, `wallet_balance`
- [ ] Étendre la table `jobs` avec les champs de tarification serveur
- [ ] Ajouter les champs `case_type`, `complexity`, `urgency`
- [ ] Pousser les modifications du schéma vers la base de données

## Phase 2 : Système de pricing_catalog
- [ ] Créer les helpers de base de données pour pricing_catalog
- [ ] Créer le router tRPC pour pricing_catalog (admin only)
- [ ] Implémenter le calcul automatique du prix côté serveur
- [ ] Empêcher la modification du prix côté client
- [ ] Créer l'endpoint de simulation de prix

## Phase 3 : Stripe Checkout et webhooks
- [ ] Adapter l'intégration Stripe pour utiliser jobs.price_usd
- [ ] Implémenter la génération d'URL signée après paiement
- [ ] Ajouter l'endpoint de régénération d'URL signée
- [ ] Tester le webhook avec idempotence

## Phase 4 : Interfaces utilisateur
- [ ] Créer la page d'inscription laboratoire (/register-lab)
- [ ] Modifier le dashboard dentiste → dashboard laboratoire
- [ ] Adapter le formulaire de création de job avec case_type, complexity, urgency
- [ ] Afficher le prix calculé serveur (read-only)
- [ ] Créer la visionneuse 3D verrouillée (pas de téléchargement avant paiement)

## Phase 5 : Export Exocad et sécurité
- [ ] Adapter l'export Exocad ZIP avec la nouvelle structure
- [ ] Implémenter les URLs S3 signées pour tous les téléchargements
- [ ] Renforcer le RBAC (lab_client, modeler_*, admin)
- [ ] Ajouter les middlewares de vérification de rôle

## Phase 6 : Données de test
- [ ] Créer 2 laboratoires (FR, ES)
- [ ] Créer 6 modélisateurs (niveaux variés)
- [ ] Créer 6 jobs (statuts variés)
- [ ] Peupler pricing_catalog avec 8 lignes

## Phase 7 : Tests et finalisation
- [ ] Tester le flux complet : job → preview → paiement → URL signée
- [ ] Vérifier que le prix est bien calculé serveur
- [ ] Tester l'export Exocad ZIP
- [ ] Vérifier le RBAC strict
- [ ] Créer un checkpoint final
