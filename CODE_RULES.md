# CODE_RULES.md

# Règles de développement du projet AZA

## Objectif

Toutes les contributions au projet doivent respecter les règles définies dans ce document afin de garantir :

* la qualité du code ;
* la maintenabilité ;
* la cohérence de l'architecture ;
* le respect des bonnes pratiques Symfony.

---

# PHP

## Version

Utiliser exclusivement PHP 8.3.

## Typage

Toujours déclarer :

```php
declare(strict_types=1);
```

dans tous les fichiers PHP.

## Types

Les propriétés, paramètres et retours doivent être typés.

Exemple :

```php
public function findByEmail(string $email): ?User
{
    return $this->repository->findOneBy([
        'email' => $email,
    ]);
}
```

## Classes

Une seule classe par fichier.

Le nom du fichier doit correspondre au nom de la classe.

---

# Symfony

## Contrôleurs

Les contrôleurs doivent uniquement :

* recevoir la requête ;
* appeler les services ;
* retourner une réponse.

Aucune logique métier complexe dans les contrôleurs.

Mauvais exemple :

```php
public function createOrder()
{
    // calculs métier
}
```

Bon exemple :

```php
public function createOrder(
    OrderService $orderService
)
{
    $orderService->create();
}
```

---

## Services

Toute logique métier doit être placée dans :

```text
src/Service/
```

Exemples :

```text
OrderService
PaymentService
InvoiceService
StockService
NotificationService
```

---

## Repository

Les Repository ne doivent contenir que :

* requêtes Doctrine ;
* filtres ;
* recherches.

Aucune logique métier.

---

## Form

Tous les formulaires Symfony doivent être placés dans :

```text
src/Form/
```

---

# Doctrine

## Relations

Toujours utiliser les relations Doctrine :

* OneToOne
* OneToMany
* ManyToOne
* ManyToMany

Éviter les IDs manuels lorsque la relation existe.

---

## Migrations

Toute modification de structure doit passer par :

```bash
php bin/console make:migration
php bin/console doctrine:migrations:migrate
```

Ne jamais modifier directement la base.

---

# Entités

## Convention de nommage

Entités :

```text
User
Client
Employe
Livreur
Commande
Plat
Ingredient
```

Propriétés :

```php
private string $email;
private string $nom;
private float $prix;
```

Utiliser camelCase.

---

# Twig

## Structure

Templates :

```text
templates/

admin/
client/
employe/
livreur/
components/
emails/
```

---

## Composants

Les éléments réutilisables doivent être placés dans :

```text
templates/components/
```

Exemples :

```text
navbar.html.twig
footer.html.twig
alert.html.twig
card.html.twig
```

---

# TailwindCSS

## Design

Approche Mobile First obligatoire.

Ordre :

1. Mobile
2. Tablette
3. Desktop

---

## Couleurs

Palette principale :

```text
Primary : #D97706
Secondary : #1F2937
Success : #22C55E
Danger : #EF4444
```

---

# Sécurité

## Authentification

Utiliser le composant Security de Symfony.

Les mots de passe doivent être hashés.

---

## Autorisations

Accès via rôles :

```text
ROLE_ADMIN
ROLE_EMPLOYE
ROLE_LIVREUR
ROLE_CLIENT
```

Toujours protéger les routes sensibles.

Exemple :

```php
#[IsGranted('ROLE_ADMIN')]
```

---

# EasyAdmin

## Administration

Toutes les entités administrables doivent disposer d'un CRUD EasyAdmin.

Exemples :

* Plat
* Catégorie
* Commande
* Utilisateur
* Ingrédient

---

# Docker

## Services obligatoires

```yaml
php
nginx
postgres
mercure
```

---

# Git

## Branches

main

production uniquement

develop

développement principal

feature/nom-feature

nouvelle fonctionnalité

Exemple :

```text
feature/panier
feature/stripe-payment
feature/gestion-stock
```

---

# Commits

Convention :

```text
feat:
fix:
refactor:
docs:
test:
chore:
```

Exemples :

```text
feat: ajout du panier
feat: intégration stripe
fix: correction calcul total commande
docs: mise à jour README
```

---

# Tests

Toute logique métier importante doit être testée.

Priorité :

* OrderService
* PaymentService
* StockService

---

# Performances

Éviter :

* requêtes N+1 ;
* logique métier dans Twig ;
* requêtes SQL répétées.

Utiliser :

```php
JOIN FETCH
```

quand nécessaire.

---

# Objectif final

Le code doit être :

* lisible ;
* maintenable ;
* testé ;
* sécurisé ;
* compatible Symfony 7 ;
* compatible Docker ;
* conforme aux attentes du titre CDA.
