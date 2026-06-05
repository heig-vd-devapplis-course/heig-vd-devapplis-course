---
marp: true
theme: custom-marp-theme
size: 16:9
paginate: true
author: L. Delafontaine et N. Romano
description:
  SQLite et PHP - du modèle à l'implémentation pour le cours DévAppliS à la
  HEIG-VD, Suisse
url: https://heig-vd-devapplis-course.github.io/heig-vd-devapplis-course/01-contenus-du-cours/03-sqlite-et-php-du-modele-a-limplementation/presentation.html
header:
  "[**SQLite et PHP : du modèle à
  l'implémentation**][contenu-complet-sur-github]"
footer:
  "[**HEIG-VD**](https://heig-vd.ch) - [DévAppliS Course
  2025-2026](https://github.com/heig-vd-devapplis-course/heig-vd-devapplis-course)
  - [CC BY-SA 4.0][license]"
headingDivider: 6
math: mathjax
---

# SQLite et PHP : du modèle à l'implémentation

<!--
_class: lead
_paginate: false
-->

[<img src="https://raw.githubusercontent.com/primer/octicons/refs/heads/main/icons/mark-github-24.svg" style="vertical-align: middle; width: 32px;" alt="GitHub logo"> `github.com/heig-vd-devapplis-course`](https://github.com/heig-vd-devapplis-course/heig-vd-devapplis-course)

<small>L. Delafontaine et N. Romano.</small>

<small>Ce travail est sous licence [CC BY-SA 4.0][license].</small>

![bg opacity:0.05][illustration-principale]

<style>
section { font-size: 26px; }
</style>

## Deux grandes familles de bases de données

<div class="two-columns">
<div>

- **Client-serveur** : un processus serveur dédié gère les données et répond aux
  requêtes des clients via le réseau
- **Embarquée** (_embedded_) : la bibliothèque est intégrée à l'application, les
  données vivent dans un fichier local

</div>
<div>

![SQLite vs PostgreSQL](https://miro.medium.com/v2/resize:fit:720/format:webp/1*CeZMplGgtwVfB8pPNmBLYw.png)

<small>[SQLite vs PostgreSQL - Performance Comparison](https://medium.com/pythonic-af/sqlite-vs-postgresql-performance-comparison-46ba1d39c9c8)</small>

</div>
</div>

## Client-serveur vs Embarqué

<div class="two-columns">
<div>

**Client-serveur**

- Serveur dédié, toujours actif
- Connexion via TCP/IP + authentification
- Gestion des accès concurrents
- Rôles, permissions, réplication
- Adapté à plusieurs applications et utilisateurs

</div>
<div>

**Embarqué**

- Aucun serveur à démarrer
- Accès direct à un fichier local
- Intégré dans le processus applicatif
- Zéro configuration, déploiement immédiat
- Adapté à une application unique

</div>
</div>

## SGBD client-serveur

<div class="two-columns">
<div>

![height:60px](images/postgresql.svg)

**PostgreSQL** : vous le connaissez déjà (_Modélisation de données_,
_Infrastructure de données_)

- Open-source, standards SQL stricts
- Types avancés (JSON, géométrie...)
- Référence pour les applications web de production

</div>
<div>

![height:60px](images/mariadb.svg)

**MariaDB** : fork open-source de MySQL, très répandu dans le monde du web

- Stack **LAMP** classique : Linux, Apache, MariaDB, PHP
- Vous allez le voir en _ProgServ2_
- Interface identique du point de vue de l'application (PDO, TCP, auth)

</div>
</div>

## SGBD embarqués

<div class="two-columns">
<div>

![height:60px](images/sqlite.svg)

**SQLite** : la base de données embarquée la plus utilisée au monde

- Présente sur chaque smartphone (Android, iOS)
- Intégrée nativement dans PHP
- Fichier unique, zéro configuration, syntaxe SQL standard

</div>
<div>

![height:60px](images/duckdb.svg)

**DuckDB** : système OLAP embarqué

- Même principe (fichier, pas de serveur)
- Optimisé pour les agrégations analytiques sur de grands volumes
- Lit nativement des fichiers CSV, Parquet, JSON

</div>
</div>

## Pourquoi SQLite dans ce cours ?

- **Intégré nativement à PHP** : disponible directement via `PDO`, sans
  installation supplémentaire
- **Idéal pour apprendre** : on se concentre sur PHP et SQL, pas sur la
  configuration d'un serveur
- **Déploiement trivial** : copier le fichier suffit
- Les applications développées ici sont de **petite taille** (peu
  d'utilisateurs, pas de haute disponibilité requise)
- La syntaxe SQL est **quasi identique** à PostgreSQL --> les acquis sont
  directement transférables

## Différences SQL - Types

<div class="two-columns">
<div>

**PostgreSQL** : types stricts

```sql
CREATE TABLE utilisateurs (
  id      SERIAL PRIMARY KEY,
  nom     VARCHAR(100) NOT NULL,
  actif   BOOLEAN DEFAULT TRUE,
  cree_le TIMESTAMP DEFAULT NOW()
);
```

</div>
<div>

**SQLite** : affinité de types (`NULL`, `INTEGER`, `REAL`, `TEXT`, `BLOB`)

```sql
CREATE TABLE utilisateurs (
  id      INTEGER PRIMARY KEY AUTOINCREMENT,
  nom     TEXT NOT NULL,
  actif   INTEGER DEFAULT 1,
  cree_le TEXT DEFAULT (datetime('now'))
);
```

</div>
</div>

## Différences SQL - Correspondance des types

| Besoin             | PostgreSQL             | SQLite                     |
| ------------------ | ---------------------- | -------------------------- |
| Entier automatique | `SERIAL` / `BIGSERIAL` | `INTEGER PK AUTOINCREMENT` |
| Texte              | `VARCHAR(n)` / `TEXT`  | `TEXT`                     |
| Booléen            | `BOOLEAN`              | `INTEGER` (0 / 1)          |
| Décimal            | `NUMERIC(p, s)`        | `REAL`                     |
| Date et heure      | `DATE` / `TIMESTAMP`   | `TEXT` (ISO 8601)          |

- **SQLite est **permissif** : `VARCHAR(100)` est accepté mais stocké comme
  `TEXT`.**

## Différences SQL - Requêtes

Les requêtes `SELECT`, `INSERT`, `UPDATE`, `DELETE` et les jointures sont
**identiques** dans les deux systèmes :

```sql
SELECT u.nom, COUNT(c.id) AS nb_commandes
FROM utilisateurs u
LEFT JOIN commandes c ON c.utilisateur_id = u.id
WHERE u.actif = 1
GROUP BY u.nom
ORDER BY nb_commandes DESC;
```

Les différences se limitent aux **types** et à quelques **fonctions** (`NOW()`
--> `datetime('now')`).

## C'est parti !

<div class="two-columns">
<div>

Pour créer et ouvrir une base de données SQLite dans le terminal :

```bash
sqlite3 ma_base.db
```

SQLite crée le fichier s'il n'existe pas encore. Vous êtes ensuite dans le shell
interactif SQLite :

```
SQLite version 3.x.x
Enter ".help" for usage hints.
sqlite>
```

</div>
<div>

Quelques commandes utiles dans le shell :

| Commande  | Description                      |
| --------- | -------------------------------- |
| `.tables` | Lister les tables                |
| `.schema` | Afficher la structure des tables |
| `.quit`   | Quitter                          |

</div>
</div>

## Programme de la journée

<div class="two-columns">
<div>

**Matin : Modéliser**

1. Explorer la maquette Figma
2. Produire le MCD et MLD

</div>
<div>

**Après-midi : Construire**

1. Créer la base de données (MPD)
2. Préparer les données (fichiers CSV)
3. Insérer les données
4. Tester les requêtes

</div>
</div>

## Ce que l'application doit stocker

<div class="two-columns">
<div>

**Les personnages**

- Nom, ville, canton
- Année de naissance
- Thème climatique associé (ex. transports, agriculture...)

**Les scénarios climatiques**

- Nom (optimiste, médian, pessimiste)
- Réchauffement global et suisse (°C)
- Codes SSP (trajectoire socio-économique) et RCP (concentration de CO₂)

</div>
<div>

**Les impacts**

- À quelle année un événement se produit
- Sa description
- Pour quel personnage et quel scénario

**Les relations**

- Un personnage a des impacts dans plusieurs scénarios
- Un scénario concerne plusieurs personnages
- Un impact appartient à un seul personnage et un seul scénario

</div>
</div>

## Les étapes du projet

<div class="two-columns">
<div>

1. **Explorer la maquette** : quelles données sont affichées ?
2. **MCD** : entités, attributs, cardinalités
3. **MLD** : tables, clés primaires et étrangères
4. **MPD** : `schema.sql` → `sqlite3 ma_base.db < schema.sql`
5. **Insérer** : créez des fichiers CSV, importez-les dans SQLite
6. **Tester** : une requête SQL par page de la maquette

</div>
<div>

<a href="https://dun-series-47099413.figma.site/"><img src="images/maquette-figma.png" height="480px"></a>

</div>
</div>

## Insérer des données via CSV

<div class="two-columns">
<div>

**1. Créez un fichier CSV**

```csv
nom,ville,canton,annee_naissance,theme
Ajla,Zürich,ZH,2025,Transports publics
Camille,Lausanne,VD,2000,Loisirs lacustres
```

La première ligne doit correspondre exactement aux colonnes de la table.

</div>
<div>

**2. Importez dans SQLite**

```bash
sqlite3 ma_base.db
```

```sql
.mode csv
.import --skip 1 personnages.csv personnage
```

Vérifiez :

```sql
SELECT * FROM personnage;
```

| ⚠️ Rappel : l'ordre est important ! |
| :---------------------------------- |

</div>
</div>

## Checkpoint fin de journée

Avant de terminer, vérifiez que vous avez :

- ✅ MCD, MLD et MPD exportés en image dans le dépôt (`.png`, `.svg` ou `.pdf`)
- ✅ `schema.sql` commité avec les `CREATE TABLE`
- ✅ Fichiers CSV ajoutés dans le dépôt
- ✅ Base de données locale créée et peuplée
- ✅ Requêtes testées pour chaque page de la maquette
- ✅ PR journalière créée (Ludovic et Noemi en tant que reviewers)

## Pour la suite...

Vous avez déjà vu comment connecter PHP à une base de données avec PDO en
_ProgServ1_. C'est exactement ce que vous allez réutiliser pour afficher les
données de votre base SQLite dans vos pages PHP.

| 📘 Rappel : [ProgServ1 - Bases de données et PDO](https://github.com/heig-vd-progserv-course/heig-vd-progserv1-course/blob/main/01-contenus-du-cours/05-bases-de-donnees-et-pdo/README.md) |
| :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |

## Questions ?

<!-- _class: lead -->

## Sources

- [SQLite Documentation](https://sqlite.org/docs.html)
- [PostgreSQL Documentation](https://www.postgresql.org/docs/current/index.html)
- [MariaDB Documentation](https://mariadb.com/kb/en/)
- [DuckDB Documentation](https://duckdb.org/docs/)
- [SQLite vs PostgreSQL - Detailed Comparison](https://www.datacamp.com/blog/sqlite-vs-postgresql-detailed-comparison)
  par DataCamp
- [SQLite vs PostgreSQL - Performance Comparison](https://medium.com/pythonic-af/sqlite-vs-postgresql-performance-comparison-46ba1d39c9c8)
  par Pythonic AF (image)
- [ProgServ1 - Bases de données et PDO](https://github.com/heig-vd-progserv-course/heig-vd-progserv1-course/blob/main/01-contenus-du-cours/05-bases-de-donnees-et-pdo/README.md)
  cours ProgServ1 HEIG-VD
- [Illustration principale][illustration-principale] par
  [Growtika](https://unsplash.com/@growtika) sur
  [Unsplash](https://unsplash.com/photos/a-computer-with-a-keyboard-and-mouse-yGQmjh2uOTg)

<!-- URLs -->

[license]:
	https://github.com/heig-vd-devapplis-course/heig-vd-devapplis-course/blob/main/LICENSE.md
[contenu-complet-sur-github]:
	https://github.com/heig-vd-devapplis-course/heig-vd-devapplis-course/blob/main/01-contenus-du-cours/03-sqlite-et-php-du-modele-a-limplementation/README.md

<!-- Illustrations -->

[illustration-principale]:
	https://images.unsplash.com/photo-1669023414162-5bb06bbff0ec?fit=crop&h=720
