---
marp: true
theme: custom-marp-theme
size: 16:9
paginate: true
author: L. Delafontaine et N. Romano, avec l'aide de GitHub Copilot
description: Workflow Git et GitHub pour le cours DévAppliS à la HEIG-VD, Suisse
url: https://heig-vd-devapplis-course.github.io/heig-vd-devapplis-course/01-contenus-du-cours/02-workflow-git-et-github/presentation.html
header: "[**Workflow Git et GitHub**][contenu-complet-sur-github]"
footer:
  "[**HEIG-VD**](https://heig-vd.ch) - [DévAppliS Course
  2025-2026](https://github.com/heig-vd-devapplis-course/heig-vd-devapplis-course)
  - [CC BY-SA 4.0][license]"
headingDivider: 6
math: mathjax
---

# Workflow Git et GitHub

<!--
_class: lead
_paginate: false
-->

[<img src="https://raw.githubusercontent.com/primer/octicons/refs/heads/main/icons/mark-github-24.svg" style="vertical-align: middle; width: 32px;" alt="GitHub logo"> `github.com/heig-vd-devapplis-course`](https://github.com/heig-vd-devapplis-course/heig-vd-devapplis-course)

Visualiser le contenu complet sur GitHub [à cette
adresse][contenu-complet-sur-github].

<small>L. Delafontaine et N. Romano, avec l'aide de
[GitHub Copilot](https://github.com/features/copilot).</small>

<small>Ce travail est sous licence [CC BY-SA 4.0][license].</small>

![bg opacity:0.05][illustration-principale]

## Utiliser Git et GitHub de façon efficace (1/2)

- Jusqu'à présent, vous avez utilisé Git et GitHub dans le cadre de plusieurs
  cours/projets.
- Parfois, plus ou moins de succès...
- Dans ce cours, nous souhaitons vous présenter un workflow de développement
  simple et efficace pour travailler en équipe.

![bg right:40% w:60%](https://git-scm.com/images/logos/downloads/Git-Logo-2Color.svg)

## Utiliser Git et GitHub de façon efficace (2/2)

- Il existe 1000 manières de travailler avec Git et GitHub.
- Nous n'avons pas la prétention de vous présenter la meilleure manière de
  faire, mais plutôt une manière simple et efficace.
- Elle reprend ce que vous avez utilisé en ProgServ1 2025-2026.

![bg right:40% w:35%](https://upload.wikimedia.org/wikipedia/commons/9/91/Octicons-mark-github.svg)

## Différences entre Git et GitHub (1/2)

- Git est un système de contrôle de version qui permet de suivre les
  modifications dans le code source.
- GitHub est une plateforme en ligne qui repose sur Git pour collaborer.
- GitHub offre de nombreuses fonctionnalités, c'est ce que nous allons étudier
  aujourd'hui.

![bg right:40% w:60%](https://git-scm.com/images/logos/downloads/Git-Logo-2Color.svg)
![bg right:40% w:35% vertical](https://upload.wikimedia.org/wikipedia/commons/9/91/Octicons-mark-github.svg)

## Différences entre Git et GitHub (2/2)

Git est un _"système distribué"_, ce qui signifie que le code peut être stocké à
plusieurs endroits :

- Un dépôt local sur votre machine.
- Un dépôt distant sur GitHub.

Le code peut être synchronisé entre les deux pour partager le travail.

![bg right:40% w:60%](https://git-scm.com/images/logos/downloads/Git-Logo-2Color.svg)
![bg right:40% w:35% vertical](https://upload.wikimedia.org/wikipedia/commons/9/91/Octicons-mark-github.svg)

## Commits, push et pull

- Un commit est une "capture" de l'état de votre code à un instant $t$.
- Plusieurs commits qui se suivent forment une branche.
- Un push est l'action d'envoyer vos commits locaux vers le dépôt distant sur
  GitHub.
- Un pull est l'action de récupérer les commits du dépôt distant vers votre
  dépôt local.

![bg right:40% h:80%](./images/github-01.png)

## Issues (1/2)

- Les issues sont des tickets pour suivre les tâches à réaliser.
- Utilisées pour signaler des bugs, proposer des améliorations ou discuter de
  nouvelles fonctionnalités.
- Elles sont très utiles pour organiser le travail en équipe et répartir les
  tâches entre les membres de l'équipe.

![bg right:40% h:80%](./images/github-02.png)

## Issues (2/2)

- Utilisez les issues pour suivre les tâches à réaliser.
- Créez une issue pour chaque tâche à réaliser.
- Distribuez les issues entre les membres de l'équipe.
- Videz votre cerveau pour ne rien oublier !

![bg right:40% h:80%](./images/github-03.png)

## Branches (1/3)

- Les branches permettent de travailler sur différentes fonctionnalités ou
  corrections de bugs sans affecter la branche principale (main).
- La branche principale (`main`) doit toujours être dans un état fonctionnel.
- Chaque branche représente une ligne de développement distincte.

![bg right:40% h:80%](./images/github-05.png)

## Branches (2/3)

- Les branches permettent de tester des idées sans risquer de casser le code
  principal.
- Elles facilitent la collaboration en permettant à plusieurs personnes de
  travailler sur différentes parties du projet en même temps.
- Il est possible de créer une branche directement depuis une issue.

![bg right:40% h:80%](./images/github-06.png)

## Branches (3/3)

- Chaque personne responsable d'une issue doit créer une branche pour travailler
  sur cette issue.
- GitHub génère automatiquement un nom de branche à partir du titre de l'issue.
- Basculez localement sur la branche pour travailler sur l'issue.
- Commitez régulièrement vos modifications sur cette branche.

![bg right:40% w:80%](./images/github-07.png)
![bg right:40% w:80% vertical](./images/github-08.png)

## Pull requests (1/3)

- Une pull request est une demande de fusion d'une branche dans la branche
  principale (`main`).
- Elle permet de revoir le code avant de le fusionner dans la branche
  principale.
- C'est un moment important pour discuter des modifications apportées et
  s'assurer que le code est de qualité.

![bg right:40% h:80%](./images/github-09.png)

## Pull requests (2/3)

- Après le premier push, GitHub vous propose de créer une pull request avec les
  modifications.
- GitHub devrait lier la pull request à l'issue correspondante.
- La pull request doit être revue avant d'être fusionnée.
- Une fois fusionnée, la branche peut être supprimée.

![bg right:40% w:80%](./images/github-10.png)
![bg right:40% w:80% vertical](./images/github-11.png)

## Pull requests (3/3)

- Utilisez les pull requests pour visualiser vos modifications.
- Chaque pull request est indépendante, ce qui facilite la revue de code.
- Les pull requests permettent de maintenir la qualité du code et de faciliter
  la collaboration entre les membres de l'équipe.

![bg right:40% w:80%](./images/github-12.png)
![bg right:40% w:80% vertical](./images/github-13.png)

## Revue de code (1/2)

- Les pull requests permettent de demander une revue de code avant de fusionner
  vos modifications.
- Il est possible de demander à une ou plusieurs personnes de revoir votre code
  en les ajoutant comme "reviewer" de la pull request.
- Il est possible de commenter des lignes spécifiques du code et de demander des
  améliorations.

![bg right:40% h:80%](./images/github-14.png)

## Revue de code (2/2)

- La revue de code permet d'améliorer la qualité du code et de partager les
  connaissances au sein de l'équipe.
- N'hésitez pas à demander des commentaires sur votre code et à commenter le
  code des autres en mettant l'autre personne "reviewer" de la pull request.

![bg right:40% h:80%](./images/github-15.png)

## Fusion de code (1/3)

- Une fois que la pull request approuvée, elle peut être fusionnée dans la
  branche principale (`main`).
- La fusion de code permet d'intégrer les modifications dans la branche
  principale tout gardant un historique clair et compréhensible.
- Après la fusion, la branche de travail peut être supprimée pour éviter
  l'encombrement.

![bg vertical right:40% contain](https://dam-cdn.atl.orangelogic.com/AssetLink/ljxme1dfx4e5606wi12a6k388038dvuf.png)

## Fusion de code (2/3)

- La branche principale (`main`) doit toujours être dans un état fonctionnel.
- GitHub propose plusieurs options de fusion :
  - Merge commit.
  - Squash and merge.
  - Rebase and merge.

![bg vertical right:40% contain](https://dam-cdn.atl.orangelogic.com/AssetLink/d54018nq423762vgh32g4m2o0d4iti3g.png)

## Fusion de code (3/3)

- Merge : garde tous les commits de la branche, ce qui peut rendre l'historique
  plus difficile à lire.
- Squash : combine tous les commits de la branche en un seul commit, ce qui rend
  l'historique plus propre (méthode recommandée).
- Rebase : méthode avancée de fusion qui réécrit l'historique.

![bg vertical right:40% contain](https://wac-cdn.atlassian.com/dam/jcr:4639eeb8-e417-434a-a3f8-a972277fc66a/02%20Merging%20main%20into%20the%20feature%20branh.svg?cdnVersion=1210)
![bg vertical right:40% contain](https://dam-cdn.atl.orangelogic.com/AssetLink/d54018nq423762vgh32g4m2o0d4iti3g.png)

## Conflits de fusion (1/2)

<div class="two-thirds-one-third-columns">
<div>

- Parfois, il peut y avoir des conflits de fusion lorsque deux branches
  modifient les mêmes choses.
- GitHub vous indiquera qu'il y a un conflit et vous devrez le résoudre
  manuellement.
- La résolution de conflits peut être délicate, mais c'est une compétence
  importante à maîtriser.

</div>
<div>

```diff
<<<<<<< HEAD (votre branche)
Code 1
======= (séparateur)
Code 2
>>>>>>> main (autre branche)
```

<small>Ce conflit survient parce que deux personnes ont modifié la même partie
du code.</small>

</div>
</div>

## Conflits de fusion (2/2)

<div class="two-thirds-one-third-columns">
<div>

- Lorsqu'un conflit de fusion se produit, GitHub et/ou Visual Studio Code vous
  montrera les fichiers en conflit et les parties du code qui posent problème.
- Vous devrez décider comment résoudre le conflit en choisissant quelle version
  du code conserver ou en combinant les deux versions.
- Une fois le conflit résolu, vous devrez commiter les modifications.

</div>
<div>

```diff
<<<<<<< HEAD (votre branche)
Code 1
======= (séparateur)
Code 2
>>>>>>> main (autre branche)
```

<small>Conserver votre version du code ?

L'autre version ?

Ou une combinaison des deux ?</small>

</div>
</div>

## Illustration du workflow

<!-- _class: lead -->

Un workflow de développement illustré est présenté dans le support de cours ici
[à cette adresse](https://github.com/heig-vd-devapplis-course/heig-vd-devapplis-course/blob/main/01-contenus-du-cours/02-workflow-git-et-github/images/conflit-git.svg).

## Résumé du workflow

1. Créer une issue pour chaque tâche à réaliser.
2. En temps voulu, créer une branche depuis chaque issue.
3. Travailler sur la branche et commiter régulièrement.
4. Créer une pull request pour fusionner la branche dans `main`.
5. Demander une revue de code et adapter si besoin.
6. Une fois approuvée, fusionner la pull request.
7. Supprimer la branche utilisée par la pull request.
8. Répéter ce processus pour chaque tâche à réaliser.

## Forcer ces pratiques avec GitHub

GitHub permet de forcer l'utilisation de ces pratiques, par exemple :

- Protéger la branche principale (`main`) pour éviter de pouvoir y faire des
  commits directs et passer via des pull requests.
- Obliger d'avoir au moins une approbation avant de pouvoir fusionner une pull
  request.
- Supprimer automatiquement les branches après la fusion.
- La documentation de GitHub vous guide dans la configuration de ces règles :
  [1](https://docs.github.com/en/repositories)
  [2](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches)
  [3](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/managing-the-automatic-deletion-of-branches)
  et
  [4](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/about-merge-methods-on-github).

## Markdown (1/2)

- Markdown est un langage de balisage léger qui permet de formater du texte de
  manière simple.
- Markdown est supporté par GitHub et Visual Studio Code pour les fichiers
  README, les issues, les pull requests, etc.
- Une
  [documentation complète sur Markdown](https://docs.github.com/en/get-started/writing-on-github)
  est là pour vous aider.

![bg right:40% h:80%](./images/markdown-01.png)

## Markdown (2/2)

- Apprenez les bases de Markdown pour formater vos README et autres documents.
- Utilisez des titres, des listes à puces, des liens, des images, etc. pour
  rendre votre documentation plus lisible.
- Utilisez Markdown pour rédiger de la documentation claire et structurée pour
  votre projet.

![bg right:40% h:80%](./images/markdown-02.png)

## GitHub Classroom, Visual Studio et Docker

- Rejoignez le dépôt GitHub Classroom pour y créez votre groupe.
- Le dépôt créé pour votre groupe contient déjà des fichiers de configuration
  pour votre environnement de travail local.
- Le README fournit des instructions pour configurer votre environnement de
  développement local pour PHP et SQLite.
- Prenez le temps de les examiner.
- **Si vous avez des soucis, faites-le nous savoir.**

## Programme de la journée

- Constituez votre groupe de projet. Les personnes seules peuvent venir nous
  voir pour trouver un groupe.
- Rejoignez le dépôt GitHub Classroom pour y créez/rejoindre votre groupe et
  mettez en place votre environnement de travail local.
- Prenez connaissance du projet et de la maquette.
- Identifiez les tâches à réaliser et créez les issues correspondantes pour les
  tâches à réaliser.
- Vous répartir les tâches entre les membres de votre équipe.
- Commencer à travailler sur les issues.

## Checkpoint fin de journée

- ✅ Groupe constitué et dépôt GitHub Classroom créé et configuré selon les
  ressources de GitHub [1](https://docs.github.com/en/repositories)
  [2](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches)
  [3](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/managing-the-automatic-deletion-of-branches)
  et
  [4](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/about-merge-methods-on-github).
- ✅ Contexte du projet et maquette compris.
- ✅ Environnement de développement local configuré.
- ✅ Premières issues créées pour les tâches à réaliser.
- ✅ Premières tâches réparties entre les membres de l'équipe.
- ✅ Commencement du travail sur les issues.
- ✅ Les deux PRs journalières créées (Ludovic et Noemi en tant que reviewers).

## Questions

<!-- _class: lead -->

Est-ce que vous avez des questions ?

## Sources

- [Illustration principale][illustration-principale] par
  [Growtika](https://unsplash.com/@growtika) sur
  [Unsplash](https://unsplash.com/photos/a-computer-with-a-keyboard-and-mouse-yGQmjh2uOTg)

<!-- URLs -->

[license]:
	https://github.com/heig-vd-devapplis-course/heig-vd-devapplis-course/blob/main/LICENSE.md
[contenu-complet-sur-github]:
	https://github.com/heig-vd-devapplis-course/heig-vd-devapplis-course/blob/main/01-contenus-du-cours/02-workflow-git-et-github/README.md

<!-- Illustrations -->

[illustration-principale]:
	https://images.unsplash.com/photo-1669023414162-5bb06bbff0ec?fit=crop&h=720
