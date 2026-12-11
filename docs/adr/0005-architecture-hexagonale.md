# ADR-0005 : Organisation interne du code

- **Produit** : Looply
- **Type** : Applicatif
- **Statut** : À valider
- **Date du statut** : 2026-12-11
- **Auteurs** : Timothé (Tech Lead), Émilie (Architecte / Infra)

## 1. Contexte

À un an, six développeurs travailleront sur les mêmes domaines. Le code doit préserver le métier des changements de Next.js, Firebase et des prestataires pour préparer les extractions.

## 2. Parties prenantes

| Rôle | Personne | Intérêt |
| --- | --- | --- |
| Tech Lead | Timothé | Maintenabilité et tests |
| Architecte / Infra | Émilie | Évolution vers les services |
| Sécurité / Conformité | Vic | Isolation des données |
| Produit / Business | Julie | Évolution des parcours |

## 3. Énoncé du problème

Comment isoler le métier pour passer du monolithe au modulith puis vers des microservices sans réécriture totale ?

## 4. Facteurs de décision

Maintenabilité · testabilité · évolution métier · coût · préparation aux extractions.

## 5. Options envisagées

### Option 1 — Couches techniques

- Description : pages, contrôleurs, services et données organisés par technologie.
- ✅ Avantages : structure familière.
- ❌ Inconvénients : changements métier répartis, dépendances diffusées.

### Option 2 — Architecture hexagonale

- Description : métier au centre, ports/interfaces et adaptateurs externes.
- ✅ Avantages : tests indépendants, fournisseurs remplaçables, extractions possibles.
- ❌ Inconvénients : interfaces à maintenir et risque de sur-ingénierie.

### Option 3 — Découpage par fonctionnalité

- Description : dossiers métiers sans politique de dépendances imposée.
- ✅ Avantages : faible coût initial.
- ❌ Inconvénients : frontières nominales et couplage persistant.

### Comparatif

| Facteur | Couches | Hexagonale | Fonctionnalité |
| --- | --- | --- | --- |
| Testabilité | Moyenne | Forte | Variable |
| Évolution métier | Diffuse | Forte | Moyenne |
| Extraction | Complexe | Possible | Risquée |
| Maintenabilité | Bonne au départ | Bonne avec discipline | Peut dériver |
| Coût | Faible | Modéré | Faible |

## 6. Décision prise et impacts

**Option retenue : architecture hexagonale appliquée aux domaines du modulith.**

- ✅ Impacts positifs : métier testable, dépendances isolées, contrats d'extraction.
- ❌ Impacts négatifs / risques : abstractions à éviter si elles n'ont aucun bénéfice.
- Garde-fous : abstraire les fournisseurs variables/sensibles, imposer les dépendances interdites et tester les contrats.
- Condition de réexamen : si les abstractions ralentissent durablement l'équipe ou n'apportent aucun bénéfice mesurable.

## Liens

- ADR liés : [0001 — Stack](0001-stack-technique.md), [0002 — Paiement](0002-service-paiement.md)
