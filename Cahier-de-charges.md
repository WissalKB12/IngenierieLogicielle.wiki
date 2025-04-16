# 📄 1. Création d’une page Wiki

Cette page est hébergée sur le GitHub Wiki du dépôt :  
👉 [https://github.com/<ton-utilisateur>/<nom-du-projet>/wiki/Cahier-de-charges](https://github.com/<ton-utilisateur>/<nom-du-projet>/wiki/Cahier-de-charges)

---

## 🎯 2. Description détaillée du projet et des objectifs

**Nom du projet** : Ticket Management System  
**Type** : Application Web Java Spring Boot

**Objectif principal** :  
Développer une application Web permettant aux utilisateurs de soumettre des tickets (problèmes/bugs/demandes), et aux administrateurs de les suivre, assigner, traiter et clôturer.

**Fonctionnalités principales** :
- Création de tickets avec pièces jointes  
- Suivi de l'état (Nouveau, En cours, Résolu, Fermé)  
- Système d’authentification (utilisateur/admin)  
- Historique des tickets  
- Notification par email (optionnel)  

---

## 👥 3. Identification des acteurs et des rôles

| Acteur       | Rôle                                               |
|--------------|----------------------------------------------------|
| Utilisateur  | Créer un ticket, consulter son statut              |
| Administrateur | Visualiser tous les tickets, les assigner, changer leur statut |
| Système      | Gérer l’authentification, les notifications, la sauvegarde en BDD |

---

## ✅ 4. Exigences

### ➤ Fonctionnelles :
- Les utilisateurs peuvent créer un compte et se connecter  
- Les utilisateurs peuvent créer, modifier, supprimer leurs tickets  
- Les admins peuvent gérer tous les tickets  
- Les tickets sont consultables sous forme de tableau filtrable  
- Les états de ticket sont mis à jour par les admins  

### ➤ Non Fonctionnelles :
- L’application doit être responsive (mobile/tablette)  
- Performances : < 2 secondes de temps de réponse  
- Langage : Java + Spring Boot  
- Base de données : MySQL / PostgreSQL  
- Sécurité : Authentification via Spring Security  
- Tests : JUnit # 
- CI/CD : GitHub Actions ou Jenkins  

---

## 🗂️ 5. Plan de gestion des versions et des branches Git

**Stratégie Git** :
- `main` : Branche stable de production  
- `develop` : Intégration des nouvelles fonctionnalités  
- `feature/*` : Pour chaque nouvelle fonctionnalité  
- `bugfix/*` : Pour corriger des bugs identifiés  
- `release/*` : Préparation d'une version stable  
- `hotfix/*` : Correction urgente en production  

**Exemples** :
- `feature/ajout-authentification`  
- `bugfix/correction-affichage-tickets`  

**Plan de versionnement** :
- Version initiale : `0.0.1-SNAPSHOT`  
- Première version stable : `1.0.0`  
- Suivi selon le schéma **SemVer (X.Y.Z)**
