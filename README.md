# PeopleFirst

## Présentation du projet

**PeopleFirst** est une plateforme de gestion des ressources humaines conçue pour centraliser et simplifier les processus administratifs d’une organisation.
L’application permet notamment la gestion des utilisateurs, des rôles, des congés, des documents RH, des fiches de paie et des notifications, tout en garantissant la sécurité des données et la maintenabilité du système.

Le projet s’inscrit dans une démarche d’architecture logicielle moderne et durable, avec une séparation claire entre la logique métier et les aspects techniques afin d’assurer une évolutivité maîtrisée.

---

## Architecture du projet

Après analyse de plusieurs approches (monolithique, hexagonale et microservices), l’architecture **hexagonale (Ports & Adapters)** a été retenue.

Cette architecture permet :

* d’isoler le cœur métier des technologies utilisées,
* de faciliter les tests et la maintenance,
* de réduire les régressions lors des évolutions techniques,
* de préparer une évolution progressive vers des microservices si nécessaire.

### Organisation principale

* **Domaine** : règles métier (utilisateurs, rôles, congés, documents, paie…)
* **Application** : orchestration des cas d’usage
* **Infrastructure** : base de données, API REST, services externes

---

## Fonctionnalités principales

* Gestion des utilisateurs et des rôles
* Consultation et téléchargement de documents RH
* Gestion des fiches de paie
* Demandes et validation des congés
* Notifications et communication interne
* Journalisation et audit des actions sensibles

### Acteurs du système

* Employé
* Manager
* Gestionnaire RH
* Administrateur

---

## Conception logicielle

La conception repose sur des diagrammes UML (cas d’utilisation, classes, séquences et états) afin de modéliser clairement le fonctionnement du système.

### Principes appliqués

* **SOLID**

  * Single Responsibility Principle (SRP)
  * Open/Closed Principle (OCP)

### Design Patterns utilisés

* **State** : gestion du cycle de vie des demandes de congé
* **Strategy** : règles de validation selon le type d’absence

Ces choix permettent une architecture claire, extensible et maintenable.

---

## Sécurité et persistance

* Base de données relationnelle (PostgreSQL / MySQL)
* Authentification sécurisée
* Gestion des rôles et permissions
* Communications chiffrées en HTTPS
* Journalisation des actions pour la conformité RGPD

---

## Éco-conception

PeopleFirst intègre des principes d’éco-conception afin de limiter son empreinte environnementale :

* architecture modulaire pour éviter les refactorings lourds,
* centralisation des règles métier pour réduire les traitements redondants,
* limitation des échanges réseau inutiles,
* optimisation de la maintenabilité pour prolonger la durée de vie du logiciel.

---

## Auteur

Projet réalisé dans le cadre d’une conception logicielle autour de la plateforme **PeopleFirst**.

Auteur : * Pelagie AINTANGAR *

---

## Licence

Projet académique — à adapter selon le contexte du dépôt.
