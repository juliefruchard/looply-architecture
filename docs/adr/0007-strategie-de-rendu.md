# ADR-0007 : Stratégie de rendu des pages

- **Produit** : Looply
- **Type** : Applicatif
- **Statut** : À valider
- **Date du statut** : 2026-12-11
- **Auteurs** : Timothé (Tech Lead), Julie (Produit / Business)

## 1. Contexte

Les pages publiques nécessitent SEO et performance. Les annonces doivent être à jour. Les pages privées contiennent des données personnelles et ne doivent pas être mises en cache publiquement.

## 2. Parties prenantes

| Rôle | Personne | Intérêt |
| --- | --- | --- |
| Tech Lead | Timothé | Stratégie Next.js |
| Architecte / Infra | Émilie | CDN, latence et coûts |
| Sécurité / Conformité | Vic | Cache privé |
| Produit / Business | Julie | SEO et fraîcheur |

## 3. Énoncé du problème

Quel mode de rendu utiliser selon le type de page afin de gérer les pics ×10, le SEO et la fraîcheur ?

## 4. Facteurs de décision

SEO · fraîcheur · charge serveur · cache · confidentialité · maintenabilité.

## 5. Options envisagées

### Option 1 — Tout en SSR

- Description : rendre chaque page côté serveur.
- ✅ Avantages : données à jour.
- ❌ Inconvénients : charge serveur et latence plus élevées.

### Option 2 — Tout en SSG

- Description : générer les pages à l'avance avec mises à jour côté client.
- ✅ Avantages : CDN rapide.
- ❌ Inconvénients : fraîcheur moins fiable pour les annonces.

### Option 3 — Rendu par type de page

- Description : SSG/ISR pour les pages stables, ISR/CDN pour les annonces, SSR pour les pages dynamiques.
- ✅ Avantages : équilibre SEO/fraîcheur/coût/confidentialité.
- ❌ Inconvénients : politiques de cache à documenter et tester.

### Comparatif

| Facteur | Tout SSR | Tout SSG | Rendu par type |
| --- | --- | --- | --- |
| SEO | Bon | Bon | Bon |
| Fraîcheur | Forte | Faible | Adaptée |
| Pics ×10 | Charge élevée | Faible | Faible sur public |
| Confidentialité | Contrôles nécessaires | Contrôles nécessaires | Cache privé exclu |
| Coût | Élevé | Faible | Adapté |

## 6. Décision prise et impacts

**Option retenue : rendu par type de page.**

- Pages stables : SSG/ISR.
- Fiches annonces : ISR + CDN avec revalidation à la modification.
- Compte, panier, messagerie : SSR ou rendu privé authentifié.
- Aucune donnée personnelle en cache partagé.
- ✅ Impacts positifs : performance publique, fraîcheur adaptée et charge réduite.
- ❌ Impacts négatifs / risques : cache périmé ou clé de cache incorrecte.
- Condition de réexamen : objectif de fraîcheur/SEO/latence non atteint ou incident lié au cache.

## Liens

- ADR liés : [0001 — Stack](0001-stack-technique.md), [0003 — Infrastructure](0003-infrastructure-kubernetes.md)
