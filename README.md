# ⚙️ Gestionnaire de problèmes – Projet IA (C)

## 📌 Description

Ce projet est un **moteur de résolution de problèmes** développé en langage C.
Il s’appuie sur une approche inspirée de l’intelligence artificielle, notamment le **chaînage avant**, pour simuler un système de raisonnement automatique.

Le programme lit un fichier d’entrée décrivant un problème (états, actions, préconditions, effets) et tente de trouver une solution permettant d’atteindre un objectif donné.

---

## 🧠 Concepts utilisés

* Chaînage avant (Forward Chaining)
* Systèmes à base de règles
* Modélisation en espace d’états
* Planification en intelligence artificielle
* Logique algorithmique

---

## ⚙️ Fonctionnalités

* Lecture et parsing de fichiers `.txt`
* Représentation des états et des actions
* Gestion des préconditions et effets (add / delete)
* Application de règles pour faire évoluer l’état
* Simulation d’un processus de résolution automatique

---

## 📂 Structure du projet

* `main.c` : point d’entrée du programme
* `parser.c` / `parser.h` : lecture et interprétation des fichiers
* `solver.c` / `solver.h` : logique de résolution (chaînage avant)
* `data.txt` : exemple de fichier d’entrée

---

## ▶️ Compilation et exécution

### Compilation

```bash
gcc -o solver main.c parser.c solver.c
```

### Exécution

```bash
./solver data.txt
```

---

## 🧪 Exemple de problème

Le projet peut être utilisé pour résoudre des problèmes classiques de planification, comme :

* le problème du singe et de la banane 🍌
* ou tout autre problème modélisé avec états et actions

---

## 🎯 Objectifs pédagogiques

* Comprendre les bases de l’intelligence artificielle
* Implémenter un moteur de raisonnement simple
* Manipuler des structures de données en C
* Travailler avec des fichiers et du parsing

---

## 🚀 Améliorations possibles

* Ajout d’heuristiques (type A*)
* Interface utilisateur
* Visualisation des étapes de résolution
* Optimisation des performances

---

## 👤 Auteur

Projet réalisé dans le cadre d’un projet universitaire.
