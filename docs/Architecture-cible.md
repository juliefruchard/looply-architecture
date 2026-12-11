# Architecture cible

## Synthèse

| Horizon | Architecture | Équipe | Budget mensuel indicatif |
| --- | --- | --- | --- |
| 6 mois — réalisé | Monolithe Next.js + Firebase | 2 développeurs, 1 designer | 9 000 € |
| 1 an | Modulith Next.js + services managés | 5 développeurs, 1 Lead Developer, 1 designer | 14 100 € avec loyer |
| 3 ans | Microservices possibles pour les domaines autonomes | 12 développeurs, 1 Lead Developer, 1 Lead Tech, 2 designers, 1 PO, 1 Scrum Master, 1 testeur | 34 900 € avec loyer |

## 6 mois — réalisé

- Monolithe Next.js + Firebase.
- SSG/ISR pour les pages stables.
- ISR + CDN pour les fiches annonces.
- SSR pour les pages privées.
- Équipe : 2 développeurs, 1 designer.
- Salaire brut : 3 000 € par personne.
- Loyer : aucun.
- Outils : frais de paiement et d'hébergement.

## 1 an

- Modulith organisé par domaines métier.
- Ports/adaptateurs pour Firebase, paiement, géolocalisation et notifications.
- Hébergement évolutif selon le nombre d'utilisateurs.
- Équipe : 5 développeurs, 1 Lead Developer, 1 designer.
- Salaire brut mensuel : 1 800 € par personne.
- Masse salariale : 12 600 €.
- Loyer : 1 500 €.
- Total indicatif hors outils : 14 100 € par mois.

### Déclencheurs d'extraction

| Signal | Réponse |
| --- | --- |
| Latence p95 > 500 ms pendant 15 minutes ou erreurs serveur > 1 % | Optimiser requêtes, index, cache et capacité |
| Deux incidents majeurs liés au même domaine sur un trimestre | Étudier une isolation plus forte |
| Quota ou coût > 70 % avant la fin du cycle | Ajuster capacité, index, lectures ou cache |
| Besoin de mise à l'échelle indépendante démontré | Extraire le domaine concerné derrière une interface stable |

## 3 ans

- Tente une architecture distribuée uniquement si les besoins justifient les coûts.
- Services possibles : paiement, annonces/recherche, profils/notifications.
- Kubernetes possible après preuve de capacité opérationnelle.
- Équipe : 12 développeurs, 1 Lead Developer, 1 Lead Tech, 2 designers, 1 PO, 1 Scrum Master, 1 testeur.
- Masse salariale : 34 200 €.
- Loyer : 700 €.
- Total indicatif hors outils : 34 900 € par mois.

## Hypothèses budgétaires

Les montants sont des estimations mensuelles à partir des salaires bruts fournis. Ils excluent les charges employeur, les frais variables d'hébergement/paiement, les licences et le recrutement.
