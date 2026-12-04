# Référence — Schémas dataLayer GA4

Fichier de référence chargé à la demande par `validate-tracking`.
Schémas complets par type d'événement, conformes aux événements recommandés GA4.

Règles transversales (valables pour TOUS les schémas) :
- `value` et `price` sont des **nombres** (pas de string, pas de virgule décimale).
- `currency` au format ISO 4217 (`EUR`, `USD`…), obligatoire dès qu'il y a un `value`.
- `items` est toujours un **tableau d'objets**, jamais une string.
- Aucun PII (email, nom, téléphone) dans les paramètres.
- Vider l'objet ecommerce avant chaque push : `dataLayer.push({ ecommerce: null });`

---

## Objet `item` (brique de base ecommerce)

Réutilisé dans tous les événements ecommerce ci-dessous.

```javascript
{
  item_id: 'SKU_12345',        // obligatoire (ou item_name)
  item_name: 'T-shirt coton',  // obligatoire (ou item_id)
  price: 29.90,                // number
  quantity: 2,                 // number
  // --- facultatifs mais recommandés ---
  item_brand: 'Nimsay',
  item_category: 'Vêtements',
  item_category2: 'Hauts',
  item_variant: 'Bleu / M',
  index: 0,                    // position dans une liste
  item_list_id: 'home_promo',
  item_list_name: 'Promo accueil',
  coupon: 'BIENVENUE10',
  discount: 3.00               // number, montant de la remise unitaire
}
```

---

## 1. view_item — consultation d'une fiche produit

```javascript
dataLayer.push({ ecommerce: null });
dataLayer.push({
  event: 'view_item',
  ecommerce: {
    currency: 'EUR',
    value: 29.90,
    items: [ { item_id: 'SKU_12345', item_name: 'T-shirt coton', price: 29.90, quantity: 1 } ]
  }
});
```

## 2. view_item_list — affichage d'une liste / catégorie

```javascript
dataLayer.push({ ecommerce: null });
dataLayer.push({
  event: 'view_item_list',
  ecommerce: {
    item_list_id: 'cat_hauts',
    item_list_name: 'Catégorie Hauts',
    items: [
      { item_id: 'SKU_12345', item_name: 'T-shirt coton', price: 29.90, index: 0 },
      { item_id: 'SKU_67890', item_name: 'Pull laine', price: 59.90, index: 1 }
    ]
  }
});
```

## 3. select_item — clic sur un produit dans une liste

```javascript
dataLayer.push({ ecommerce: null });
dataLayer.push({
  event: 'select_item',
  ecommerce: {
    item_list_id: 'cat_hauts',
    item_list_name: 'Catégorie Hauts',
    items: [ { item_id: 'SKU_12345', item_name: 'T-shirt coton', price: 29.90, index: 0 } ]
  }
});
```

## 4. add_to_cart — ajout au panier

```javascript
dataLayer.push({ ecommerce: null });
dataLayer.push({
  event: 'add_to_cart',
  ecommerce: {
    currency: 'EUR',
    value: 59.80,                // price * quantity
    items: [ { item_id: 'SKU_12345', item_name: 'T-shirt coton', price: 29.90, quantity: 2 } ]
  }
});
```

## 5. remove_from_cart — retrait du panier

```javascript
dataLayer.push({ ecommerce: null });
dataLayer.push({
  event: 'remove_from_cart',
  ecommerce: {
    currency: 'EUR',
    value: 29.90,
    items: [ { item_id: 'SKU_12345', item_name: 'T-shirt coton', price: 29.90, quantity: 1 } ]
  }
});
```

## 6. view_cart — consultation du panier

```javascript
dataLayer.push({ ecommerce: null });
dataLayer.push({
  event: 'view_cart',
  ecommerce: {
    currency: 'EUR',
    value: 89.70,                // somme du panier
    items: [
      { item_id: 'SKU_12345', item_name: 'T-shirt coton', price: 29.90, quantity: 2 },
      { item_id: 'SKU_67890', item_name: 'Pull laine', price: 59.90, quantity: 1 }
    ]
  }
});
```

## 7. begin_checkout — début de commande

