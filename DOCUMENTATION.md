# MetaDentalLink® MVP - Documentation Technique

## Vue d'ensemble

MetaDentalLink® est une plateforme mondiale qui met en relation des dentistes et des modélisateurs 3D pour la conception prothétique numérique. L'application gère le flux complet depuis la soumission d'un cas jusqu'à la livraison du fichier STL final après paiement.

## Architecture

### Stack technique

**Frontend:**
- React 19 avec TypeScript
- Tailwind CSS 4 pour le styling
- tRPC pour la communication type-safe avec le backend
- three.js pour la visionneuse 3D STL
- wouter pour le routing
- shadcn/ui pour les composants UI

**Backend:**
- Node.js avec Express
- tRPC pour l'API type-safe
- Drizzle ORM avec MySQL/TiDB
- Stripe pour les paiements
- AWS S3 pour le stockage de fichiers

### Base de données

**Tables principales:**

1. **users** - Utilisateurs (dentistes, modélisateurs, admin)
   - Rôles: admin, dentist, modeler_junior, modeler_confirmed, modeler_expert, modeler_master
   - Champs: pays, fuseau horaire, logiciels, langues, note moyenne, jobs complétés

2. **jobs** - Cas de modélisation
   - Statuts: pending, assigned, in_review, completed
   - Champs: titre, description, prix, deadline, fichier final, URL signée

3. **job_files** - Fichiers associés aux jobs
   - Types: stl, photo, notes
   - Flag isPreviewBool pour différencier preview et final

4. **payments** - Transactions Stripe
   - Statuts: created, succeeded, failed, refunded
   - IDs Stripe: checkout session, payment intent

5. **ratings** - Notes et commentaires
   - Système 1-5 étoiles
   - Mise à jour automatique de la note moyenne

6. **webhook_events** - Événements webhook (idempotence)
   - Déduplication par event_id
   - Logs pour audit

## Fonctionnalités principales

### 1. Authentification

L'authentification utilise Manus OAuth avec JWT. Les utilisateurs sont automatiquement créés ou mis à jour lors de la connexion.

**Rôles et permissions:**
- **admin**: Accès complet, peut assigner des jobs manuellement
- **dentist**: Peut créer des jobs, voir ses jobs, payer et télécharger
- **modeler_***: Peut voir les jobs assignés, uploader preview et final

### 2. Gestion des jobs

**Flux complet:**

1. **Création** (dentiste)
   - Formulaire avec titre, description, prix, deadline, logiciel requis
   - Statut initial: pending

2. **Appariement automatique** (IA MetaLink simulée)
   - Critères: fuseau horaire, logiciel compatible, disponibilité, note ≥ 4★
   - Mise à jour: status = assigned, assignedTo = modeler.id

3. **Modélisation** (modélisateur)
   - Upload du fichier preview (visionneuse 3D verrouillée)
   - Statut: in_review

4. **Validation et paiement** (dentiste)
   - Visualisation 3D du preview
   - Bouton "Valider et payer" → Stripe Checkout
   - Redirection vers Stripe pour le paiement

5. **Webhook Stripe**
   - Événement checkout.session.completed
   - Vérification de signature
   - Déduplication via webhook_events
   - Mise à jour: paidBool = true, status = completed
   - Génération URL signée S3 pour le fichier final

6. **Téléchargement** (dentiste)
   - Bouton "Télécharger STL final" (si payé)
   - Génération d'URL signée (TTL = 1h)
   - Régénération automatique si expirée

### 3. Visionneuse 3D STL

Composant `STLViewer.tsx` utilisant three.js:

- **STLLoader**: Chargement des fichiers STL
- **OrbitControls**: Rotation, zoom, déplacement
- **Éclairage**: Lumière ambiante + 2 lumières directionnelles
- **Auto-centrage**: Calcul du bounding box et ajustement de la caméra
- **Matériau**: MeshPhongMaterial avec couleur cyan

### 4. Paiements Stripe

**Configuration:**

Variables d'environnement requises:
```
STRIPE_SECRET_KEY=sk_test_...
STRIPE_WEBHOOK_SECRET=whsec_...
APP_BASE_URL=https://votre-domaine.com
```

**Flux Stripe:**

1. POST `/api/payments/create-checkout-session`
   - Crée une Checkout Session
   - Montant = job.priceUsd × 100 (centimes)
   - Metadata: job_id, dentist_id, modeler_id
   - success_url / cancel_url

