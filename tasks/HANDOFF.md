# HANDOFF — ATLAS_Insight (reprise de session)

> **Lire en premier, en entier.** Ce fichier remplace `tasks/HANDOFF_OPENCODE.md`
> (historique : ses tâches A/B/C sont faites, et sa consigne « reverter Alembic » est
> **périmée**, ne pas l'appliquer).
> État au **2026-12-05**, `origin/master` = **`a351e84`**.
> Source de vérité produit : `docs/SPEC.md`. Décisions : `.claude/project-memory.md`.
> Bugs et règles apprises : `.claude/lessons.md`.

---

## 0. Rituel d'ouverture (avant toute ligne de code)

1. `git fetch && git log --oneline -3 origin/master` → doit montrer `a351e84` ou plus récent.
2. Le checkout principal `E:\GitKraken\ATLAS_Insight` a un `master` **local en retard**
   (`8a75dfd`, 11 commits derrière) : `git pull` dedans avant d'y lancer quoi que ce soit.
3. En worktree : partir de `origin/master`, branche `feat/<module>`
   (`git switch -c feat/<module> origin/master`). Jamais de commit direct sur `master`.
4. Lire ce fichier → `tasks/todo.md` → `.claude/lessons.md` (au moins les entrées 2026-09).
5. Backend vert **avant** de commencer (commande §3). Rouge → stop, le signaler.

---

## 1. Où en est le projet

| Phase | État | Repère |
|---|---|---|
| 0, 1a, 1b, 1c, UX | ✅ | juin 2026 |
| Dettes techniques (Alembic, SSRF sitemap) | ✅ | PR #1 |
| 2.1 Export PDF (fpdf2) | ✅ | PR #3 `efb8840` |
| 2.2 Export Word (python-docx) | ✅ | PR #4 `603c67f` |
| 2.3 Vue Archives | ✅ | PR #2 `ee6af4b` |
| 2.4 Archivage par lot | ✅ | PR #5 `a351e84` |
| **2.5 Migration M365 / Entra ID** | 📅 non commencée | seul item restant de la Phase 2 |
| M3 Production | date **TBD** | dépend de 2.5 |

Tests sur `a351e84` : **backend 389** (vérifié 2026-12-05), **front 125** (au merge de
PR #5), `tsc --noEmit` vert, `ruff` propre sauf 24 `E501` connus.

Aucune PR ouverte. Les branches distantes `feat/archives-view`, `feat/export-pdf`,
`feat/export-word`, `feat/batch-archive`, `claude/project-progress-check-a511ef` sont
mergées et peuvent être supprimées (**ne pas le faire sans accord de Paul**).

**Délai de mise en prod :** aucun document client dans le repo ni dans les dossiers
habituels (recherche faite le 2026-10-07). Le seul repère est `ROADMAP.md` : M3 = TBD.
Si Paul fournit le document envoyé au client, comparer le délai annoncé à cet état.

---

## 2. Ce qui reste — par priorité

### 2.5 Entra ID — **NE PAS CODER sans cadrage**
Remplace toute l'authentification (argon2 + JWT httpOnly → OAuth/OIDC Microsoft).
Touche le modèle `User`, `app/core/security.py`, le bootstrap admin, tous les tests d'auth.
Questions à poser à Paul **avant** la spec (`specs/entra-id.md`) :
1. Quel tenant (Mairie de Paris) ? Qui crée l'app registration, qui fournit client ID / secret ?
2. Que deviennent les comptes locaux existants : liés par e-mail, supprimés, conservés en secours ?
3. Bascule franche ou double authentification pendant une transition ?
4. Les rôles admin/user viennent-ils de groupes Entra ou restent-ils gérés dans l'app ?
5. Le poste cible a-t-il accès à `login.microsoftonline.com` (proxy Mairie) ?

### Items de fond (indépendants de 2.5)
- **Provider de veille réel** : `scraper_strategy` défaut = `stub`. Le plus utile : c'est lui
  qui exercera vraiment le durcissement scraper et l'allowlist SSRF.
- **24 `E501`** dans 12 fichiers non liés : pur formatage, passe dédiée, à part.
- **Restauration par lot** depuis Archives : symétrique de 2.4, hors périmètre tant que
  Paul n'a pas confirmé le besoin.
- `specs/archives-view.md` jamais écrite (2.3 livrée sans) : à rédiger seulement si Paul le veut.
- Script de reset de mot de passe admin : écrit en session (saisie `getpass`), **resté dans
  un scratchpad effacé, non commité**. Si on le recrée dans `backend/scripts/`, aligner son
  horodatage `audit_logs` sur le format naïf du reste de la table.

### Vérifications manuelles que Paul doit encore faire
- Ouvrir un PDF exporté (mise en page, accents, apostrophes courbes).
- Ouvrir un `.docx` exporté dans Word.
- Parcours 2.4 : cocher des cours → confirmer → vérifier qu'ils sont dans Archives.

---

## 3. Environnement et commandes

- Interpréteur : **`python`**, jamais `python3`. Scripts verbeux : `PYTHONUTF8=1`.
- Tout ce qui s'installe va sur **E:** (venv projet, npm prefix déjà sur E:). Jamais C:.
- Venv : `E:\GitKraken\ATLAS_Insight\backend\.venv`, installé en `pip install -e`
  **sur le repo principal**.

```bash
# Tests backend depuis un worktree (PYTHONPATH obligatoire, sinon c'est le code du repo principal qui tourne)
cd backend && PYTHONPATH="$PWD" PYTHONUTF8=1 "E:/GitKraken/ATLAS_Insight/backend/.venv/Scripts/python.exe" -m pytest -q -p no:cacheprovider

# Front (le worktree n'a pas de node_modules : npm install d'abord)
cd frontend && cmd /c "npx vitest run"
cd frontend && cmd /c "npm run typecheck"

# Lint (JAMAIS --fix sur un fichier qui contient des requêtes SQLAlchemy, cf. G4)
cd backend && python -m ruff check app tests

# Serveurs
cd backend && python -m uvicorn app.main:app --host 127.0.0.1 --port 8000
cd frontend && cmd /c "npm run dev"      # port 5173, ou preview_start via .claude/launch.json

# Migrations (le démarrage de l'app les applique déjà tout seul)
cd backend && python -m alembic upgrade head
cd backend && python -m alembic revision --autogenerate -m "<quoi>"
```

**Base réelle** : `E:\GitKraken\ATLAS_Insight\backend\data\atlas.db`. Celle d'un worktree est
**vide** (0 user, 0 cours) → un login échoue sans que ce soit les identifiants. Lancer le
backend avec `DATABASE_URL=sqlite+aiosqlite:///E:/GitKraken/ATLAS_Insight/backend/data/atlas.db`.
**Sauvegarder avant** (dernière copie : `atlas.db.bak-20260905-131636`).

**Connexion à l'app** : compte admin local de Paul. Identifiants volontairement absents de ce
fichier. Mot de passe oublié → script de reset en `getpass` (Paul saisit lui-même).

---

## 4. Boucle de travail (chaque sous-tâche)

1. **Comprendre** : lire le code touché de bout en bout ; grep tous les appelants avant de
   modifier une fonction partagée. Doute de périmètre ou de design → demander (3 questions max).
2. **Spec** dans `specs/<feature>.md` avant le code (contexte, contrats, tests attendus).
3. **Tests d'abord**, puis le minimum qui passe. Type hints partout (Python + TS strict).
4. **Vérifier** : pytest + vitest + tsc + ruff, puis **run réel** si front+back (G8).
5. **`/review`** (5 axes : correctness, readability, architecture, security, performance ;
   Critical / Important / Suggestion) → **corriger tout ce qui remonte**, pas seulement le lister.
6. **Docs** : 1 entrée `lessons.md` par problème (`## AAAA-MM-JJ — Titre` puis
   `### Contexte / Problème / Cause / Solution / Règle`) + `project-memory.md` si décision
   d'archi + `ROADMAP.md` + `todo.md`.
7. `/build-graph` (code-review-graph installé).
8. Commit + push de la branche, PR vers `master` (corps : résumé, décision structurante,
   corrections de revue en tableau, vérifications, ce qui n'est **pas** vérifié, check-list).
9. **Pas de merge par Claude** tant que Paul ne dit pas « merge la PR ». Une PR par sous-tâche.
   PR empilée : `gh pr edit <n> --base master` avant de merger (GitHub ne la reroute que si
   la branche de base est supprimée).

Commits : Conventional Commits, sujet ≤ 50 caractères, style caveman, finir par la ligne
`Co-Authored-By:` donnée par le harness de la session.

---

## 5. Garde-fous — erreurs déjà commises, à ne pas reproduire

**Hérités (détail dans `HANDOFF_OPENCODE.md` §1) :**
- **G1** parenthéser `and`/`or` mélangés.
- **G2** datetime toujours aware UTC (`datetime.now(UTC)`, helper `_as_utc`). La ligne
  « datetime.now() sans timezone pour SQLite » de `project-memory.md` (Phase 1c) est obsolète.
- **G3** upsert : discriminant explicite (`creation_key`), sinon tout s'écrase en une ligne.
- **G4** `ruff --fix` E712 interdit sur SQLAlchemy : `col == False` → `col.is_(False)` à la main.
- **G5** forward-refs SQLAlchemy : `if TYPE_CHECKING:`, pas de `# noqa` aveugle.
- **G6** feature backend = exposée dans l'UI dans le même lot.
- **G7** toute logique métier = test dédié avant merge.
- **G8** tests verts ≠ ça marche : lancer les serveurs et faire le parcours.
- **G9** pas de syntaxe PowerShell dans Bash.
- **G10** pas de dérive de périmètre, pas d'abstraction « pour plus tard ».

**Appris depuis septembre :**
- **G11 Alembic = source de vérité du schéma.** `init_db()` n'appelle plus `create_all` ;
  il applique les migrations (et adopte une base pré-Alembic). Changement de schéma =
  nouvelle migration autogénérée, jamais d'`ALTER` manuel. `render_as_batch=True` (SQLite).
- **G12 Preuve sur copie de la base réelle** pour tout correctif de schéma ou d'infra :
  copier `atlas.db` dans le scratchpad, pointer `DATABASE_URL`, comparer les lignes avant/après.
- **G13 Worktree** : `PYTHONPATH` sur le backend du worktree (venv `-e` vers le repo
  principal) et `DATABASE_URL` vers la vraie base. `check_startup.py` et les scripts lancés
  depuis le worktree tombent dans le même piège.
- **G14 Contenu distant = non fiable.** Toute URL moissonnée (sitemap, page) passe par
  `validate_external_url` + `is_same_site` (`app/core/url_safety.py`).
- **G15 Un GET ne modifie pas l'état métier** (les exports tracent un AuditLog mais ne
  passent pas la proposition en `exported`).
- **G16 Action de masse = liste explicite d'IDs, jamais un filtre.** Borne dure, doublons
  refusés, réponse ventilée, un AuditLog par élément avec le même nom d'action qu'à l'unité.
- **G17 Compteur issu d'une liste API** : vérifier le `limit` par défaut de l'endpoint ;
  à ras du plafond, afficher « limité à N » plutôt qu'un faux total.
- **G18 Mesurer avant d'optimiser**, et écrire le chiffre mesuré (pas une estimation) en commentaire.
- **G19 Un filtre de caractères se vérifie en l'exécutant** sur les cas limites
  (`_to_latin1("A\x00B")`), pas en le relisant. Latin-1 contient les caractères de contrôle.
- **G20 Export multi-format** : séparer *quoi afficher* (`build_proposal_content`) de
  *comment* ; ne pas transporter les contraintes d'une lib vers l'autre.
- **G21 Front** : ne jamais révoquer une object URL dans le même tick que le `click()`
  (`setTimeout(..., 0)`). `ApiError` prend `(status, message)`.
- **G22 Tests backend** : si la requête testée peut échouer (403), créer les données avec
  `commit()`, pas `flush()` — le rollback de `get_db` les annulerait.
- **G23 Rendu progressif** au-delà de 100 lignes (postes Mairie peu puissants).

---

## 6. Règles de sécurité et d'outillage (non négociables)

- Claude **ne saisit jamais de mot de passe**, même pour un compte de dev documenté, même
  sur demande. Une vérification qui exige une connexion est **déléguée à Paul** avec les
  clics précis, puis confirmée par la base, pas par la parole.
- Un refus du système de permissions ne se contourne pas par un autre outil (navigateur, script).
- Hook `garde-patch.py` : pas de heredoc qui écrit un fichier ni de `sed -i`/`perl -i` en
  Bash → utiliser Write/Edit.
- Pile `git stash` partagée entre worktrees : jamais de `git stash` / `git stash pop` nus.
- Serveur relancé en tâche de fond : arrêter l'ancienne tâche d'abord (port encore tenu → exit 1).
- Destructif : soft-delete / archivage côté serveur, confirmation + AuditLog, admin uniquement.
- Pas de secret, `.env` ou `SECRET_KEY` par défaut commité.
- RGPD : données d'agents de la Mairie → aucun outil qui envoie le DOM ou la base à un
  service externe sans accord explicite.

---

## 7. Conventions du projet

- UI en **français**, code et identifiants en **anglais**.
- Stack : FastAPI + SQLAlchemy 2.0 async + Pydantic v2 + Alembic ; React 18 + Vite 6 + TS
  strict + Tailwind + shadcn/ui + Recharts. Pas d'Electron, bundle minimal.
- API préfixe `/api/v1`, `response_model` obligatoire sur tout endpoint consommé par le front.
- Design : `ui-ux-pro-max` → `emil-design-eng` si animation → `impeccable audit` puis
  `polish` avant livraison de toute page.
- Communication avec Paul : français, mode caveman (concis, technique, sans remplissage) ;
  en fin de tâche dire ce qui est fait **et vérifié**, et ce qui ne l'est pas.
- Modes actifs : caveman (prose) + ponytail (plus petit diff compris, pas d'ajout spéculatif).
- Modèle : session sur Sonnet par défaut ; Opus à la demande (`/opus <tâche>`) pour la
  sécurité, la revue ou l'architecture — **2.5 Entra ID en relève**.

---

## 8. Message de reprise à coller dans la nouvelle session

```
Projet ATLAS_Insight. Lis tasks/HANDOFF.md en entier, puis tasks/todo.md et les entrées
2026-09 de .claude/lessons.md. Fais le rituel d'ouverture (§0) et confirme-moi l'état :
commit de master, tests backend, ce qui reste. N'écris aucun code avant que je dise quoi faire.
```
