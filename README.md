# TP Spring Boot – JPA, Spring Data et Gestion des Produits

## Objectif
Mettre en place une application Spring Boot permettant de gérer des produits en utilisant **Spring Data JPA**, **Hibernate** et une base de données relationnelle.  
Ce TP permet également de tester les principales opérations CRUD et de migrer la base de données de **H2** vers **MySQL**.

---

## Technologies utilisées
- Spring Boot
- Spring Web
- Spring Data JPA
- Hibernate
- H2 Database
- MySQL
- Lombok

---

## 

### 1. Création du projet Spring Initializer
Un projet Spring Boot a été créé via **Spring Initializr** avec les dépendances suivantes :
- Spring Web
- Spring Data JPA
- H2 Database
- Lombok

---

### 2. Création de l’entité JPA `Product`
Une entité JPA `Product` a été créée avec les attributs suivants :
- `id` : de type `Long`
- `name` : de type `String`
- `price` : de type `double`
- `quantity` : de type `int`

Les annotations JPA ont été utilisées pour le mapping objet–relationnel.

---

### 3. Configuration de l’unité de persistance
La configuration de la base de données et de JPA a été effectuée dans le fichier `application.properties`, notamment :
- URL de la base de données
- Driver JDBC
- Dialect Hibernate
- Paramètres de génération des tables

---

### 4. Création de l’interface Repository
Une interface `ProductRepository` basée sur **Spring Data JPA** a été créée en étendant `JpaRepository`, permettant d’accéder aux méthodes CRUD sans implémentation manuelle.

---

### 5. Test des opérations de gestion des produits
Les opérations suivantes ont été testées à travers la couche DAO :
- Ajout de produits
- Consultation de tous les produits
- Consultation d’un produit par son identifiant
- Mise à jour d’un produit
- Suppression d’un produit

---

### 6. Migration de la base de données
La base de données a été migrée de **H2 Database** vers **MySQL** :
- Modification de la configuration dans `application.properties`
- Ajout du driver MySQL
- Vérification du bon fonctionnement de l’application avec MySQL
![img.png](img.png)
---


## Conclusion
Ce TP a permis de maîtriser :
- La création d’entités JPA
- L’utilisation de Spring Data JPA pour la gestion des données
- La configuration des bases de données
- La migration de H2 vers MySQL

---

