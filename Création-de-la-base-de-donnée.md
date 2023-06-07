# Création de la base de données "Infrastructure"

Ce script SQL permet de créer la base de données "Infrastructure" sur PostgreSQL. Cette base de données est destinée à stocker des informations concernant les serveurs, les conteneurs et les bases de données utilisés dans un environnement d'infrastructure.
Il y aura donc 3 tables, faites de cette façon :



<img src="https://github.com/0xGuillaume/ProjetAnnuel23/assets/102509252/bf4039bc-1182-4ca4-91fe-9cb673d9e650" alt="image" width="750px">



<div style="display: flex;">

| Servers       |
|---------------|
| Hostname|
|  IP    |
| Region |
| Uptodate  |
|Os |

| Containers    |
|---------------|
| Name          |
| IP|
| UP  |
| Engine   |
|Image|

| Databases     |
|---------------|
| Name          |
|Engine|
|Size|
|Uptodate |
</div>

## Explication concrète 

Le script SQL va créer une base de données "Infrastructure" dans notre PostgreSQL, contenant notre schéma prédéfinit, ainsi que nos différentes tables.
Un second script sera ensuite utilisé pour générer de la data, et l'importer directement dans cette même base.

Nous avons décider de séparer la création de la base, du provisionnement de celle-ci, afin de pourvoir repartir from scratch, d'une base contenant nos tables mais vide pour être prêt à l'emploi.

## Ordre de création

Afin d'être plus précis, voici comment nous avons pensés notre script, et voici de quelle manière il s'exécutera 

1. Création de la base de données "Infrastructure" en utilisant la commande `CREATE DATABASE`.
2. Connexion à la base de données nouvellement créée en utilisant la commande `\connect`.
3. Création du schéma "public" s'il n'existe pas déjà en utilisant la commande `CREATE SCHEMA IF NOT EXISTS`.
4. Configuration des paramètres de session tels que le timeout, le codage client, etc.
5. Définition des options de table par défaut.
6. Création de la table "servers" avec les colonnes `hostname`, `ip`, `region`, `uptodate` et `os` pour stocker les informations sur les serveurs.
7. Création de la table "containers" avec les colonnes `Name`, `ip`, `up`, `engine` et `image` pour stocker les informations sur les conteneurs.
8. Création de la table "databases" avec les colonnes `name`, `engine`, `size` et `uptodate` pour stocker les informations sur les bases de données.



## Structure de la base de données

La base de données comprend les tables suivantes :

### Table "servers"

Cette table stocke les informations sur des serveurs utilisés dans l'infrastructure. 

- `hostname` : le nom d'hôte du serveur (type : character varying(25)).
- `ip` : l'adresse IP du serveur (type : character varying(15)).
- `region` : la région où se trouve le serveur (type : character varying(20)).
- `uptodate` : la date de la dernière mise à jour du serveur (type : date).
- `os` : le système d'exploitation du serveur (type : character varying(50)).

### Table "containers"

Cette table stocke des informations sur les conteneurs utilisés dans l'infrastructure.

- `Name` : le nom du conteneur (type : character varying(30)).
- `ip` : l'adresse IP du conteneur (type : character varying(15)).
- `up` : un indicateur indiquant si le conteneur est en cours d'exécution (type : boolean).
- `engine` : le moteur de conteneur utilisé (type : character varying(50)).
- `image` : l'image du conteneur (type : character varying(255)).

### Table "databases"

Cette table stocke des informations sur les bases de données utilisées dans l'infrastructure.

- `name` : le nom de la base de données (type : character varying(30)).
- `engine` : le moteur de base de données utilisé (type : character varying(50)).
- `size` : la taille de la base de données (type : integer).
- `uptodate` : la date de la dernière mise à jour de la base de données (type : date).


