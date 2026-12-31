# 13 — SCYForge : votre moteur sur mesure, et la preuve par vous-même

> **Décision actée** : pas d'Anki, pas de NotebookLM. Le logiciel
> d'apprentissage utilisé sera **SCYForge** (dépôt
> `joynagassi-cyber/SCYForge`, analysé pour ce module : Constitution, Vision, specs `minddoc/` s00–s14, code `backend_rs`/`backend_ts`/`frontend_react` et `packs/cyber`),
> construit par vos soins. L'objectif n'est pas seulement d'apprendre
> l'anglais : c'est d'avoir une **preuve concrète, sur vous-même**,
> que la méthode incarnée dans SCYForge fonctionne réellement —
> apprendre à parler une langue mobilisant presque toutes les
> features du logiciel.

## 13.1 Ce que contient réellement SCYForge (état lu dans le dépôt)

SCYForge est une **plateforme d'apprentissage agentique** : l'utilisateur
déclare un objectif, et un pipeline d'agents orchestre ingestion,
génération, rétention et certification (« zéro friction, règle des
2 clics », `minddoc/project_context_short.md`).

**Les 3 piliers** (`project_context_short.md`, `CONSTITUTION.md`) :

1. **Semantic Tree + DCID** — une structure unique du savoir
   (arbre sémantique du domaine, de l'organisation et de l'apprenant),
   avec 9 providers DCID et 5 opérations canoniques par Domain Pack.
2. **Pipeline ASCENT** — 18 agents (13 `IN_MVP` + 5 `POST_MVP`) qui
   transmettent l'objectif jusqu'à « l'autonomie prouvée ».
3. **Generative Forest Engine** — création de savoir nouveau
   (Pollination → Seed → Germination).

**Stack** : Rust + Axum (calcul) · TypeScript + Mastra (orchestration
des agents) · React 18 + Vite + Tailwind (frontend) · PostgreSQL 15+
+ pgvector (base + vecteurs).

**État du code (vérifié)** : le dépôt (branche `main`, 1 187 fichiers,
dont ~1 100 Markdown) est au stade **Sprint 0** — les spécifications
sont très complètes (`minddoc/s00` à `s14`), et le code livré se limite
à la fondation `backend_rs/crates/scy-shared` (types réels et
cohérents : `SemanticNode`, `DomainPackManifest`, `Card` types B01–B10,
seuils de maîtrise **définis par le pack**, pas en dur dans le core),
un frontend React *stub* et un `backend_ts` *stub* Mastra. Les crates
`scy-apex-fsrs`, `scy-cosmos-kg`, `scy-brain-rag`, etc. sont commentés
dans le `Cargo.toml` en attente des sprints suivants.

**Le mécanisme clé pour nous — les Domain Packs** : le beachhead MVP
(28 jours) est le pack `packs/cyber/` (cybersécurité SOC), qui fournit :
`ontology` (arbre MITRE ATT&CK : 14 troncs, 130 feuilles),
`corpus`, `role_taxonomy`, `decision_scenarios` (scénarios ARENA),
`proof_rubric`, `retention_policy`. Règle d'or du dépôt : **zéro terme
métier dans le core, tout vit dans le pack** — un nouveau domaine =
un nouveau pack, sans toucher au cœur.

## 13.2 Correspondance besoin d'anglais ↔ feature SCYForge

Apprendre à *parler* anglais touche presque toutes les features.
Voici la correspondance exacte avec vos spécifications :

