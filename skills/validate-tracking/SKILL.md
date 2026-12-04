---
name: validate-tracking
description: >
  Porte de validation d'un plan de tagage GA4/GTM avant mise en production.
  Basée sur la documentation officielle Google Analytics 4, les bonnes pratiques
  GTM et les recommandations CNIL/RGPD. À utiliser dès qu'un plan de tagage, un
  événement ou une configuration de tracking est prêt à être validé, recetté ou
  déployé — AVANT toute mise en prod.
sources: [google-ga4-docs, cnil, gtm-best-practices]
---

# Validate Tracking — la porte avant la prod

Cette compétence ne crée pas de tracking : elle **valide** un plan de tagage déjà
rédigé. Rien ne part en production sans passer les 7 questions ci-dessous.

Principe directeur : **un seul NON = STOP**. On corrige, puis on repasse la porte.
Cette discipline est ce qui sépare un tracking fiable d'un tracking qui pollue les
données et expose juridiquement.

## La porte des 7 questions

1. **Conformité consentement** — Chaque événement qui collecte de la donnée est-il
   conditionné au Consent Mode v2 (ou bloqué tant que le consentement n'est pas
   donné) ? Aucun tag marketing ne se déclenche-t-il avant le choix de l'utilisateur ?
2. **Donnée personnelle** — Aucun PII (email, téléphone, nom, ID interne identifiant)
   n'est-il envoyé en clair dans un paramètre d'événement ou une dimension ? (interdit
   par les conditions GA4 + RGPD)
3. **Structure dataLayer** — Le `dataLayer.push` suit-il le schéma attendu (nom
   d'event, objets imbriqués corrects, types cohérents) ? Pas de clé manquante ni mal
   nommée ?
4. **Nommage** — Les noms d'événements et de paramètres respectent-ils la convention
   (snake_case, événements recommandés GA4 quand ils existent, pas de caractères
   interdits, limites de longueur) ?
5. **Déclenchement** — Le trigger se déclenche-t-il au bon moment, une seule fois,
   sur les bonnes pages/conditions ? Pas de double comptage, pas de fuite sur des
   pages hors scope ?
6. **Preuve en Preview** — Le comportement est-il vérifié en mode Preview GTM / Tag
   Assistant / DebugView GA4, avec capture à l'appui, et pas seulement « ça devrait
   marcher » ?
7. **Pas de régression** — Le changement casse-t-il un tag existant, une conversion
   déjà suivie, ou une dimension dont dépend un rapport ? Vérifié contre l'état
   précédent ?

> Une seule réponse NON → on ne valide pas. On liste les corrections et on repasse.

## Signaux d'alerte à repérer tout de suite

- Un tag Google Ads / Meta / LinkedIn qui se déclenche sur « All Pages » sans
  condition de consentement.
- Un paramètre nommé `user_email`, `client_id` perso, `user_id` = email hashé mal,
  ou un `userId` qui ressemble à un identifiant nominatif.
- Un `purchase` sans `transaction_id` (→ doublons de revenus) ou un `transaction_id`
  réutilisable.
- Des events custom là où un **événement recommandé GA4** existe (ex. `add_to_cart`,
  `begin_checkout`) — on perd les rapports natifs.
- Un trigger basé sur un sélecteur CSS fragile qui cassera au prochain déploiement.

## dataLayer : ❌ vs ✅

```javascript
// ❌ MAUVAIS : PII en clair, structure plate, nom non conforme
dataLayer.push({
  'event': 'Purchase',               // PascalCase non conforme GA4
  'userEmail': 'jean@exemple.fr',    // PII interdit en clair
  'value': '49.90',                  // string au lieu de number
  'items': 'tshirt'                  // doit être un tableau d'objets
});
```

```javascript
// ✅ BON : conforme GA4, pas de PII, types corrects
dataLayer.push({
  event: 'purchase',
  ecommerce: {
    transaction_id: 'T_12345',       // unique, non réutilisable
    value: 49.90,                    // number
    currency: 'EUR',
    items: [
      { item_id: 'SKU_TSHIRT', item_name: 'T-shirt', price: 49.90, quantity: 1 }
    ]
  }
});
```

## Consentement : ❌ vs ✅

```javascript
// ❌ MAUVAIS : collecte avant tout choix de l'utilisateur
gtag('event', 'page_view');          // part immédiatement, aucun gating
```

```javascript
// ✅ BON : état par défaut refusé, mise à jour après choix CMP
gtag('consent', 'default', {
  ad_storage: 'denied',
  analytics_storage: 'denied',
  ad_user_data: 'denied',
  ad_personalization: 'denied'
});
// ... après acceptation via la CMP :
gtag('consent', 'update', { analytics_storage: 'granted', ad_storage: 'granted' });
```

## Checklist de recette (à cocher avant de valider)

- [ ] DebugView GA4 montre l'événement avec les bons paramètres
- [ ] Mode Preview GTM : le bon tag se déclenche, les autres non
- [ ] Aucun tag ne part avant le consentement (testé en refusant tout)
- [ ] Aucun PII dans les paramètres (vérifié dans la requête réseau)
- [ ] `transaction_id` présent et unique sur les achats
- [ ] Noms conformes à la convention snake_case
- [ ] Capture d'écran de preuve archivée (sans cookies/PII visibles)
- [ ] Rapports existants non impactés

## Référence détaillée (chargée à la demande)

Pour les schémas dataLayer complets par type d'événement et les tables de
correspondance, voir `reference/datalayer-schemas.md`.
