# ADR-0006 : Données personnelles, sécurité et conformité (RGPD)

- **Produit** : Looply
- **Type** : Applicatif
- **Statut** : À valider
- **Date du statut** : 2026-12-11
- **Auteurs** : Vic (Sécurité / Conformité), Timothé (Tech Lead)

## 1. Contexte

- Situation actuelle : profils, annonces, coordonnées, messages et références de paiements dans les services Looply.
- Contraintes : RGPD, moindre collecte, droits des personnes, adresse exacte limitée, aucune donnée de carte.
- Horizons : contrôles applicatifs dès aujourd'hui, contrats et délégations maintenus à un/trois ans.

## 2. Parties prenantes

| Rôle | Personne | Intérêt |
| --- | --- | --- |
| Tech Lead | Timothé | Contrôles techniques |
| Architecte / Infra | Émilie | Sauvegarde, accès et hébergement |
| Sécurité / Conformité | Vic | RGPD, KYC et incidents |
| Produit / Business | Julie | Parcours des droits des personnes |

## 3. Énoncé du problème

Comment protéger les données personnelles au-delà des protections par défaut de Firebase ?

## 4. Facteurs de décision

Minimisation · contrôle d'accès · traçabilité · durée de conservation · maintien des droits · coûts · maintenabilité.

## 5. Options envisagées

### Option 1 — Firebase seul

- Description : Auth, règles Firestore et protections du fournisseur.
- ✅ Avantages : faible effort initial.
- ❌ Inconvénients : ne couvre pas les processus RGPD et les responsabilités organisationnelles.

### Option 2 — Renfort applicatif

- Description : moindre privilège, validation serveur, minimisation, journaux contrôlés, sauvegardes et gestion des droits.
- ✅ Avantages : contrôles adaptés au produit.
- ❌ Inconvénients : effort continu de tests et de revue.

### Option 3 — Délégation maximale

- Description : déléguer au maximum l'authentification, paiement et données spécialisées.
- ✅ Avantages : réduit certaines données détenues.
- ❌ Inconvénients : sous-traitants, transferts et responsabilités à documenter.

### Comparatif

| Facteur | Firebase seul | Renfort | Délégation |
| --- | --- | --- | --- |
| Sécurité | Base utile | Forte | Forte selon contrats |
| RGPD | Insuffisant seul | Adapté | Responsabilité conservée |
| Maintenabilité | Simple | Continue | Intégrations multiples |
| Coût | Faible | Modéré | Variable |

## 6. Décision prise et impacts

**Option retenue : renfort applicatif + délégations encadrées.**

- Moindre privilège, validation côté serveur, secrets protégés, sauvegardes/restaurations et journaux minimaux.
- Position publique arrondie ou masquée ; adresse exacte réservée aux usages autorisés.
- Aucune donnée de carte dans les systèmes Looply.
- Registre des traitements, durées de conservation, droits des personnes, contrats sous-traitants et procédure d'incident.
- ✅ Impacts positifs : réduction des risques et meilleure traçabilité.
- ❌ Impacts négatifs / risques : règles et processus à maintenir.
- Condition de réexamen : nouvel usage, nouveau pays/prestataire, incident ou résultat d'audit.

Cette décision ne remplace pas un avis juridique.

## Liens

- ADR liés : [0002 — Paiement](0002-service-paiement.md), [0004 — Géolocalisation](0004-geolocalisation.md)