| Besoin pour parler anglais correctement | Feature SCYForge | Spécification (dépôt SCYForge) |
|---|---|---|
| Retenir durablement les phrases (remplace Anki) | **APEX / FSRS 5.0** : scheduler de révision espacée maison, cartes types B01–B10 | `minddoc/s05_apex_retention_system/` (`scheduler_fsrs`, `flashcards_apex`) |
| Mesurer son niveau réel, pas « connaître » | **SMI Calculator** : score 5 dimensions — *retention, precision, speed, depth* (Bloom), *application* (ARENA), moyenne harmonique pondérée | s05 `spec_and_patterns.md` (`SmiProfile`) |
| Parler à voix haute avec un interlocuteur patient | **ARENA (AGENT-11)** : roleplay Full-AI multi-tours, personas en machine à états (HSM), *mood score*, transcription de session | `s03…/ag11_arena/scy_ag11_arena_spec.md` |
| Voix temps réel, interruptions naturelles | **LiveKit Voice** : 5 cas d'usage vocaux (ARENA, BRAIN, CHRONICLE, COSMOS, DAG), architectures *realtime* et *cascade* (STT+LLM+TTS), détection de tour | `s00_architecture_standards/scy_livekit_voice_spec.md` |
| Ne pas brûler les étapes | **FSRS Stability Gate** : ARENA verrouillée tant que la stabilité des concepts requis < 3,0 jours (D-OPT-051) | s05, AG11 §3 |
| Expliquer pour vraiment maîtriser | **STUDENT-AI Teach-Back** : vous expliquez à un élève virtuel ; si le score < 40 %, diagnostic *faille sémantique* vs *faille logique* + fiche d'analogie ciblée (B06) | s05 `student_ai_teach_back/` |
| Preuve de compétence | **AGENT-09 Skill Certifier + Proof of Skill** : score pratique ARENA ≥ seuil du pack, grilles explicites validées Zod, jamais d'appréciation arbitraire | `s00_prd/scy_prd_part_2_ascent_pipeline.md`, AG11 |
| Parcours personnalisé et adaptatif | **ASCENT** : AG04 Learning Conductor (DAG du parcours), AG05 Performance Analyzer, AG06 Adaptive Router, AG07 Drift Guardian | `s03_ascent_pipeline_agents/` |
| Journal oral quotidien | **CHRONICLE (AGENT-10)** : coéquipier IA quotidien, *daily pulse* vocal | s03, spec LiveKit §4.3 |
| Corpus interrogeable | **BRAIN (RAG)** sur le corpus du pack + **COSMOS** (visualisation de l'arbre, 26 modes) pour voir ses lacunes | `s06_scy_brain_rag_assistant/`, `s04_scy_cosmos…` |
| Ingérer nos affiches/modules | **Ingestion Cores** (13 cores) + AG02 Content Scout : nos modules Markdown actuels deviennent le corpus du pack | `s01_ingestion_cores/`, s03 AG02 |
| Validation sans hallucination | **AG13 Cognitive Validator + HARMONIST** : scénarios et scores validés avant présentation | `s09_harmonist_validation_gates/`, AG11 §4 |

Votre Constitution joue en votre faveur : **Markdown souverain + Git
comme source de vérité** signifie que la méthode peut tourner *dès
aujourd'hui* en Markdown/Git (vos modules 01–10 en sont déjà la
matière), et que le code viendra ensuite automatiser une boucle déjà
validée — au lieu de coder dans le vide.

## 13.3 Le pack à créer : `packs/english` (modèle : `packs/cyber`)

Aucun pack anglais n'existe encore dans le dépôt. Voici sa conception,
strictement calquée sur le manifest cyber (`ontology`, `corpus`,
`role_taxonomy`, `decision_scenarios`, `proof_rubric`,
`retention_policy`) :

```json
{
  "pack_id": "english",
  "version": "0.1.0",
  "display_name": "Anglais oral — du quotidien à l'autonomie (A1→B1)",
  "core_api_version": ">=1.0 <2.0",
  "pivot_ontology": "cecr",
  "provides": {
    "ontology": true, "corpus": true, "role_taxonomy": true,
    "decision_scenarios": true, "proof_rubric": true,
    "retention_policy": true, "validation_guard": "partial"
  }
}
```

- **`ontology/`** — arbre sémantique CECR généré depuis les modules
  01–10 de ce dépôt : *troncs* = compétences (Speaking, Listening,
  Grammar, Vocabulary, Pronunciation, Interaction),
  *branches* = les 10 modules, *feuilles* = les phrases (~500).
  La « densité » cyber (règles Sigma) devient ici la **fréquence
  d'usage** de chaque phrase dans le corpus.
- **`corpus/`** — les modules Markdown 01–10 (et les transcriptions des
  vidéos), transformés en cartes APEX types B01–B10
  (`front`: phrase FR ou contexte ; `back`: phrase EN + exemple).
- **`roles/`** — la taxonomie des interlocuteurs ARENA (HSM) :
  serveur(se) au restaurant, médecin, collègue, recruteur,
  ami(e) — chacun avec états (accueillant → curieux → pressé…).
