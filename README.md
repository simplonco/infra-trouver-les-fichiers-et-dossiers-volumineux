---
title: "Trouver les fichiers et dossiers volumineux"
description: "Trouver les fichiers et les dossiers qui prennent de la place sur un système Linux"
show_toc: true
---

## Introduction

### ⚙️ Pré-requis

Avant de commencer cette ressource, il est préférable de savoir déjà :

- Utiliser un terminal

---

## 🎯 Objectifs

- ✅ Retrouver les fichiers volumineux
- ✅ Retrouver les dossiers volumineux

## 📖 Définition

Réaliser des tâches d'administration simples fait partie du quotidien d'un administrateur système et rechercher des fichiers ou dossiers volumineux, même si ce n'est pas réalisé tous les jours, doit être quelque chose que tu maîtrises.

Sous Linux (et même plus généralement sur n'importe quel système d'exploitation), si ta partition système est pleine, c'est le drame. Sur un serveur distant, il peut être relativement difficile de s'en sortir, notamment si tu n'as pas rapidement à disposition l'accès à un mode de secours comme le démarrage sur un système d'exploitation temporaire ou une console [KVM](https://fr.wikipedia.org/wiki/Commutateur_%C3%A9cran-clavier-souris).

## 💻 Créer des fichiers volumineux

Afin de pouvoir se rendre vite compte du résultat de nos commandes, nous allons tout d'abord créer des fichiers d'une taille choisie et comme le contenu de ces fichiers n'est pas important, on va tout simplement les remplir de zéros !

Avant de commencer, on s'assure qu'on a suffisamment d'espace disque sur notre environnement et notamment dans la partition où se situe le répertoire `/home/<ton_compte_utilisateur>` :

```sh
df -h
```

Et on regarde nos points de montage ainsi que leur espace restant :

![](images/df-h-points-de-montage.jpeg)

On voit sur cette capture que, sur la machine que j'utilise, je n'ai pas de montage "/home" donc tout se passe sur le point de montage "/" sur lequel il me reste 5.5G d'espace disponible.

Créons les fichiers vides qui vont nous servir par la suite :

```sh
cd ~
dd if=/dev/zero of=fichier1 bs=1k count=100000
dd if=/dev/zero of=fichier2 bs=1k count=1000000
dd if=/dev/zero of=fichier3 bs=1k count=2000000
```

Sur les commandes ci-dessus on se déplace dans le répertoire "home" du compte utilisateur sur lequel nous sommes connectés puis nous créons successivement 3 fichiers dont un d'environ 100 Mo, un d'environ 1 Go et un d'environ 2 Go.

On vérifie qu'on a bien nos trois fichiers avant de continuer :

```sh
ls -hl
```

Ce qui doit nous renvoyer à peu près ceci :

![](images/ls-hl-fichiers-crees.jpeg)

Alors oui, ce n'est pas ce qui se fait de plus volumineux, mais sur un petit serveur avec une partition de 8 Go, supprimer ces fichiers peut apporter un peu de souffle, surtout s'ils sont inutiles.

On est dorénavant prêt pour la suite.

## 📖 La commande "find"

La commande `find` est une commande Unix/Linux qui est utilisée pour rechercher des fichiers et des répertoires dans un système de fichiers en fonction de certains critères. Elle est particulièrement puissante et flexible, ce qui en fait un outil essentiel pour les administrateurs système et les utilisateurs avancés.

Cette commande a été créée à l'origine dans les années 1970 pour les systèmes Unix.

Elle a été conçue pour aider les utilisateurs des systèmes de fichiers Unix, qui étaient déjà utilisés dans les premiers ordinateurs de recherche et développement.

Depuis lors, `find` est devenue une commande standard dans les systèmes Unix/Linux et est devenue une composante essentielle de l'ensemble d'outils disponibles pour la gestion des fichiers et des répertoires.

