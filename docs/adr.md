# ADR — Architecture du projet Looply

## 1. Informations générales

- **Nom du projet :** Looply
- **Auteurs :** Julie, Émilie, Timothé, Vic
- **Date :** 2026-12-11
- **Statut :** À valider

## 2. Contexte et objectifs

Looply est une marketplace de seconde main mettant en relation des particuliers pour des vêtements et objets déco. Le produit comprend les profils, les annonces, les disponibilités, la recherche géolocalisée et le paiement en ligne.

### Contraintes

- Projet initial construit en no-code / low-code avec Next.js + Firebase.
- Pics de trafic pouvant atteindre dix fois le trafic habituel.
- Ressources limitées et priorisation des tâches nécessaire.
- Conformité PSD2 pour le paiement.
- Équipe passant de 2 à 6 développeurs puis à une équipe élargie.

### Facteurs de décision

Performance · Compétences · Coût global · Support · Disponibilité · Fiabilité · Sécurité · Scalabilité · Maintenabilité.

## 3. Options considérées

### Option 1 — Conserver Next.js + Firebase

Conserver le monolithe actuel, les fonctions gérées et la structure existante.

**Avantages :** coût de changement faible, mise en œuvre rapide, faible charge opérationnelle initiale.

**Inconvénients :** couplage croissant, limites Firebase à mesurer, coordination accrue quand l'équipe grandit.

### Option 2 — Évoluer vers un modulith

Conserver un déploiement Next.js commun, mais isoler les domaines métier et les dépendances externes derrière des ports/adaptateurs.

**Avantages :** meilleur découpage, tests plus simples et préparation à des extractions ciblées.

**Inconvénients :** discipline d'équipe nécessaire, déploiement toujours commun, tests d'architecture indispensables.

### Option 3 — Passer aux microservices

Séparer les domaines en services, données et déploiements indépendants dès trois ans.

**Avantages :** mise à l'échelle et livraison autonomes.

**Inconvénients :** observabilité, réseau, cohérence des données, sécurité et coûts opérationnels plus élevés.

### Comparatif

| Critère | Monolithe | Modulith | Microservices |
| --- | --- | --- | --- |
| Scalabilité | Bonne si Firebase et les quotas conviennent | Bonne au départ, mise à l'échelle ciblée possible | Forte si les services sont autonomes |
| Fiabilité | Simplicité initiale | Frontières réduisant les régressions | Isolation possible, dépendances distribuées |
| Sécurité | Contrôles centralisés | Contrôles par domaine | Isolation fine, surface élargie |
| Maintenabilité | Diminue avec le couplage | Adaptée à une équipe de six développeurs | Exige des équipes propriétaires |
| Coût | Faible à modéré | Modéré | Élevé |
| Évolution métier | Rapide au départ | Progressive et réversible | Forte autonomie |

## 4. Décision proposée

Adopter **l'option 2 — le modulith** à un an. Conserver Next.js + Firebase au démarrage, organiser les domaines par fonctionnalités, isoler les dépendances externes et déléguer le paiement à un prestataire marketplace agréé.

Ne pas introduire Kubernetes ou des microservices pour anticiper les pics. Mesurer d'abord les latences, erreurs, quotas, coûts et tests de charge ×10 sur les services managés.

À trois ans, extraire les seuls domaines dont la charge ou le rythme de livraison justifie un service autonome. Kubernetes reste une option conditionnelle à une équipe plateforme capable de l'exploiter.

## 5. Trajectoire

### À un an

- Séparer comptes/profils, annonces, recherche, paiement/commandes et notifications.
- Ajouter observabilité, sauvegardes, alertes et tests de charge ×10.
- Étudier une extraction seulement après deux incidents majeurs sur un même domaine au cours d'un trimestre ou après une charge indépendante démontrée.

### À trois ans

- Cible possible : gateway, front, services autonomes et bases séparées selon les besoins.
- Conserver le modulith tant qu'il respecte les objectifs avec un coût inférieur.
- Évaluer Kubernetes seulement avec une équipe capacité à gérer mises à jour, sécurité, réseau et astreinte.

## 6. Liens

- [Architecture cible](Architecture-cible.md)
- [ADR-0001 — Stack technique](adr/0001-stack-technique.md)
- [ADR-0002 — Paiement](adr/0002-service-paiement.md)
- [ADR-0003 — Infrastructure](adr/0003-infrastructure-kubernetes.md)
- [ADR-0004 — Géolocalisation](adr/0004-geolocalisation.md)
- [ADR-0005 — Architecture hexagonale](adr/0005-architecture-hexagonale.md)
- [ADR-0006 — Sécurité et RGPD](adr/0006-donnees-personnelles-securite.md)
- [ADR-0007 — Rendu](adr/0007-strategie-de-rendu.md)
