# ADR-0004 : Géolocalisation et recherche de proximité

- **Produit** : Looply
- **Type** : Fonctionnel
- **Statut** : À valider
- **Date du statut** : 2026-12-11
- **Auteurs** : Timothé (Tech Lead), Julie (Produit / Business)

## 1. Contexte

Looply doit proposer une recherche par distance sans exposer les adresses exactes des particuliers. Les coordonnées précises sont des données sensibles et doivent rester sous contrôle serveur.

- Situation actuelle : Firebase/Firestore.
- Contraintes : pics ×10, coûts de lecture, confidentialité et pertinence.
- Horizons : geohash au démarrage, base dédiée ou prestataire si les mesures le justifient.

## 2. Parties prenantes

| Rôle | Personne | Intérêt |
| --- | --- | --- |
| Tech Lead | Timothé | Recherche et intégration |
| Architecte / Infra | Émilie | Latence, coûts et quotas |
| Sécurité / Conformité | Vic | Confidentialité des positions |
| Produit / Business | Julie | Rayons et expérience utilisateur |

## 3. Énoncé du problème

Comment rechercher des annonces autour d'une position sans révéler l'adresse exacte ?

## 4. Facteurs de décision

Précision · confidentialité · scalabilité · latence · coût · maintenabilité.

## 5. Options envisagées

### Option 1 — Geohash Firestore

- Description : stocker une position approximée avec geohash et filtrer les candidats côté serveur.
- ✅ Avantages : pas de nouvelle infrastructure, mise en œuvre rapide.
- ❌ Inconvénients : lectures variables, faux candidats et filtrage supplémentaire.

### Option 2 — Base géospatiale dédiée

- Description : PostgreSQL/PostGIS ou Elasticsearch/Algolia.
- ✅ Avantages : requêtes précises et filtres riches.
- ❌ Inconvénients : nouveau composant, migration, sauvegarde et coût.

### Option 3 — API externe

- Description : géocodage/cartographie avec Google Maps ou Mapbox.
- ✅ Avantages : données cartographiques spécialisées.
- ❌ Inconvénients : quotas, frais et sous-traitance à encadrer.

### Comparatif

| Facteur | Geohash | Base géospatiale | API externe |
| --- | --- | --- | --- |
| Précision | Moyenne | Forte | Forte |
| Scalabilité | À mesurer | Bonne | Bonne |
| Sécurité | Contrôle Looply | Contrôle Looply | Sous-traitance |
| Coût | Faible au départ | Modéré | Variable |
| Maintenabilité | Simple | Expertise SQL/moteur | Dépendance externe |

## 6. Décision prise et impacts

**Option retenue : geohash Firestore au démarrage.**

- ✅ Impacts positifs : faible coût initial, réversibilité et continuité avec Firebase.
- ❌ Impacts négatifs / risques : précision limitée, lectures à surveiller.
- Mesures : zone ou distance arrondie côté public, adresse exacte jamais renvoyée.
- Condition de réexamen : latence/coût hors objectif après optimisation ou besoin de requêtes géospatiales plus riches.

## Liens

- ADR liés : [0001 — Stack](0001-stack-technique.md), [0006 — Sécurité](0006-donnees-personnelles-securite.md)
