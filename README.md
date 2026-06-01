# HEIG-VD DévAppliS Course

[![Licence](https://img.shields.io/github/license/heig-vd-devapplis-course/heig-vd-devapplis-course)](./LICENSE.md)

Bienvenue sur le dépôt principal du cours _"Développer une application web
simple (DévAppliS)"_ enseigné à la
[Haute Ecole d'Ingénierie et de Gestion du Canton de Vaud (HEIG-VD)](https://heig-vd.ch),
Suisse !

## 🎯 Objectifs généraux

À l'issue de ce cours, les personnes devraient être capables de :

- Organiser son travail à l'aide d'un workflow de développement professionnel au
  sein d'une équipe.
- Modéliser et mettre en place une base de données à partir de données brutes.
- Traiter, nettoyer et importer des données dans une base de données à partir de
  données brutes.
- Réaliser les pages de visualisation des données à partir d'une maquette.
- Afficher les données issues d'une base de données dans des pages web.
- Déployer une application web simple sur un hébergement en ligne.

Grâce à ces compétences, les personnes qui étudient seront en mesure de
développer des applications web simples liées à une base de données en
respectant les bonnes pratiques de développement en équipe.

Un projet amené par un.e mandant.e externe permettra de mettre en pratique les
concepts acquis jusqu'ici dans le cursus dans un contexte réaliste.

## 📅 Programme

Les détails de chaque séance composant le cours sont disponibles ci-dessous.

|     Jour | Matin (8:30-12:00)                                                                                                                                                                                                                                                         | Après-midi (13:00-16:15)                                                                                                                                                                                                                                                                                                 |
| -------: | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|    Lundi | -                                                                                                                                                                                                                                                                          | [Introduction et organisation du cours (présentation en R102 à 13:00)](./01-contenus-du-cours/01-introduction-et-organisation-du-cours/README.md) + [Workflow Git et GitHub](./01-contenus-du-cours/02-workflow-git-et-github/README.md) + Début du projet en autonomie avec organisation du travail avec Git et GitHub. |
|    Mardi | [SQLite et PHP : du modèle à l'implémentation (présentation en R102 à 09:00)](./01-contenus-du-cours/03-sqlite-et-php-du-modele-a-limplementation/README.md) + Réalisation du modèle conceptuel (MCD) et logiques (MLD) de la base de données à partir des données brutes. | Création de la base de données (MPD).                                                                                                                                                                                                                                                                                    |
| Mercredi | Importation des données dans la base de données.                                                                                                                                                                                                                           | [Identifier et structurer les pages d'une application PHP (présentation en R102 à 13:00)](./01-contenus-du-cours/04-identifier-et-structurer-les-pages-dune-application-php/README.md) + Réalisation des pages (sans interaction avec la base de données).                                                               |
|    Jeudi | Réalisation des pages (avec interaction avec la base de données).                                                                                                                                                                                                          | [Déployer une application PHP sur Infomaniak (présentation en R102 à 15:00)](./01-contenus-du-cours/05-deployer-une-application-php-sur-infomaniak/README.md) + Réalisation des pages (avec interaction avec la base de données).                                                                                        |
| Vendredi | Finalisation de l'application avec déploiement sur Infomaniak.                                                                                                                                                                                                             | Rendu du travail à 15:00 + Discussions collectives sur l'expérience.                                                                                                                                                                                                                                                     |

## 🏗️ Données à disposition

Les données suivantes sont à votre disposition pour réaliser le projet :

- [Maquette Figma](https://dun-series-47099413.figma.site/).
- [Illustrations](https://imgur.com/a/heig-vd-devapplis-course-3dagQOs).
- [Composants de base avec styles CSS associés](https://jsfiddle.net/v4pmkcdj/)[^1].

Vous devrez exploiter ces données pour réaliser le projet. Vous êtes libres de
les traiter et de les structurer comme vous le souhaitez pour les exploiter au
mieux dans votre projet. Si des données sont manquantes ou peu claires, vous
êtes libres de faire des hypothèses et de les compléter pour pouvoir réaliser le
projet. N'hésitez pas à nous poser des questions si vous avez besoin de
clarifications sur les données.

## 🫂 Organisation des groupes et travail d'équipe

Les groupes et le travail d'équipe sont organisés de la manière suivante :

- Par équipe de deux personnes.
- Le choix des membres de l'équipe est libre. Les personnes inscrivent leur
  groupe dans un GitHub Classroom dédié :
  <https://classroom.github.com/a/704CgEz2>.
  - Une fois que vous avez rejoint le GitHub Classroom, sélectionnez votre
    personne dans la liste des membres du GitHub Classroom.
  - Si votre groupe n'existe pas encore, créez votre groupe en cliquant sur
    "Create your team".
    - Lors de la création de votre groupe, nommez votre groupe avec le format
      "Nom de famille personne 1 Prénom - Nom de famille personne 2 Prénom" dans
      l'ordre alphabétique du nom de famille (exemple : "Dupont Jean - Durand
      Marion").
  - Si votre groupe existe déjà, rejoignez votre groupe en cliquant sur "Join".
  - S'il y a un nombre impair de personnes, un seul groupe de trois personnes
    est autorisé. Si plusieurs personnes veulent former des groupes de trois, un
    seul groupe final sera tiré au sort et les personnes restantes devront formé
    des groupes de deux.
- Il est attendu que vous travaillez de façon autonome tout au long du projet en
  appliquant tout ce que vous avez appris jusqu'ici dans le cursus, notamment
  les cours _"ModelDon"_, _"InfraDon"_ et _"ProgServ1"_.
- Vous n'êtes pas autorisé.es à travailler à distance et devez être présent.es
  durant les heures de cours indiquées.
- Les salles T102, T104, T133, S105 (avec une clé) et S131 sont à votre
  disposition pour travailler en groupe durant les heures de cours.
- Des présentations formelles sont prévues durant la semaine pour vous donner
  des informations supplémentaires :
  - **Lundi après-midi 13:00-14:00 en R102** : présentation sur l'organisation
    du cours, du projet de la part du mandant et du workflow Git/GitHub.
  - **Mardi matin 09:00-09:30 en R102** : présentation sur SQLite et PHP.
  - **Mercredi après-midi 13:00-13:30 en R102** : présentation sur
    l'identification et la structuration des pages d'une application PHP.
  - **Jeudi après-midi 15:00-15:30 en R102** : présentation sur le déploiement
    d'une application PHP sur Infomaniak.
  - **Vendredi après-midi 15:00-16:00 en R102** : discussions collectives sur
    l'expérience.
- Des points de synchronisation sont prévus pour vous permettre de poser des
  questions et de discuter de votre travail. Le corps enseignant passera
  régulièrement dans les salles pour faire cela.
- Si vous avez des questions en dehors de ces points de synchronisation,
  n'hésitez pas à nous contacter par Teams ou par email.

## 📊 Échelle d'évaluation

La grille d'évaluation est basée la notation suivante pour chaque critère
d'évaluation :

- 0 point – Les critères ne sont pas respectés : la production est absente, hors
  sujet ou témoigne d'une compréhension très limitée du sujet.
- 1 point – Les critères sont partiellement respectés : certains éléments
  essentiels sont manquants, imprécis ou incorrectement mis en œuvre.
- 2 points – Les critères sont pleinement respectés : l'ensemble des éléments
  attendus est présent, précis et démontre une compréhension claire et
  approfondie du sujet.

Note maximale : (nombre de points obtenus / nombre de points totaux) × 5 + 1.

## 📋 Critères d'évaluation

Les critères d'évaluation sont décrits dans le tableau ci-dessous, en utilisant
l'échelle d'évaluation décrite précédemment.

|   # | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              | Rendu(s) attendu(s)                                                                                |
| --: | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------- |
|   1 | Le développement est clair, structuré et utilise un workflow professionnel pour organiser le travail tout au long du projet.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             | Workflow Git/GitHub (issues/branches/PRs/fusion/gestion des conflits Git) et travail collaboratif. |
|   2 | Un README permet de comprendre le but du projet, sa structure et la documentation nécessaire pour reprendre le projet.<br><br>Ce README fait office de rapport final qui comporte également un journal de travail et d'une conclusion finale :<br><br>- Chaque jour, une pull request (PR) indique ce qui a été fait durant la journée et ce qui est prévu de réaliser le lendemain. À faire de façon individuelle, une PR par membre du groupe en nous (Ludovic et Noemi) mettant en tant que reviewer avant fusion.<br>- A la fin de la semaine (rendu selon le calendrier ci-dessus), une conclusion avec une rétrospective de l'expérience permet de comprendre comment l'expérience s'est déroulée pour vous (ce qu'il s'est bien passé, moins bien passé, ce qui serait fait différemment une prochaine fois et le travail d'équipe effectué). Cette conclusion doit comporter un aspect individuel et un aspect de groupe.<br><br>Le README se veut structuré et agréable à lire. | Fichier README.md.                                                                                 |
|   3 | Les modèles de données sont cohérents avec les données brutes de l'application.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          | Diagrammes des modèles de données (MCD, MLD, MPD au format png, jpeg, svg ou pdf).                 |
|   4 | La base de données est correctement créée et respecte les contraintes du contexte.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       | Script(s) SQL et PHP.                                                                              |
|   5 | Les données sont correctement traitées pour pouvoir les insérer ensuite dans la base de données.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | Script(s) SQL et PHP.                                                                              |
|   6 | Les données traitées sont correctement importées dans la base de données.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                | Script(s) SQL et PHP.                                                                              |
|   7 | Les liens entre les pages/interactions sont cohérents.<br><br>Note : essayez de suivre au mieux l'esthétique du site de la maquette mais vous pouvez modifier si besoin.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 | Pages PHP avec HTML et CSS associés.                                                               |
|   8 | Les pages de l'application web sont implémentées de telle manière à utiliser les informations issues de la base de données pour les afficher à l'utilisateur.trice final.e.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              | Pages PHP avec interaction avec la base de données (PDO).                                          |
|   9 | L'application web est correctement déployée sur un hébergement en ligne.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 | Lien vers l'application en ligne.                                                                  |
|  10 | L'application web est fonctionnelle et répond aux besoins du mandat.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     | Application web en ligne fonctionnelle.                                                            |

## 🚨 Contraintes

Les contraintes pour ce cours sont les suivantes :

- Toutes les personnes de l'équipe contribuent de manière équitable.
- La documentation du projet/de l'application doit permettre à une personne
  externe à votre projet de comprendre et reprendre le travail effectué.
- Votre travail doit mentionner qu'il s'agit d'un projet réalisé dans le
  contexte de vos études à la [HEIG-VD](https://heig-vd.ch) en partenariat avec
  [WattEd](https://www.watted.ch/).
- Le travail est rendu dans les temps.
- L'utilisation de code généré par des outils d'intelligence artificielle ou
  copié depuis des sources externes est autorisé selon les règles suivantes :
  - Vous devez indiquer **quand**, **comment** et **pourquoi** vous avez utilisé
    une aide externe (la raison, outils, sources, etc.), soit dans le code, soit
    dans un rapport annexe (le README principal).
  - Vous **devez expliquer le fonctionnement du code que vous avez utilisé**,
    que ce soit du code généré par des outils d'intelligence artificielle ou du
    code copié depuis des sources externes, **et comment il s'intègre dans votre
    travail**.
  - En cas de doutes de notre part, vous pourriez être questionné.e.
  - **Si vos explications ne sont pas convaincantes, injustifiées dans le
    contexte ou si vous n'êtes pas transparent.e sur l'utilisation de ces
    outils**, nous considérons que vous n'avez pas acquis les compétences
    nécessaires du cours. **Vous serez alors pénalisé.e avec la note 1 pour le
    travail effectué**.
  - Si vous n'avez pas utilisé d'aide(s) externe(s), merci de l'indiquer pour
    être transparent.e sur votre travail.
  - En cas de doutes, n'hésitez pas à nous contacter pour discuter de votre
    utilisation de ces outils.
  - [Exemples de justifications de l'utilisation d'outils d'intelligence artificielle](./JUSTIFICATIONS_IA.md).

> [!CAUTION]
>
> Le non-respect de ces contraintes peut engendrer l'échec du cours (les notes
> peuvent être différentes entre les membres de l'équipe si jugé nécessaire).

## 📜 Licence

Ce travail est sous licence
[Creative Commons Attribution-ShareAlike 4.0 International](./LICENSE.md).

<!-- Footnotes -->

[^1]:
    Ces composants de base avec styles CSS associés sont à votre disposition
    pour vous aider à réaliser les pages de votre application web. Vous pouvez
    les utiliser tels quels ou les modifier selon vos besoins. Ils ne sont pas
    obligatoires à utiliser, mais peuvent vous faire gagner du temps dans la
    réalisation de votre projet. N'oubliez pas que le coeur du cours est de vous
    permettre de mettre en pratique les cours _"ModelDon"_, _"InfraDon"_ et
    _"ProgServ1"_ pour réaliser une application web simple, donc n'hésitez pas à
    faire les choix qui vous semblent les plus pertinents pour votre projet.
    Note : les styles et la page de démonstration ont été générés à l'aide de
    GitHub Copilot avec le modèle Claude Sonnet 4.6.
