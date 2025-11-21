# MetaDentalLink® MVP - Guide d'utilisation

## Bienvenue sur MetaDentalLink®

MetaDentalLink® est la première plateforme mondiale qui met en relation des dentistes et des modélisateurs 3D pour la conception prothétique numérique. Ce guide vous explique comment utiliser l'application selon votre rôle.

---

## Pour les dentistes

### 1. Connexion

1. Rendez-vous sur la page d'accueil de MetaDentalLink®
2. Cliquez sur **"Se connecter"**
3. Authentifiez-vous avec votre compte Manus
4. Vous serez automatiquement redirigé vers votre dashboard

### 2. Créer un nouveau cas

1. Dans votre dashboard, cliquez sur **"Nouveau cas"**
2. Remplissez le formulaire:
   - **Titre**: Nom du cas (ex: "Couronne molaire supérieure droite")
   - **Description**: Détails et consignes spécifiques
   - **Prix (USD)**: Montant que vous êtes prêt à payer
   - **Date limite**: Échéance souhaitée (optionnel)
   - **Logiciel requis**: Exocad, 3Shape, Blender, etc. (optionnel)
3. Cliquez sur **"Créer le cas"**

Le système IA MetaLink trouvera automatiquement le modélisateur le plus adapté selon:
- Le fuseau horaire (priorité au pays où il fait jour)
- Le logiciel maîtrisé
- Le niveau de compétence
- La disponibilité
- La note moyenne (≥ 4★)

### 3. Suivre vos cas

Dans votre dashboard, vous verrez tous vos cas avec leur statut:

- **En attente** 🟡: En cours d'assignation à un modélisateur
- **Assigné** 🔵: Un modélisateur travaille sur votre cas
- **En révision** 🟣: Le modélisateur a soumis une prévisualisation
- **Complété** 🟢: Cas payé et fichier final disponible

### 4. Visualiser et valider

Lorsqu'un cas passe en statut **"En révision"**:

1. Cliquez sur **"Voir détails"**
2. Visualisez le modèle 3D dans la visionneuse interactive
   - Utilisez la souris pour faire pivoter le modèle
   - Molette pour zoomer/dézoomer
   - Clic droit pour déplacer
3. Si le modèle vous convient, cliquez sur **"Valider et payer"**
4. Vous serez redirigé vers Stripe pour le paiement sécurisé
5. Après paiement, revenez sur la page du cas

### 5. Télécharger le fichier final

Une fois le paiement confirmé:

1. Un message de confirmation s'affiche
2. Cliquez sur **"Télécharger le STL final"**
3. Le fichier sera téléchargé sur votre ordinateur
4. Vous pouvez le télécharger à nouveau pendant 1 heure (lien temporaire)

**Note:** Si le lien expire, cliquez simplement à nouveau sur le bouton pour générer un nouveau lien de téléchargement.

### 6. Noter le modélisateur

Après réception du fichier final:

1. Allez dans la section **"Notation"**
2. Attribuez une note de 1 à 5 étoiles
3. Ajoutez un commentaire (optionnel)
4. Validez

Votre note aide à maintenir la qualité du réseau MetaDentalLink®.

---

## Pour les modélisateurs

### 1. Connexion

1. Rendez-vous sur la page d'accueil
2. Cliquez sur **"Se connecter"**
3. Authentifiez-vous avec votre compte Manus
4. Vous serez redirigé vers votre dashboard modélisateur

### 2. Consulter vos jobs assignés

Dans votre dashboard, vous verrez:

- **Statistiques**: Jobs complétés, note moyenne, solde
- **Liste des jobs**: Tous les jobs qui vous sont assignés
- **Statuts**:
  - **À faire** 🔵: Nouveau job à traiter
  - **En révision** 🟣: Preview soumis, en attente de validation
  - **Complété** 🟢: Payé et finalisé

### 3. Travailler sur un job

1. Cliquez sur **"Voir détails"** sur un job
2. Consultez les informations:
   - Titre et description du cas
   - Prix proposé
   - Date limite
   - Logiciel requis
   - Fichiers fournis par le dentiste (scans, photos)

### 4. Soumettre une prévisualisation

