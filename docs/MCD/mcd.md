# MCD - Modèle Conceptuel de Données - Projet AZA

## 1. Introduction

Le MCD du projet AZA représente les données principales du système et les relations entre elles.

Il permet de comprendre la structure globale avant la création de la base de données.

---

## 2. Entités principales

---

### 👤 USER

- id
- email
- password
- roles
- is_active
- created_at

---

### 👤 CLIENT_PROFILE

- id
- firstname
- lastname
- phone

---

### 👨‍🍳 EMPLOYEE_PROFILE

- id
- firstname
- lastname
- phone
- hire_date
- position

---

### 🚚 DELIVERY_PROFILE

- id
- firstname
- lastname
- phone
- vehicle_type
- is_available

---

### 🏠 ADDRESS

- id
- street
- city
- postal_code
- country

---

### 🍔 CATEGORY

- id
- name

---

### 🍟 PRODUCT

- id
- name
- description
- price
- image
- is_available

---

### 🧂 INGREDIENT

- id
- name
- is_extra
- extra_price

---

### 🧾 ORDER

- id
- type (livraison / retrait)
- status
- total_price
- delivery_price
- created_at

---

### 📦 ORDER_ITEM

- id
- quantity
- unit_price

---

### 🚚 DELIVERY

- id
- address
- distance_km
- delivery_price
- status

---

### ⭐ REVIEW

- id
- rating
- comment
- created_at

---

### 🎁 PROMOTION

- id
- name
- discount
- start_date
- end_date

---

### 🕒 OPENING_HOURS

- id
- day
- open_time
- close_time

---

### 🔔 NOTIFICATION

- id
- message
- type
- is_read
- created_at

---

# 3. Associations (relations)

---

## 👤 USER → PROFILE

- 1 USER peut avoir **0 ou 1 PROFILE**
- (client, employé ou livreur)

👉 Relation : **USER (1,1) → PROFILE (0,1)**

---

## 👤 USER → ADDRESS

- 1 USER peut avoir **plusieurs ADDRESS**
- 1 ADDRESS appartient à **1 USER**

👉 Relation : **USER (1,N) → ADDRESS (1,1)**

---

## 🍔 CATEGORY → PRODUCT

- 1 CATEGORY contient plusieurs PRODUCTS
- 1 PRODUCT appartient à 1 CATEGORY

👉 Relation : **CATEGORY (1,N) → PRODUCT (1,1)**

---

## 🍟 PRODUCT → INGREDIENT

- 1 PRODUCT contient plusieurs INGREDIENTS
- 1 INGREDIENT appartient à 1 PRODUCT

👉 Relation : **PRODUCT (1,N) → INGREDIENT (1,1)**

---

## 👤 USER → ORDER

- 1 USER peut passer plusieurs ORDERS
- 1 ORDER appartient à 1 USER

👉 Relation : **USER (1,N) → ORDER (1,1)**

---

## 🧾 ORDER → ORDER_ITEM

- 1 ORDER contient plusieurs ORDER_ITEMS
- 1 ORDER_ITEM appartient à 1 ORDER

👉 Relation : **ORDER (1,N) → ORDER_ITEM (1,1)**

---

## 🍔 PRODUCT → ORDER_ITEM

- 1 PRODUCT peut apparaître dans plusieurs ORDER_ITEMS
- 1 ORDER_ITEM concerne 1 PRODUCT

👉 Relation : **PRODUCT (1,N) → ORDER_ITEM (1,1)**

---

## 🧾 ORDER → DELIVERY

- 1 ORDER peut avoir 0 ou 1 DELIVERY
- 1 DELIVERY appartient à 1 ORDER

👉 Relation : **ORDER (1,1) → DELIVERY (0,1)**

---

## 👤 USER → REVIEW

- 1 USER peut écrire plusieurs REVIEWS
- 1 REVIEW appartient à 1 USER

👉 Relation : **USER (1,N) → REVIEW (1,1)**

---

## 🍔 PRODUCT → REVIEW

- 1 PRODUCT peut recevoir plusieurs REVIEWS
- 1 REVIEW concerne 1 PRODUCT

👉 Relation : **PRODUCT (1,N) → REVIEW (1,1)**

---

## 🎁 PROMOTION → PRODUCT / CATEGORY

- 1 PROMOTION peut s’appliquer à plusieurs PRODUCTS ou CATEGORY
- relation flexible (souvent ManyToMany)

👉 Relation : **PROMOTION (1,N) → PRODUCT (0,N)**

---

## 🔔 USER → NOTIFICATION

- 1 USER reçoit plusieurs NOTIFICATIONS
- 1 NOTIFICATION appartient à 1 USER

👉 Relation : **USER (1,N) → NOTIFICATION (1,1)**

---

## 4. Résumé

Le MCD du projet AZA permet de structurer :

- les utilisateurs et leurs rôles
- les produits et catégories
- les commandes et leur contenu
- la livraison
- les notifications

Ce modèle est simple, clair et adapté à une application Symfony de type restaurant en ligne.