```javascript
dataLayer.push({ ecommerce: null });
dataLayer.push({
  event: 'begin_checkout',
  ecommerce: {
    currency: 'EUR',
    value: 89.70,
    coupon: 'BIENVENUE10',       // facultatif
    items: [
      { item_id: 'SKU_12345', item_name: 'T-shirt coton', price: 29.90, quantity: 2 },
      { item_id: 'SKU_67890', item_name: 'Pull laine', price: 59.90, quantity: 1 }
    ]
  }
});
```

## 8. add_shipping_info — ajout des infos de livraison

```javascript
dataLayer.push({ ecommerce: null });
dataLayer.push({
  event: 'add_shipping_info',
  ecommerce: {
    currency: 'EUR',
    value: 89.70,
    shipping_tier: 'Standard',   // ex. Standard / Express
    items: [ /* mêmes items */ ]
  }
});
```

## 9. add_payment_info — ajout du moyen de paiement

```javascript
dataLayer.push({ ecommerce: null });
dataLayer.push({
  event: 'add_payment_info',
  ecommerce: {
    currency: 'EUR',
    value: 89.70,
    payment_type: 'Carte',       // ex. Carte / PayPal
    items: [ /* mêmes items */ ]
  }
});
```

## 10. purchase — achat confirmé ⚠️ événement critique

`transaction_id` obligatoire et **unique** (sinon doublons de revenus).

```javascript
dataLayer.push({ ecommerce: null });
dataLayer.push({
  event: 'purchase',
  ecommerce: {
    transaction_id: 'T_20261204_0001',  // unique, non réutilisable
    currency: 'EUR',
    value: 89.70,                        // total payé (hors ou avec taxe, à fixer et garder cohérent)
    tax: 14.95,
    shipping: 4.90,
    coupon: 'BIENVENUE10',
    items: [
      { item_id: 'SKU_12345', item_name: 'T-shirt coton', price: 29.90, quantity: 2 },
      { item_id: 'SKU_67890', item_name: 'Pull laine', price: 59.90, quantity: 1 }
    ]
  }
});
```

## 11. refund — remboursement (total ou partiel)

```javascript
// Remboursement TOTAL : reprendre le transaction_id, sans items
dataLayer.push({ ecommerce: null });
dataLayer.push({
  event: 'refund',
  ecommerce: { transaction_id: 'T_20261204_0001' }
});

// Remboursement PARTIEL : préciser les items concernés
dataLayer.push({ ecommerce: null });
dataLayer.push({
  event: 'refund',
  ecommerce: {
    transaction_id: 'T_20261204_0001',
    currency: 'EUR',
    value: 29.90,
    items: [ { item_id: 'SKU_12345', quantity: 1 } ]
  }
});
```

---

## Événements non-ecommerce courants

### generate_lead — formulaire de contact / devis

```javascript
dataLayer.push({
  event: 'generate_lead',
  currency: 'EUR',
  value: 0,                      // valeur estimée du lead si connue
  lead_source: 'formulaire_contact'  // paramètre custom
});
```

### sign_up — inscription

```javascript
dataLayer.push({ event: 'sign_up', method: 'email' });   // ou 'Google', 'Apple'…
```

### login — connexion

```javascript
dataLayer.push({ event: 'login', method: 'email' });
```

### search — recherche interne

```javascript
dataLayer.push({ event: 'search', search_term: 't-shirt bleu' });
```

### share — partage de contenu

```javascript
dataLayer.push({ event: 'share', method: 'twitter', content_type: 'produit', item_id: 'SKU_12345' });
```

### Événement custom (quand aucun recommandé ne convient)

```javascript
dataLayer.push({
  event: 'video_complete',       // snake_case
  video_title: 'Démo produit',   // paramètres custom
  video_percent: 100
});
```

---

## Limites GA4 à garder en tête

- **Nom d'événement** : 40 caractères max, lettres/chiffres/underscore, doit commencer par une lettre.
- **Nom de paramètre** : 40 caractères max.
- **Valeur de paramètre (texte)** : 100 caractères max (500 avec propriété étendue).
- **Paramètres par événement** : 25 max (hors paramètres automatiques).
- Les noms sont **sensibles à la casse** : `add_to_cart` ≠ `Add_To_Cart`.
- Enregistrer les paramètres custom comme **dimensions personnalisées** dans GA4,
  sinon ils ne remontent pas dans les rapports.
