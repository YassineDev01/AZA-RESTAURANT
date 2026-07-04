# CLAUDE.md

## Projet

Nom : AZA

Type : Application web de gestion et commande de restaurant.

Objectif :
Permettre aux clients de commander des plats en ligne avec livraison ou retrait sur place, tout en fournissant aux employés, livreurs et administrateurs les outils nécessaires à la gestion quotidienne du restaurant.

---

# Stack technique

## Backend

* PHP 8.3
* Symfony 7
* Doctrine ORM

## Frontend

* Twig
* Tailwind CSS
* JavaScript Vanilla

## Base de données

* PostgreSQL

## Administration

* EasyAdmin

## Paiement

* Stripe

## Emails

* Symfony Mailer

## Temps réel

* Mercure

## Conteneurisation

* Docker
* Docker Compose

---

# Architecture Symfony

src/

* Controller/
* Entity/
* Repository/
* Form/
* Security/
* Service/
* Event/
* EventSubscriber/
* EventListener/
* Message/
* MessageHandler/

templates/

* admin/
* client/
* employe/
* livreur/
* components/

assets/

* styles/
* js/

config/

migrations/

tests/

---

# Utilisateurs

## Administrateur

Permissions :

* Gestion utilisateurs
* Gestion catégories
* Gestion plats
* Gestion ingrédients
* Gestion commandes
* Gestion livreurs
* Gestion promotions
* Consultation statistiques

## Employé

Permissions :

* Consultation commandes
* Validation commandes
* Changement de statut
* Gestion préparation

## Livreur

Permissions :

* Consultation livraisons
* Mise à jour statut livraison

## Client

Permissions :

* Création compte
* Connexion
* Consultation menu
* Panier
* Commande
* Paiement
* Avis

---

# Entités principales

## Role

* id
* nom

## User

* id
* email
* password
* role
* isActive
* createdAt
* updatedAt

## Client

* id
* user
* nom
* prenom
* telephone
* adresse

## Employe

* id
* user
* nom
* prenom
* telephone

## Livreur

* id
* user
* nom
* prenom
* telephone
* statut

## Categorie

* id
* nom
* description

## Ingredient

* id
* nom
* image
* stock
* unite
* seuilAlerte

## Plat

* id
* categorie
* nom
* description
* prix
* image
* disponible

## PlatIngredient

* id
* plat
* ingredient
* quantite

## CodePromo

* id
* code
* reduction
* actif

## Commande

* id
* client
* livreur
* numero
* typeCommande
* statut
* total
* fraisLivraison
* dateRetrait
* createdAt

## DetailCommande

* id
* commande
* plat
* quantite
* prixUnitaire

## Paiement

* id
* commande
* stripePaymentId
* montant
* statut

## Livraison

* id
* commande
* adresse
* distanceKm
* statut

## Avis

* id
* client
* plat
* note
* commentaire

## Facture

* id
* commande
* numero
* fichierPdf

## Notification

* id
* utilisateur
* titre
* contenu
* lu
* createdAt

---

# Conventions de code

## PHP

* Respect PSR-12
* Une classe par fichier
* Typage strict obligatoire
* Utilisation des Enum PHP lorsque pertinent

## Symfony

* Logique métier dans les Services
* Contrôleurs les plus fins possible
* Repository uniquement pour les requêtes
* Utilisation des DTO si nécessaire

## Doctrine

* Utiliser les relations Doctrine
* Utiliser les migrations
* Éviter les requêtes SQL brutes

## Twig

* Utiliser des composants réutilisables
* Éviter la logique métier dans les templates

## Tailwind

* Mobile First
* Utiliser les composants utilitaires
* Respecter une charte graphique cohérente

---

# Fonctionnalités prioritaires

1. Authentification
2. Gestion des rôles
3. Catalogue produits
4. Panier
5. Commandes
6. Paiement Stripe
7. Factures PDF
8. Dashboard EasyAdmin

---

# Fonctionnalités secondaires

* Gestion du stock
* Notifications
* Emails
* Codes promotionnels
* Avis clients
* Temps réel Mercure

---

# Objectif CDA

Le projet doit démontrer :

* Analyse des besoins
* Conception UML
* Conception base de données relationnelle
* Développement Symfony
* Gestion des rôles et sécurité
* Développement Front-End
* Dockerisation
* Intégration d'API externes
* Gestion de projet Agile
* Déploiement et maintenance
