# AGENTS.md — Reperes

## Agent skills

### Issue tracker

Fichiers markdown locaux sous `.scratch/`, même si ce dépôt a un remote GitHub (`pirosmusic/reperes`) — suivi solo, pas via GitHub Issues. Voir `docs/agents/issue-tracker.md`.

### Triage labels

Labels canoniques par défaut (`needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`). Voir `docs/agents/triage-labels.md`.

### Domain docs

Contexte unique (`CONTEXT.md` + `docs/adr/` à la racine, créés à la demande). Voir `docs/agents/domain.md`.

## graphify

Graphe à `.graphify/graph.json`. Pour une question de code/architecture : `graphify query
"<question>"` d'abord (plus petit que `GRAPH_REPORT.md` ou un grep brut). Détail complet des
commandes et cas limites : `.Codex/skills/graphify/SKILL.md`.

## Modèles via l'API Anthropic

Tout appel payant à l'API Anthropic depuis ce dépôt (Engram/graphify en mode `direct`, script,
Worker…) utilise **`claude-haiku-5-5`** par défaut ; un modèle plus coûteux seulement sur demande
explicite de Fabien. Pour Engram, ne jamais lancer `--backend anthropic` /
`--description-backend anthropic` sans `--model claude-haiku-5-5` / `--description-model
claude-haiku-5-5` (sinon Engram prend claude-sonnet-4-6, trente fois plus cher), ou passer par
`node "%USERPROFILE%\.claude\skills\engram-haiku\engram-haiku.mjs" <commande> .`, qui impose
Haiku et lit la clé dans `D:\Claude\Projects\.secrets\anthropic\API_KEY.txt` (hors dépôt).
