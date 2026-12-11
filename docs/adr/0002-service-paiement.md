# ADR-0002 : Service Paiement

- **Produit** : Looply
- **Type** : Applicatif
- **Statut** : À valider
- **Date du statut** : 2026-12-11
- **Auteurs** : Vic (Sécurité) + Timothé (Tech Lead)

## 1. Contexte

Looply met en relation acheteurs et vendeurs : l'acheteur paie en ligne, le vendeur est payé après la vente et Looply peut prélever une commission.

### Contraintes

- PSD2, authentification forte et 3D Secure selon le pays.
- Encaissement pour compte de tiers soumis à des obligations réglementaires.
- KYC des vendeurs et lutte contre le blanchiment selon les obligations du prestataire.
- Aucune donnée de carte stockée par Looply.
- Pics ×10, équipe limitée et budget à contrôler.

## 2. Parties prenantes

| Rôle | Personne | Intérêt |
| --- | --- | --- |
| Tech Lead | Timothé | Fiabilité, webhooks et rapprochement |
| Architecte / Infra | Émilie | Disponibilité et montée en charge |
| Sécurité / Conformité | Vic | Conformité, données et responsabilités |
| Produit / Business | Julie | Frais, délais et parcours vendeur |

## 3. Énoncé du problème

Faut-il construire le paiement ou déléguer les flux réglementés à un prestataire sans exposer Looply à des risques disproportionnés ?

## 4. Facteurs de décision

Conformité · sécurité · scalabilité · fiabilité · évolution métier · maintenabilité · coût · délai.

## 5. Options envisagées

### Option 1 — Paiement dans le monolithe

- Description : gérer les flux, reversements et litiges dans Looply.
- ✅ Avantages : contrôle maximal du parcours.
- ❌ Inconvénients : obligations réglementaires, sécurité, KYC, rapprochement et coûts élevés.

### Option 2 — Prestataire marketplace

- Description : utiliser Stripe Connect, Mangopay, PayPal ou une solution comparable après vérification contractuelle.
- ✅ Avantages : expertise spécialisée, KYC/paiement/reversement disponibles selon l'offre et le pays.
- ❌ Inconvénients : frais variables, dépendance fournisseur et intégration à maintenir.

### Option 3 — Service interne dédié

- Description : isoler le paiement dans un service.
- ✅ Avantages : frontière technique claire.
- ❌ Inconvénients : ne résout pas les obligations réglementaires ni les données de carte, coût d'exploitation élevé.

### Comparatif

| Facteur | Monolithe | Prestataire | Service interne |
| --- | --- | --- | --- |
| Conformité | À construire | Meilleure répartition contractuelle | À construire malgré le service |
| Scalabilité | À mesurer | Gérée par le prestataire | À construire |
| Fiabilité | À superviser | SLA spécialisé | À superviser |
| Maintenabilité | Couplée | Interface stable | Complexe |
| Coût | Développement élevé | Frais par transaction | Développement + infrastructure |
| Délai | Long | Court à moyen | Long |

## 6. Décision prise et impacts

**Option retenue : déléguer à un prestataire marketplace adapté aux pays desservis.**

- ✅ Impacts positifs : charge réglementaire externalisée, mise en œuvre plus rapide, expertise spécialisée.
- ❌ Impacts négatifs / risques : frais variables, disponibilité fournisseur, litiges et responsabilités résiduelles.
- Mise en œuvre : port métier, webhook signé, traitement idempotent, journalisation sans secret ni carte, rapprochement périodique.
- Condition de réexamen : coût hors budget, incidents récurrents, couverture insuffisante ou changement réglementaire.

## Liens

- ADR liés : [0001 — Stack](0001-stack-technique.md), [0003 — Infrastructure](0003-infrastructure-kubernetes.md), [0006 — Sécurité](0006-donnees-personnelles-securite.md)
