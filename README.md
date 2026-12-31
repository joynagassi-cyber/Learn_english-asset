# Learn English — plan d'apprentissage et ressources

Ce dépôt transforme un ZIP d'affiches et de vidéos d'apprentissage de
l'anglais (reçues via WhatsApp) en **éléments d'apprentissage exploitables** :

1. le ZIP a été décompressé et ses **46 fichiers (43 images + 3 vidéos)**
   sont classés et renommés dans [`ressources/`](ressources/) ;
2. tout le contenu a été **transcrit en Markdown** dans le dossier
   [`apprentissage/`](apprentissage/), organisé en modules par thème et par niveau ;
3. des **compléments Internet gratuits** (cours, écoute, prononciation,
   échanges linguistiques) sont référencés dans le module 12 ; le moteur
   d'apprentissage lui-même est **SCYForge** (module 13).

## Commencer ici

👉 **[00 — Plan d'apprentissage](apprentissage/00-plan-d-apprentissage.md)**
(diagnostic des ressources, routine quotidienne de 30–45 min,
plan sur 12 semaines de A1 vers A2).

## Les modules

| Module | Contenu |
|---|---|
| [01 — Phrases de base](apprentissage/01-phrases-de-base.md) | Phrases du quotidien, présent simple/continu, transcription des 3 vidéos |
| [02 — Expressions quotidiennes](apprentissage/02-expressions-quotidiennes.md) | Réactions, encouragements, accord à contrecœur |
| [03 — Émotions, états et sentiments](apprentissage/03-emotions-etats-sentiments.md) | *I am…*, découragement, déception |
| [04 — Vocabulaire : adjectifs](apprentissage/04-vocabulaire-adjectifs.md) | Adjectifs essentiels et paires de contraires |
| [05 — Temps, adverbes et routine](apprentissage/05-temps-adverbes-et-routine.md) | *Today/Yesterday…*, adverbes de fréquence, routine |
| [06 — Grammaire : structures](apprentissage/06-grammaire-structures.md) | *Can you…?*, *have to*, passé parfait négatif |
| [07 — Verbes et phrasal verbs](apprentissage/07-verbes-phrasal-verbs.md) | *Wake up, turn on, give up…* |
| [08 — Conversation et vie quotidienne](apprentissage/08-conversation-vie-quotidienne.md) | Repas, santé, météo, travail, téléphone, emploi |
| [09 — Relations et vie sociale](apprentissage/09-relations-vie-sociale.md) | Prendre son temps, compliments, vœux |
| [10 — Proverbes](apprentissage/10-proverbes.md) | 10 proverbes FR ↔ EN |
| [11 — Exercices et auto-évaluation](apprentissage/11-exercices-revision-auto-evaluation.md) | Flashcards, quiz de révision, grille CECR |
| [12 — Ressources en ligne](apprentissage/12-ressources-en-ligne.md) | Compléments gratuits (sources de corpus) : BBC, British Council, VOA, Tandem… |
| [13 — SCYForge : méthode et preuve](apprentissage/13-scyforge-methode-et-preuve.md) | Votre logiciel sur mesure comme moteur (APEX, ARENA vocale, Teach-Back) + protocole de preuve sur 28 jours |

## Annexes

- [Inventaire des sources](apprentissage/annexe-inventaire-des-sources.md) :
  correspondance entre chaque fichier du ZIP d'origine et son
  nouveau classement.
- [Corrections relevées](apprentissage/annexe-corrections.md) :
  coquilles et erreurs de traduction corrigées dans les modules
  (les images d'origine sont inchangées).

## Structure du dépôt

```
.
├── WhatsApp Unknown 2026-12-22 at 10.26.42.zip   # archive d'origine (8,2 Mo)
├── README.md                                      # ce fichier
├── ressources/                                    # 46 fichiers extraits, classés par thème
│   ├── 01-phrases-de-base/
│   ├── 02-expressions/
│   ├── 03-emotions-etats/
│   ├── 04-vocabulaire/
│   ├── 05-temps-et-routine/
│   ├── 06-grammaire/
│   ├── 07-phrasal-verbs/
│   ├── 08-conversation-quotidien/
│   ├── 09-relations-vie-sociale/
│   ├── 10-proverbes/
│   └── 11-hors-anglais-apprendre-le-francais/    # 2 fichiers sur le français
└── apprentissage/                                 # modules Markdown (00 → 13 + annexes)
```