1. Créez votre modélisation 3D dans le logiciel de votre choix
2. Exportez un fichier STL en **basse résolution** pour la prévisualisation
3. Dans la page du job, cliquez sur **"Uploader Preview"**
4. Sélectionnez votre fichier STL
5. Validez

Le dentiste pourra visualiser votre travail en 3D mais ne pourra pas le télécharger avant paiement.

### 5. Soumettre le fichier final

Une fois que le dentiste a validé et payé:

1. Exportez votre modélisation en **haute résolution**
2. Cliquez sur **"Uploader Version finale"**
3. Sélectionnez le fichier STL final
4. Validez

Le fichier sera automatiquement mis à disposition du dentiste via un lien sécurisé.

### 6. Recevoir votre paiement

Lorsqu'un job est complété:

- Votre compteur **"Jobs complétés"** augmente
- Votre **solde** est crédité du montant du job
- Vous pouvez demander un retrait via la section **"Paiements"**

**Note:** Dans le MVP actuel, les paiements sont versés sur le compte de la plateforme. La fonctionnalité Stripe Connect (versements automatiques aux modélisateurs) sera ajoutée en V2.

### 7. Améliorer votre profil

Pour recevoir plus de jobs:

- Maintenez une **note moyenne élevée** (≥ 4★)
- Respectez les **délais**
- Complétez votre profil:
  - Logiciels maîtrisés
  - Langues parlées
  - Disponibilité
- Passez les **certifications Academy** (à venir)

---

## Niveaux de modélisateurs

### Junior
- **Compétences**: Travaux simples (couronnes unitaires, wax-up)
- **Accès**: Cas simples
- **Revenu estimé**: 10-15 $/cas

### Confirmé
- **Compétences**: Prothèses plurales, stellites standards
- **Accès**: Cas intermédiaires
- **Revenu estimé**: 25-40 $/cas

### Expert
- **Compétences**: Prothèses complètes, bridges complexes
- **Accès**: Cas avancés
- **Revenu estimé**: 50-70 $/cas

### Master
- **Compétences**: Full digital, implantologie, full arch
- **Accès**: Cas complexes + mentorat
- **Revenu estimé**: 80-120 $/cas

---

## Sécurité et confidentialité

### Protection des données

- Toutes les données patients sont **anonymisées**
- Les fichiers STL sont des **données techniques**, pas des données de santé
- Conformité **RGPD** et hébergement en UE
- Chiffrement **TLS/HTTPS** pour toutes les communications

### Sécurité des fichiers

- Les fichiers preview sont **verrouillés** (visualisation uniquement)
- Les fichiers finaux sont accessibles uniquement via **URLs signées temporaires**
- Chaque fichier a une **empreinte SHA-256** pour garantir l'intégrité
- Les fichiers sont stockés sur **AWS S3** avec accès contrôlé

### Paiements sécurisés

- Paiements traités par **Stripe** (leader mondial)
- Aucune donnée bancaire stockée sur MetaDentalLink®
- Conformité **PCI-DSS**
- Webhooks sécurisés avec vérification de signature

---

## Support

### Besoin d'aide ?

- **Email**: support@metadentallink.com
- **Documentation**: Consultez la documentation technique complète
- **FAQ**: Section questions fréquentes (à venir)

### Signaler un problème

Si vous rencontrez un bug ou un problème:

1. Notez les détails (page, action, message d'erreur)
2. Prenez une capture d'écran si possible
3. Contactez le support avec ces informations

---

## Charte éthique MetaDentalLink®

En utilisant la plateforme, vous acceptez:

1. **Équité mondiale**: Même tarif de base pour tous les pays
2. **Transparence totale**: Barème public, notation visible
3. **Non-discrimination**: Égalité selon origine, langue ou pays
4. **Protection des données**: Anonymisation et sécurité
5. **Respect du travail**: Paiement juste pour chaque modélisateur
6. **Formation continue**: Accès libre à l'Academy
7. **Responsabilité sociale**: 1% des revenus au fonds solidaire
8. **Traçabilité totale**: Chaque STL est signé numériquement

---

**MetaDentalLink® - Connect. Design. Deliver.**

*Le lien mondial entre dentistes et designers 3D.*
