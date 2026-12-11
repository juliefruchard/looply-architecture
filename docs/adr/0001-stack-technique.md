# ADR-0001 : Choix de la stack technique

- **Produit** : Looply
- **Type** : Applicatif
- **Statut** : Proposée
- **Date du statut** : 2026-11-27
- **Auteurs** : Timothé (Tech Lead), Émilie (Architecte / Infra)

## 1. Contexte

### Situation actuelle (6 mois — déjà réalisé)

- Monolithe Next.js + Firebase, construit au départ par un profil non technique (no-code / low-code)
- Équipe : 2 développeurs, 1 designer

### Contraintes

- Pics de trafic ×10
- Budget et équipe (voir `../Architecture-cible.md`)
- Paiement en ligne (PSD2) et géolocalisation
- Évolution de l'équipe : 2 → 6 → équipe étendue

### Horizons concernés

- **1 an** : évoluer vers un modulith sans réécrire Next.js/Firebase.
- **3 ans** : conserver une cible microservices seulement pour les domaines autonomes.

## 2. Parties prenantes

| Rôle | Personne | Intérêt dans la décision |
| ---- | -------- | ------------------------ |
| Tech Lead | Timothé | Cohérence, maintenabilité et livraison |
| Architecte / Infra | Émilie | Scalabilité, coûts et disponibilité |
| Sécurité / Conformité | Vic | Sécurité des données et du paiement |
| Produit / Business | Julie | Délai, budget et expérience |
| Équipe de développement | — | Compétences, tests et exploitation |

## 3. Énoncé du problème

Faut-il garder, faire évoluer ou remplacer la stack actuelle (Next.js + Firebase) pour tenir les horizons 1 an et 3 ans ?

## 4. Facteurs de décision

- **Scalabilité** (pics ×10) : mesurer capacité, quotas et cache.
- **Fiabilité / disponibilité** : supervision, reprise et limites des fournisseurs.
- **Sécurité** : contrôles d'accès, secrets, données minimisées.
- **Évolution métier** : évolution du paiement et des nouvelles fonctionnalités.
- **Maintenabilité** : frontières compréhensibles par une équipe de six développeurs.
- **Coût** : éviter une migration ou une plateforme coûteuse prématurée.
- **Compétences de l'équipe** : privilégier les technologies connues au démarrage.
- **Support / communauté** : adopter des technologies documentées et maintenues.

## 5. Options envisagées

### Option 1 — Garder le monolithe Next.js + Firebase

- Description : conserver Next.js + Firebase sans restructuration forte.
- ✅ Avantages : faible coût de changement, mise en marché rapide et services managés.
- ❌ Inconvénients : couplage croissant, limites/quota à surveiller, coordination accrue.

### Option 2 — Modulith (monolithe découpé en modules)

- Description : conserver un déploiement commun mais séparer les domaines métier.
- ✅ Avantages : maintenabilité, testabilité et préparation aux extractions.
- ❌ Inconvénients : règles de frontières à imposer et déploiement commun conservé.

### Option 3 — Microservices

- Description : séparer domaines, bases et déploiements dès trois ans.
- ✅ Avantages : mise à l'échelle et livraisons autonomes.
- ❌ Inconvénients : complexité réseau, données distribuées, observabilité et coûts élevés.

### Comparatif

| Facteur Front | Angular | Vue | Next.js |
| ------- | -------- | -------- | -------- |
| Scalabilité | Bonne avec configuration | Bonne avec configuration | Adaptée au rendu hybride |
| Fiabilité | Écosystème structuré | Écosystème mature | Mature et déjà dans la stack |
| Sécurité | Bonne avec pratiques adaptées | Bonne avec pratiques adaptées | Validation serveur disponible |
| Évolution métier | Migration lourde | Migration lourde | Continuité de l'existant |
| Maintenabilité | Forte, courbe d'apprentissage | Bonne | Bonne pour l'équipe |
| Coût | Migration + formation | Migration + formation | Plus faible à court terme |
| Compétences | À acquérir | À acquérir | Déjà présentes |

| Facteur Back | Express | Java Spring Boot | Firebase |
| ------- | -------- | -------- | -------- |
| Scalabilité | À configurer | Structurée | Managée |
| Fiabilité | À instrumenter | Forte | Dépend des services managés |
| Sécurité | Responsabilité explicite | Cadre structurant | Responsabilité partagée |
| Évolution métier | Flexible | Structurée | SDK intégré |
| Maintenabilité | Flexible | Forte | Simple au départ |
| Coût | Hébergement et exploitation | Infrastructure et compétences | Variable selon usage |

| Facteur BDD | MongoDB | PostgreSQL | Firestore |
| ------- | -------- | -------- | -------- |
| Scalabilité | Horizontale | Verticale/horizontale | Managée |
| Fiabilité | Bonne | Forte | Bonne |
| Sécurité | À configurer | Contrôles relationnels | Règles et Auth à configurer |
| Géolocalisation | Index spécifiques | PostGIS | Geohash |
| Maintenabilité | Flexible | Transactions et relations | Requêtes documentaires |
| Coût | Nouveau fournisseur | Nouveau fournisseur | Existant |

## 6. Décision prise et impacts

### Option retenue

**Option 2 — Modulith**, avec Next.js + Firebase conservés au démarrage, parce qu'elle offre le meilleur compromis entre coût, équipe limitée, maintenabilité et préparation à une évolution future.

### Trajectoire

- **1 an** : organiser les domaines et extraire un service seulement après des incidents récurrents, une charge indépendante ou un besoin métier démontré.
- **3 ans** : viser des microservices pour les seuls domaines autonomes ; conserver les modules tant qu'ils restent adaptés.

### Impacts

- ✅ Positifs : migration progressive, testabilité accrue, intégrations remplaçables.
- ❌ Négatifs / risques : discipline architecturale nécessaire et déploiement commun conservé.
- Impact équipe / budget : modéré à un an ; éviter une équipe plateforme avant d'en avoir besoin.

### Condition de réexamen

Réexaminer si le test ×10 échoue après optimisation, si des quotas/coûts dépassent durablement les objectifs, ou si un domaine nécessite une mise à l'échelle indépendante.

## Liens

- `../adr.md` — note de cadrage
- `../Architecture-cible.md` — équipe et budget par horizon
- ADR liés : 0002 (paiement), 0003 (infrastructure)