2. POST `/api/stripe/webhook`
   - Vérification signature avec STRIPE_WEBHOOK_SECRET
   - Déduplication via webhook_events.event_id
   - Traitement checkout.session.completed
   - Mise à jour DB + génération URL signée

### 5. Stockage S3 et URLs signées

**Configuration:**

Variables d'environnement requises:
```
AWS_ACCESS_KEY_ID=...
AWS_SECRET_ACCESS_KEY=...
AWS_REGION=us-east-1
S3_BUCKET=metadentallink-files
SIGNED_URL_TTL_SECONDS=3600
```

**Génération d'URL signée:**

```typescript
import { generateSignedUrl } from "./server/s3Helper";

const { url, expiresAt } = await generateSignedUrl(job.finalFileKey);
```

**Sécurité:**
- Les fichiers finaux ne sont JAMAIS publics
- Accès uniquement via URL signée temporaire
- Vérification paidBool avant génération
- Régénération automatique si expirée

## API tRPC

### Jobs Router

```typescript
trpc.jobs.create.useMutation()           // Créer un job
trpc.jobs.getById.useQuery({ id })       // Obtenir un job
trpc.jobs.myJobs.useQuery()              // Jobs du dentiste
trpc.jobs.assignedToMe.useQuery()        // Jobs du modélisateur
trpc.jobs.assign.useMutation({ jobId })  // Assigner (admin)
trpc.jobs.uploadPreview.useMutation()    // Upload preview
trpc.jobs.uploadFinal.useMutation()      // Upload final
trpc.jobs.downloadFinal.useQuery()       // URL signée
trpc.jobs.getFiles.useQuery({ jobId })   // Fichiers du job
```

### Payments Router

```typescript
trpc.payments.createCheckoutSession.useMutation({ jobId })
trpc.payments.regenerateSignedUrl.useMutation({ jobId })
trpc.payments.getByJob.useQuery({ jobId })
```

### Ratings Router

```typescript
trpc.ratings.create.useMutation({ jobId, toUser, stars, comment })
trpc.ratings.getByUser.useQuery({ userId })
trpc.ratings.getByJob.useQuery({ jobId })
```

### Users Router

```typescript
trpc.users.all.useQuery()                // Tous (admin)
trpc.users.getById.useQuery({ id })
trpc.users.updateProfile.useMutation()
trpc.users.availableModelers.useQuery()
```

## Données de test

La base de données est peuplée avec:

- **3 dentistes**: France, Espagne, Maroc
- **6 modélisateurs**: 2 junior, 2 confirmés, 1 expert, 1 master
- **5 jobs**: 1 payé/complété, 2 assignés, 2 en attente
- **1 fichier preview**: Pour tester la visionneuse 3D

**Exécuter le seed:**
```bash
pnpm tsx scripts/seed.mjs
```

## Configuration de production

### Variables d'environnement

**Stripe:**
- Passer de `sk_test_...` à `sk_live_...`
- Configurer le webhook endpoint dans le dashboard Stripe
- Récupérer le nouveau `STRIPE_WEBHOOK_SECRET`

**S3:**
- Créer un bucket privé
- Configurer les politiques IAM (GetObject uniquement)
- Activer le versioning (recommandé)

**Base de données:**
- Utiliser une base de données de production (TiDB, MySQL)
- Activer les backups automatiques
- Configurer SSL/TLS

### Webhook Stripe

1. Dans le dashboard Stripe, aller dans Developers > Webhooks
2. Ajouter un endpoint: `https://votre-domaine.com/api/stripe/webhook`
3. Sélectionner les événements: `checkout.session.completed`
4. Copier le signing secret dans `STRIPE_WEBHOOK_SECRET`

### Sécurité

- ✅ Authentification JWT avec Manus OAuth
- ✅ RBAC (Role-Based Access Control)
- ✅ Vérification signature webhook Stripe
- ✅ URLs signées S3 avec TTL
- ✅ Déduplication webhook (idempotence)
- ✅ Hashage SHA-256 des fichiers
- ✅ HTTPS obligatoire en production

## Développement

**Installer les dépendances:**
```bash
pnpm install
```

**Lancer en développement:**
```bash
pnpm dev
```

**Pousser les migrations:**
```bash
pnpm db:push
```

**Peupler la base de données:**
```bash
pnpm tsx scripts/seed.mjs
```

## Support et contact

Pour toute question ou assistance, contactez l'équipe MetaDentalLink® à support@metadentallink.com

---

**Version:** 1.0.0  
**Date:** Novembre 2025  
**Auteur:** Gidelle Frédéric - Fondateur MetaDentalLink®
