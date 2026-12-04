# ga4-tracking-skills

Un bundle de **compétences IA (Agent Skills)** pour le tracking GA4 / GTM, conçu
pour être chargé par un agent (Claude Code, un pipeline RAG, un assistant) et
l'aider à produire, valider et sécuriser un plan de tagage conforme.

Chaque compétence est un dossier contenant un `SKILL.md` : un en-tête structuré
qui décrit *quand* la compétence doit se déclencher, suivi d'une méthodologie, de
schémas prêts à l'emploi et de paires « ❌ à éviter / ✅ correct ».

> **Architecture inspirée du pattern [Agent Skills](https://github.com/elementalsouls/Claude-BugHunter)**
> (découpage modulaire + déclenchement par description + divulgation progressive),
> transposé au domaine de la data analytics et du tracking.

## Pourquoi ce repo

La plupart des assistants GA4 reposent sur un gros prompt unique qui mélange tout.
Ici, la connaissance est **découpée en modules routés par leur description** : l'agent
ne charge que la compétence pertinente pour la question posée. Résultat : moins de
bruit, un contexte plus léger, des réponses plus précises — et une base de
connaissance maintenable.

Ce dépôt sert aussi de brique à un projet RAG d'assistant GA4/GTM.

## Compétences

| Compétence | Rôle |
|---|---|
| `validate-tracking` | La porte de validation : 7 questions à passer avant toute mise en prod, checklist de recette |
| `validate-tracking/reference/datalayer-schemas` | Schémas dataLayer complets par type d'événement (ecommerce + lead/auth/custom) |
| `consent-mode-rgpd` | Implémentation et contrôle du Consent Mode v2 en conformité RGPD / CNIL |

## Structure

```
skills/
├── validate-tracking/
│   ├── SKILL.md
│   └── reference/
│       └── datalayer-schemas.md     ← chargé à la demande (divulgation progressive)
└── consent-mode-rgpd/
    └── SKILL.md
```

## Anatomie d'un SKILL.md

```yaml
---
name: validate-tracking
description: >
  ... ce que fait la compétence ...
  À utiliser quand ... ← le signal qui déclenche le chargement
sources: [...]
---
```

Le champ `description` porte tout le poids : c'est lui qui est comparé à la demande
de l'utilisateur pour décider du chargement. Structure en 3 temps : *ce que c'est*
+ *sur quoi c'est basé* + *quand l'utiliser*.

## Utilisation

- **Avec Claude Code** : copier `skills/` dans `~/.claude/skills/`. Les compétences
  se chargent automatiquement selon le sujet de la demande.
- **Dans un pipeline RAG** : indexer chaque `SKILL.md` et son `reference/` comme
  sources ; router sur le champ `description`.

## Avertissement

Ces fichiers sont des **modèles de travail**. Les schémas GA4 et surtout la partie
Consent Mode v2 / CNIL évoluent régulièrement : toujours recouper avec la
documentation officielle Google et les lignes directrices CNIL en vigueur avant
une implémentation client réelle.

## Licence

MIT pour la structure et le code d'exemple. Le contenu méthodologique peut être
réutilisé en citant ce dépôt.

---

Par **Yasmine Makia** — profil hybride web / data / marketing · tracking · RAG & LLM.
