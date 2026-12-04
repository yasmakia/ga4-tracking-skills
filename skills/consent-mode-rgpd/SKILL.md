---
name: consent-mode-rgpd
description: >
  Implémentation et vérification du Google Consent Mode v2 en conformité
  RGPD / recommandations CNIL. Basée sur la documentation officielle Google
  et les lignes directrices CNIL sur les cookies et traceurs. À utiliser quand
  on configure le consentement, une CMP, les balises Consent Mode, ou qu'on
  contrôle la conformité d'un tracking avant mise en production.
sources: [google-consent-mode-docs, cnil-cookies-traceurs]
---

# Consent Mode v2 & conformité RGPD

Cette compétence couvre la mise en place du consentement et sa vérification.
Objectif : aucun traceur non essentiel ne se déclenche avant un choix explicite,
et les balises Google reçoivent correctement l'état du consentement.

⚠️ Sujet mouvant : le Consent Mode v2 et les attentes CNIL évoluent régulièrement.
Toujours recouper avec la doc officielle Google et les lignes directrices CNIL en
vigueur avant une implémentation client.

## Les 4 signaux de consentement (Consent Mode v2)

| Signal | Rôle | Exemple de traceur concerné |
|---|---|---|
| `analytics_storage` | Stockage analytics (cookies GA4) | GA4 |
| `ad_storage` | Stockage publicitaire | Google Ads, remarketing |
| `ad_user_data` | Envoi de données utilisateur à Google (pub) | Google Ads |
| `ad_personalization` | Personnalisation publicitaire / remarketing | Google Ads |

Deux signaux techniques complémentaires existent (`functionality_storage`,
`security_storage`) mais ne sont pas pilotés par le choix pub/analytics.

## Basic vs Advanced — choisir le bon mode

- **Advanced** : les balises Google se chargent dès le départ et envoient des
  *pings* sans cookie (modélisation du comportement) tant que le consentement
  n'est pas donné. Plus de données modélisées, mais des requêtes partent avant
  consentement → **à valider juridiquement avec la CNIL/DPO**.
- **Basic** : les balises ne se chargent **pas du tout** tant que le consentement
  n'est pas accordé. Posture la plus prudente côté RGPD, moins de modélisation.

Ne pas trancher seul : c'est une décision conformité, pas uniquement technique.

## Implémentation : l'ordre est critique

Le `consent default` doit partir **avant** le chargement de toute balise Google.

```html
<!-- 1. AVANT le script GTM/gtag : état par défaut = tout refusé -->
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){ dataLayer.push(arguments); }
  gtag('consent', 'default', {
    ad_storage: 'denied',
    ad_user_data: 'denied',
    ad_personalization: 'denied',
    analytics_storage: 'denied',
    wait_for_update: 500          // ms d'attente du choix avant d'agir
  });
</script>

<!-- 2. Ensuite seulement : chargement GTM / gtag -->
```

```javascript
// 3. Après le choix de l'utilisateur via la CMP :
gtag('consent', 'update', {
  ad_storage: 'granted',
  ad_user_data: 'granted',
  ad_personalization: 'granted',
  analytics_storage: 'granted'
});
```

## ❌ vs ✅

```javascript
// ❌ MAUVAIS : default après le chargement des balises → fuite avant consentement
// (GTM déjà chargé, GA4 a déjà posé son cookie)
gtag('consent', 'default', { analytics_storage: 'denied' });
```

```javascript
// ✅ BON : default AVANT tout, tout en 'denied', puis update au choix
gtag('consent', 'default', {
  ad_storage: 'denied', ad_user_data: 'denied',
  ad_personalization: 'denied', analytics_storage: 'denied',
  wait_for_update: 500
});
```

```html
<!-- ❌ MAUVAIS : cookie wall sans alternative, cases pré-cochées -->
<input type="checkbox" checked> J'accepte tous les cookies
```

```html
<!-- ✅ BON : refus aussi simple que l'acceptation, rien de pré-coché -->
<button>Tout accepter</button>
<button>Tout refuser</button>
<button>Personnaliser</button>
```

## Règles CNIL à ne jamais enfreindre

- **Refuser doit être aussi simple qu'accepter** : bouton « Tout refuser » au même
  niveau que « Tout accepter », dès le premier écran.
- **Pas de consentement par défaut** : aucune case pré-cochée, le silence ne vaut
  pas accord.
- **Pas de dépôt avant choix** pour les traceurs non essentiels (mesure d'audience
  publicitaire, remarketing).
- **Durée de vie du choix** : re-demander le consentement au bout d'un délai
  raisonnable (la CNIL recommande ~6 mois).
- **Preuve du consentement** : la CMP doit conserver une trace du choix.
- **Exemption possible** : la mesure d'audience strictement nécessaire et anonyme
  peut être exemptée si elle respecte les conditions CNIL (pas de recoupement, pas
  de suivi inter-sites). GA4 standard n'entre pas d'office dans l'exemption.

## Checklist de vérification

- [ ] `consent default` en tout-`denied` présent AVANT le conteneur GTM
- [ ] Aucun cookie GA/Ads posé avant acceptation (vérifié dans l'onglet Application)
- [ ] Bouton « Tout refuser » visible au 1ᵉʳ niveau, à parité avec « Tout accepter »
- [ ] Aucune case pré-cochée
- [ ] `consent update` déclenché correctement par la CMP après choix
- [ ] Les 4 signaux v2 sont bien envoyés (pas seulement `analytics_storage`)
- [ ] Comportement testé en refusant, puis en acceptant (DebugView + onglet réseau)
- [ ] Choix du mode Basic/Advanced validé avec le DPO / la conformité

## Débogage

- **GTM Preview** : vérifier l'onglet « Consent » de chaque tag → statut des signaux.
- **Google Tag Assistant** : confirme la réception des signaux consent.
- **Onglet Application → Cookies** : contrôler qu'aucun `_ga`, `_gcl_*` n'apparaît
  avant acceptation.
- **Onglet Réseau** : filtrer `collect` / `google-analytics` et vérifier le paramètre
  `gcs` (ex. `gcs=G100` = tout refusé, `gcs=G111` = tout accordé).
