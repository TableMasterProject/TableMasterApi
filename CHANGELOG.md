# Journal des versions de TableMaster API

Toutes les évolutions déployées de l'API sont consignées ici. Chaque release doit
indiquer les incidents corrigés, les migrations éventuelles, le SHA de l'image,
les tests exécutés et la procédure de retour arrière.

## [Non publié]

### Modifié

- `Microsoft.AspNetCore.SignalR.Client` (et `Microsoft.Extensions.Options` côté
  tests) 10.0.7 vers 10.0.16 : retire l'alerte
  NU1903 (GHSA-334f-vvp4-7g6p) sur `Microsoft.AspNetCore.SignalR.Common`.

## [1.0.2+81] - 2026-11-20

Entrée rédigée a posteriori le 22/12/2026 à partir de l'historique Git. Elle
regroupe les versions publiées depuis la `1.0.2+41` (`+47` à `+81`).

### Ajouté

- Sessions atomiques et rotation des refresh tokens (migration `009`).
- File d'envoi des notifications de réservation avec reprise (migration `010`).
- Contrôle d'appartenance d'une table à sa salle (migration `011`).
- Recherche de restaurants limitée à la zone visible de la carte.
- Pagination stable des réservations, de la plus récente à la plus ancienne.

### Modifié

- Règles de réservation centralisées : préavis, horaires, fermetures et conflit
  de table à moins de 90 minutes, sous verrou PostgreSQL.
- Migration des domaines de production et du déploiement.

### Corrigé

- Reconnexion SignalR : délais, journaux et isolation des envois.
- Filtre de recherche des restaurants par rayon.

## [1.0.2+41] - 2026-08-09

### Ajouté

- Réponses JSON versionnées pour les sondes `/health` et `/ready`.
- Supervision externe de la production avec incident GitHub et notification Discord.
- Scripts versionnés de sauvegarde, restauration de contrôle, smoke test et rollback.
- Formulaire structuré de consignation des anomalies et suivi Dependabot.

### Modifié

- Séparation de la liveness de l'API et de la readiness PostgreSQL.
- Déploiement de l'API par SHA d'image immuable.
- Association des événements Sentry à la release déployée.
- Mise à jour ciblée de Sentry ASP.NET Core de 6.6.0 à 6.8.0, sans changement de contrat API.

### Corrigé

- Healthcheck Docker rendu déterministe avec `curl` installé dans l'image runtime.

### Validation

- 184 tests xUnit, audit NuGet, build et publication de l'image Docker réussis.
- Sauvegarde PostgreSQL créée avant déploiement, `/health` et `/ready` sains.
- Smoke test de production réussi sur le commit `7ff401e64f80`.
- Incident de supervision #30 fermé automatiquement et notification Discord de rétablissement envoyée.
- Mécanisme de rollback automatique disponible vers le SHA précédent si la readiness échoue.

## [1.0.1] - 2026-07-14

### Ajouté

- Sentry ASP.NET Core, contrôles de santé API/PostgreSQL et déploiement Docker automatisé.
- Tests automatisés de l'API et image GHCR taguée par commit.

[1.0.2+81]: https://github.com/TableMasterProject/TableMasterApi/releases/tag/api-v1.0.2%2B81
[1.0.2+41]: https://github.com/TableMasterProject/TableMasterApi/releases/tag/api-v1.0.2%2B41
[1.0.1]: https://github.com/TableMasterProject/TableMasterApi/commit/13bd46489521b04956e98fef3803bb71e6346631
