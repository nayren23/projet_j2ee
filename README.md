# projet_j2ee — fork archivé

Ce dépôt est une fourche (*fork*) de [`abdelbaki-bouzaienne/projet_j2ee`](https://github.com/abdelbaki-bouzaienne/projet_j2ee). Il conserve une copie du contenu du projet d'origine, avec des éléments liés à Java, Maven et à l'automatisation d'un déploiement de démonstration.

Cette page décrit les fichiers présents dans la copie. Elle ne prétend pas attribuer au propriétaire du fork la conception initiale de l'ensemble du projet.

## Contenu du dépôt

Le dépôt est organisé autour d'un projet Maven multi-modules :

- `server/` : module Java empaqueté en JAR, avec une classe de démonstration et des tests JUnit ;
- `webapp/` : application web Java empaquetée en WAR, avec une page JSP et sa configuration Servlet ;
- `Jenkinsfile` et `jenkinsfile_pipeline` : exemples de pipelines Jenkins pour cloner, construire et déployer l'application ;
- `deploy-webapp.yml` : playbook Ansible qui copie le WAR sur un serveur Tomcat et redémarre le service ;
- `scriptprojet1.sh`, `scriptprojet2.sh` et `scriptprojet3.sh` : scripts de préparation de machines et d'installation d'outils utilisés dans le scénario de déploiement.

## Technologies et outils présents

- Java 21
- Maven et projet multi-modules
- Jakarta Servlet et JSP
- JUnit 5 et Hamcrest
- Jenkins
- SonarQube dans les exemples de pipeline
- Apache Tomcat
- Ansible et scripts Bash

La présence de fichiers de configuration ou de scripts dans ce fork ne constitue pas, à elle seule, une preuve de mise en œuvre ou de maintien opérationnel de ces outils par le propriétaire du fork.

## Construction du projet

Le projet parent déclare Java 21 et les modules `server` et `webapp`. Avec un JDK 21 et Maven installés, la construction peut être lancée depuis la racine :

```bash
mvn clean package
```

Les artefacts sont générés dans les dossiers `target/` de chaque module. Les fichiers `target/` déjà présents dans le dépôt sont des résultats de compilation précédents et ne sont pas nécessaires pour reconstruire le projet.

## Précautions

Les scripts et configurations de déploiement dépendent d'un environnement serveur précis. Ils peuvent contenir des chemins, des adresses réseau ou des paramètres propres au laboratoire d'origine. Les lire et les adapter avant toute exécution ; ne pas les lancer tels quels sur une machine de production.

## Dépôt d'origine

- Projet source : [abdelbaki-bouzaienne/projet_j2ee](https://github.com/abdelbaki-bouzaienne/projet_j2ee)

Pour le contexte initial et les évolutions du projet, se référer au dépôt source.

## État de cette copie

Fork conservé à titre d'archive. Il n'est plus maintenu ici.