- **`scenarios/`** — les dialogues des modules 08–09 convertis en
  scénarios ARENA avec grille d'évaluation :
  *commander au restaurant*, *appeler pour un rendez-vous médical*,
  *entretien d'embauche*, *faire connaissance*, *expliquer un retard
  au travail*.
- **`rubric/`** — grille Proof of Skill alignée sur le SMI :
  intelligibilité/prononciation, étendue de vocabulaire, correction
  grammaticale, fluidité (vitesse), interaction (gestion des tours).
  Seuils **définis dans le pack**, comme l'exige déjà `scy-shared`
  (décision HITL Q8 : aucun seuil en dur dans le core).

## 13.4 Protocole de preuve concrète (auto-expérimentation falsifiable)

Pour que ce soit une *preuve* et non un ressenti, on applique vos
propres principes scientifiques (SP1–SP4 : hypothèse classée,
protocole reproductible, données tracées) :

**Hypothèse (à écrire avant de commencer)** : « En suivant la boucle
SCYForge (ingestion → APEX/FSRS → ARENA vocale verrouillée par le
gate de stabilité → Teach-Back → Proof of Skill) pendant 28 jours,
l'apprenant A1 atteint le niveau A2 oral mesurable par la grille du
pack. »

| Étape | Quand | Action | Preuve produite |
|---|---|---|---|
| **Baseline** | Jour 0 | Quiz module 11 + enregistrement oral de 2 min (se présenter, routine, roleplay restaurant) scorés à l'aveugle par la grille du pack | `preuve/baseline.md` + audio, committés Git |
| **Beachhead 28 j** | Jours 1–28 | Boucle quotidienne : APEX (10 cartes/jour issues des modules) · CHRONICLE oral 3 min/jour · **2 sessions ARENA vocales/semaine**, débloquées seulement si stabilité FSRS ≥ 3,0 · 1 Teach-Back STUDENT-AI/semaine | Transcripts ARENA + scores SMI hebdomadaires committés |
| **Preuve finale** | Jour 28 | Mêmes tâches que la baseline (quiz, même prompt oral, même scénario restaurant), scorées avec la même grille | `preuve/jour28.md` : comparaison avant/après, SMI 5 dimensions |
| **Verdict** | Jour 28 | Critères écrits **avant** le départ (ex. quiz ≥ 80 %, dimension *application* ≥ seuil du pack, intelligibilité validée) → hypothèse confirmée **ou** réfutée/ajustée, tracée au Decision Log | `preuve/verdict.md` |

Si le verdict est négatif, ce n'est pas un échec du protocole :
c'est exactement ce qui distingue une preuve d'une impression.
Dans votre vocabulaire SCYForge : l'énoncé passe de `hypothesis`
à `proven` ou est révisé — jamais laissé flou.

## 13.5 Ordre d'implémentation réaliste (vu l'état Sprint 0)

1. **Phase 0 — Markdown/Git, zéro code (dès maintenant)** : exécuter le
   protocole du §13.4 avec les modules 01–10 comme corpus ; utiliser
   vos simulateurs HTML existants
   (`minddoc/s00_design/scy_apex_revision_simulator.html`,
   `scy_arena_vocal_simulator.html`, `scy_brain_panel_simulator.html`)
   pour dérouler APEX/ARENA/BRAIN à la main.
2. **Phase 1 — Données du pack** : créer `packs/english/` dans le dépôt
   SCYForge (manifest, arbre CECR JSON généré depuis les modules,
   scénarios + rubric). Aucun code core touché.
3. **Phase 2 — Code** : crate `scy-apex-fsrs` (scheduler + SMI),
   agent ARENA dans `backend_ts` (Mastra) + voix LiveKit selon la spec
   s00, écrans React COSMOS/APEX.
4. **Phase 3 — Preuve instrumentée** : rejouer le protocole de 28 jours
   avec le logiciel réel ; verdict comparé à la Phase 0.

> **Note d'organisation** : ce dépôt-ci (`Learn_english-asset`) prépare
> le corpus, les données et le protocole. L'implémentation du pack et
> du code devra se faire dans le dépôt SCYForge lui-même (session
> ouverte sur ce dépôt), conformément à votre règle « le cœur ne
> contient aucun terme métier » : ici on fabrique la matière du pack,
> là-bas on la branche dans le moteur.
