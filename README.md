# RoomBook API

Projet fictif du TP « Automatisation du pipeline CI/CD » (module DevOps).
Gestion des réservations de salles : une salle ne peut pas être réservée deux fois
sur le même créneau, ni au-delà de sa capacité.

## Construire et tester

    mvn clean verify

## Lancer

    java -jar target/roombook-api-1.0.0-SNAPSHOT.jar


## CI/CD avec GitHub Actions

Ce projet utilise GitHub Actions pour automatiser
la compilation et les tests avec Maven.

### Workflow CI RoomBook

- Déclenchement automatique lors d'un push sur main.
- Exécution lors d'une Pull Request vers main.
- Installation de Java 17 (Temurin).
- Utilisation du cache Maven.
- Compilation et exécution des tests avec :

```bash
mvn clean verify
```

Le workflow est défini dans :
`.github/workflows/ci.yml`