La version de find installée sur une distribution GNU/Linux est la version GNU dont la documentation peut être trouvée en ligne : [documentation de find](https://www.gnu.org/software/findutils/manual/html_node/find_html/Invoking-find.html) ou directement sur le terminal via `man find` ou `info find`. Cette commande est un bon outil pour réaliser cette ressource mais pense également à te documenter sur celle-ci car elle fait partie de la boîte à outils de base de tout admin système Linux.
{:.alert-info}

## 📖 La commande "du"

En complément de la commande précédente, nous avons la commande `du` qui signifie "disk usage".

Développée pour les systèmes Unix dès le début des années 1970, elle était destinée à aider les administrateurs système à surveiller l'utilisation de l'espace disque, un aspect critique de la gestion des systèmes Unix.

Au fil des années, `du` est devenue une commande standard dans les systèmes Unix/Linux et est largement utilisée pour surveiller et gérer l'espace disque, notamment pour déterminer quels répertoires ou fichiers occupent le plus d'espace.

Tout comme pour `find`, cette commande te sera probablement indispensable donc tu as tout intérêt à expérimenter plus loin que cette ressource pour apprendre à la manipuler de manière encore plus poussée. C'est aussi une implémentation GNU qui se trouve sur ta distribution GNU/Linux et voici la [documentation en ligne de du](https://www.gnu.org/software/coreutils/du).
{:.alert-info}

## 💻 Rechercher les fichiers volumineux

Comme nous venons de le voir juste avant, la commande `find` permet de rechercher des éléments. Elle possède un paramètre `-size` qui va nous être fort utile pour réaliser la recherche de fichiers volumineux.

Par exemple, cherchons les fichiers de plus de 100 Mo dans le répertoire `/home` de notre compte utilisateur :

```sh
find /home -type f -size +100M
```

Tu devrais donc voir (au moins) ceci :

![](images/find-fichiers-plus-de-100m.jpeg)

On retrouve donc bien nos deux fichiers précédemment créés, qui font plus de 100M et nous ne voyons pas notre "fichier1" qui lui fait 100M.

Pour t'expliquer la commande que nous venons d'exécuter, en voici le détail :

- `/home` : l'emplacement depuis lequel rechercher
- `-type f` : filtrer sur les fichiers uniquement
- `-size +100M` : inclure uniquement les fichiers dont la taille est supérieure à 100M

Partant de ces explications, tu devrais donc être dorénavant en mesure de retrouver les fichiers de plus de 1G sur l'ensemble de ton système, n'est-ce pas ? :)

## 💻 Rechercher les dossiers volumineux

Cette fois-ci on ne va pas utiliser la commande `find` mais une autre dont on a parlé un peu plus haut, à savoir `du`.

On va par exemple retrouver les 3 répertoires les plus volumineux qui se trouvent dans le répertoire "/var" de notre système :

```sh
cd /var
du -a | sort -nr | head -n 3
```

Quelques explications s'imposent :

- `-a` : paramètre qui permet d'inclure tous les fichiers et dossiers dans la recherche
- `sort -nr` : trier par valeur numérique de manière inversée (du plus grand au plus petit)
- `head -n 3` : afficher les 3 premiers résultats

De mon côté, voici le retour :

![](images/du-sort-head-var.jpeg)

---

## ☝️ Résumé

Une distribution GNU/Linux classique dispose en général de 2 commandes très utiles :

- `find` qui permet de faire des recherches dans l'arborescence de fichiers
- `du` qui permet d'afficher l'occupation du disque par des fichiers et/ou dossiers.

---

## 📝 Quiz

{% capture quiz_data %}
[{"question": "Quelle option de find permet de filtrer les résultats en fonction de leur nature ?", "options": ["-type", "-nature", "-filter", "Ça n'est pas possible avec find"], "correct": 0}, {"question": "Qu'est-ce que head ?", "options": ["Une option de la commande du", "Une commande qui permet de n'afficher que le début d'un flux de caractères"], "correct": 1}, {"question": "À quoi sert la commande dd ?", "options": ["À afficher l'espace disque qu'occupent des dossiers et des fichiers", "À faire des copies brutes de données", "À créer des dossiers vides"], "correct": 1}]
{% endcapture %}
{% include quiz.html data=quiz_data %}

## 💪 Challenge

Maintenant qu'on a pu voir l'utilisation de deux commandes, `find` et `du`, penses-tu être capable de mixer l'utilisation des deux afin de retrouver les 10 dossiers les plus volumineux du répertoire `/var` de ton système, classés du plus grand au plus petit et en rendant l'information de "taille" facilement lisible ?

### 🧐 Critères de réussite

- Ta commande affiche les 10 dossiers les plus volumineux de `/var`, classés du plus grand au plus petit, avec des tailles faciles à lire
- Tu sais expliquer chaque paramètre ou élément qui la compose
