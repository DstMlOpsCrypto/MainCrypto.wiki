# Database et Insertion des Données

## Options Considérées pour ce qui concerne le stockage des données :

### CSV (Comma-Separated Values)
- **Avantages** :
  - Simple à utiliser et à partager entre différents systèmes et utilisateurs.
- **Inconvénients** :
  - Lent pour la lecture/écriture de grandes quantités de données. Difficile à gérer pour des datasets volumineux et non conçu pour les opérations concurrentielles.
- **Gratuité** : Gratuit
- **Image Docker** : Non applicable

### Bases de Données Relationnelles (SQL)
- **Exemples** : MySQL, PostgreSQL
- **Avantages** :
  - Conformes aux principes ACID, permettent des requêtes complexes, des jointures, et la mise en place de triggers.
- **Inconvénients** :
  - Peut devenir lent avec des volumes de données très importants et peut nécessiter une configuration complexe.
- **Gratuité** : Versions open source gratuites disponibles
- **Image Docker** : Images officielles disponibles

### Bases de Données NoSQL
- **Exemples** : MongoDB, Cassandra
- **Avantages** :
  - Conçues pour gérer de grands volumes de données, schéma flexible, opérations de lecture/écriture rapides.
- **Inconvénients** :
  - Moins performantes pour les requêtes complexes, consistance non immédiate dans certains cas.
- **Gratuité** : Versions open source gratuites disponibles
- **Image Docker** : Images officielles disponibles

### Bases de Données de Séries Temporelles
- **Exemples** : InfluxDB, TimescaleDB
- **Avantages** :
  - Optimisées pour les données temporelles, très rapides pour les opérations de lecture/écriture.
- **Inconvénients** :
  - Modification et suppression de données complexes.
- **Gratuité** : Versions open source gratuites disponibles
- **Image Docker** : Images officielles disponibles

## Choix de la Solution

Nous avons opté pour PostgreSQL pour les raisons suivantes :

1. **Polyvalence** : PostgreSQL est une base de données relationnelle robuste qui peut gérer efficacement les données structurées comme les séries temporelles.

2. **Extensibilité** : PostgreSQL offre des extensions comme TimescaleDB, qui permettent d'optimiser les performances pour les données de séries temporelles si nécessaire à l'avenir.

3. **Conformité ACID** : Garantit l'intégrité des données, ce qui est crucial pour les données financières.

4. **Communauté active** : Large communauté d'utilisateurs et de développeurs, assurant un bon support et des mises à jour régulières.

5. **Gratuité et open source** : Pas de coûts de licence et philosophie open source.

6. **Containerisation facile** : Image Docker officielle disponible, facilitant le déploiement et la scalabilité.

7. **Fonctionnalités avancées** : Offre des fonctionnalités comme les triggers et les procédures stockées, utiles pour automatiser certains traitements de données.

8. **Compatibilité** : Bien supporté par de nombreux outils d'analyse de données et de machine learning.

Cette solution offre un bon équilibre entre performance, flexibilité et facilité d'utilisation pour notre projet de prédiction des cours de cryptomonnaies.



## Options Considérées pour ce qui concerne l'insertion des données :