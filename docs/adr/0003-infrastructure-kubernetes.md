# ADR-0003 : Infrastructure et scalabilité

- **Produit** : Looply
- **Type** : Applicatif
- **Statut** : À valider
- **Date du statut** : 2026-12-11
- **Auteurs** : Timothé (Tech Lead), Émilie (Architecte / Infra)

## 1. Contexte

- Situation actuelle : Next.js + Firebase hébergés avec des services managés.
- Contraintes : pics ×10, équipe réduite, budget limité et besoin de suivre l'application en direct.
- Horizons : services managés à un an, microservices/Kubernetes seulement si les mesures le justifient à trois ans.

## 2. Parties prenantes

| Rôle | Personne | Intérêt |
| --- | --- | --- |
| Tech Lead | Timothé | Fiabilité et déploiement |
| Architecte / Infra | Émilie | Capacité, coûts et exploitation |
| Sécurité / Conformité | Vic | Secrets, accès et audit |
| Produit / Business | Julie | Continuité et budget |

## 3. Énoncé du problème

Comment absorber les pics ×10 et suivre l'application en temps réel sans engager une complexité Kubernetes prématurée ?

## 4. Facteurs de décision

Scalabilité · fiabilité · sécurité · évolution métier · maintenabilité · coût.

## 5. Options envisagées

### Option 1 — Hébergement managé actuel

- Description : Firebase/Vercel ou équivalent avec CDN et mises à l'échelle.
- ✅ Avantages : charge opérationnelle faible et maîtrise déjà présente.
- ❌ Inconvénients : quotas et limites du fournisseur à surveiller.

### Option 2 — Kubernetes

- Description : pods, autoscaling, tableaux de bord et cluster managé.
- ✅ Avantages : contrôle fin et mise à l'échelle indépendante.
- ❌ Inconvénients : mises à jour, réseau, sécurité, astreinte et coût élevés.

### Option 3 — Conteneurs/fonctions managés

- Description : exécuter les domaines dans une plateforme managée avec métriques et autoscaling.
- ✅ Avantages : compromis entre contrôle et simplicité.
- ❌ Inconvénients : limites fournisseur et démarrage à froid à tester.

### Comparatif

| Facteur | Hébergement managé | Kubernetes | Conteneurs managés |
| --- | --- | --- | --- |
| Scalabilité | Bonne si quotas suffisants | Très bonne | Bonne |
| Fiabilité | Fournisseur opère l'infrastructure | Partagée équipe/fournisseur | Fournisseur opère l'infrastructure |
| Sécurité | Responsabilité partagée | Surface importante | Responsabilité partagée |
| Maintenabilité | Très bonne | Complexe | Bonne |
| Coût | Variable | Élevé | Variable |

## 6. Décision prise et impacts

**Option retenue : l'option 3 à un an, sans abandonner l'option 1 tant qu'elle satisfait aux objectifs.**

- ✅ Impacts positifs : simplicité, capacité mesurée et voie d'évolution.
- ❌ Impacts négatifs / risques : dépendance fournisseur et migration possible.
- Mettre en place : p95, erreurs, saturation, quotas, coûts, disponibilité et tests ×10.
- Condition de réexamen : limites atteintes, besoin de mise à l'échelle indépendante ou équipe plateforme disponible.

## Liens

- ADR liés : [0001 — Stack](0001-stack-technique.md), [0007 — Rendu](0007-strategie-de-rendu.md)
