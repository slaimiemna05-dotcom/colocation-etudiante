# Colocation étudiante

**Projet académique · Angular 21 · Java 17 · Spring Boot · PostgreSQL**

Application de gestion des logements et des réservations pour étudiants. L’interface permet de consulter les logements et de suivre les réservations. L’espace agent regroupe la gestion des logements, des propriétaires et des demandes.

## Architecture

| Module | Rôle |
| --- | --- |
| `front/` | Interface Angular et appels HTTP vers l’API sur le port 8081 |
| `back/` | API Spring Boot avec Maven, PostgreSQL et authentification JWT. Elle gère les logements, les étudiants, les agents et les réservations. |
| `Etudiant_Service/` | Module Spring Boot indépendant avec Gradle et dépendance Eureka. Il contient le modèle étudiant et constitue la base d’un microservice dédié. |

Le parcours actuel utilise les endpoints étudiants de `back/`. Le module `Etudiant_Service/` ne contient pas encore de contrôleur REST et son raccordement reste à faire.

## Démarrage local

### 1. API principale

Avec Java 17 et PostgreSQL, créer une base locale, puis définir ces variables avant de lancer l’API.

| Variables | Valeur à fournir |
| --- | --- |
| `SPRING_DATASOURCE_URL`, `SPRING_DATASOURCE_USERNAME`, `SPRING_DATASOURCE_PASSWORD` | Connexion à PostgreSQL, par exemple `jdbc:postgresql://localhost:5432/colocation` pour l’URL |
| `JWT_SECRET` | Clé de signature locale d’au moins 32 octets |
| `DEMO_AGENT_PASSWORD`, `DEMO_STUDENT_PASSWORD`, `DEMO_ADMIN_PASSWORD` | Mots de passe locaux pour les comptes de démonstration |
| `STRIPE_API_KEY` | Clé de test uniquement pour essayer le paiement |

Depuis `back/`, sous Windows :

```powershell
.\mvnw.cmd spring-boot:run
```

### 2. Interface Angular

Avec Node.js compatible Angular 21, lancer les commandes suivantes depuis `front/`.

```bash
npm ci
npm start
```

Ouvrir [http://localhost:4200](http://localhost:4200).

### 3. Module étudiant

Depuis `Etudiant_Service/`, configurer une source de données PostgreSQL propre au module puis lancer `.\gradlew.bat bootRun` sous Windows. Le client Eureka peut être désactivé en local avec `EUREKA_CLIENT_ENABLED=false` si aucun registre n’est démarré.
