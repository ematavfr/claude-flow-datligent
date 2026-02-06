# Claude-Flow Datligent

**Plateforme d'orchestration multi-agents IA pour le développement logiciel intelligent**

## Présentation

Claude-Flow Datligent est une implémentation de [Claude-Flow](https://github.com/ruvnet/claude-flow), une plateforme d'orchestration d'agents IA qui permet de coordonner plusieurs agents spécialisés pour accomplir des tâches complexes de développement logiciel.

### Pourquoi ce projet ?

Le développement logiciel moderne nécessite de plus en plus d'automatisation intelligente. Plutôt que de s'appuyer sur un seul modèle IA généraliste, Claude-Flow permet de :

- **Spécialiser** : Chaque agent a un rôle précis (coder, tester, reviewer, etc.)
- **Coordonner** : Les agents communiquent et collaborent via un swarm
- **Mémoriser** : Une mémoire partagée vectorielle permet le partage de contexte
- **Apprendre** : Le système améliore ses performances au fil du temps

## Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                         SWARM (Mesh)                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────────┐     ┌─────────────┐     ┌─────────────┐       │
│  │ Coordinator │◄───►│  Architect  │◄───►│    Coder    │       │
│  └──────┬──────┘     └──────┬──────┘     └──────┬──────┘       │
│         │                   │                   │               │
│         └───────────────────┼───────────────────┘               │
│                             │                                   │
│  ┌─────────────┐     ┌──────▼──────┐     ┌─────────────┐       │
│  │   Tester    │◄───►│  Reviewer   │◄───►│ Researcher  │       │
│  └─────────────┘     └─────────────┘     └─────────────┘       │
│                                                                 │
├─────────────────────────────────────────────────────────────────┤
│                    MÉMOIRE PARTAGÉE (HNSW)                      │
│         Recherche sémantique vectorielle 150x-12,500x           │
└─────────────────────────────────────────────────────────────────┘
```

## Fonctionnalités Principales

### Orchestration Multi-Agents

| Fonctionnalité | Description |
|----------------|-------------|
| **Topologies** | Mesh, Hierarchical, Ring, Star, Adaptive |
| **Agents** | 15+ types spécialisés (coder, tester, architect, etc.) |
| **Consensus** | Raft, Byzantine, Gossip, CRDT, Quorum |
| **Routing** | Intelligent par keywords et sémantique |

### Mémoire Vectorielle

- **HNSW Index** : Recherche sémantique ultra-rapide
- **Embeddings 128-dim** : Représentation vectorielle des données
- **Namespaces** : Organisation hiérarchique des données
- **Persistance** : Données conservées entre sessions

### Intégration Claude Code

- **99 agents** pré-configurés
- **29 skills** disponibles
- **10 commandes** personnalisées
- **Serveur MCP** pour l'intégration native

## Installation

### Prérequis

- Node.js >= 20.0.0
- npm >= 9.0.0
- Claude Code CLI (optionnel)

### Démarrage Rapide

```bash
# Cloner le projet
git clone <repository-url>
cd claude-flow-datligent

# Initialiser Claude-Flow
npx claude-flow@alpha init

# Initialiser la mémoire
npx claude-flow@alpha memory init

# Lancer un swarm
npx claude-flow@alpha swarm init --topology mesh --max-agents 8

# Spawner des agents
npx claude-flow@alpha agent spawn --type coordinator --name "leader"
npx claude-flow@alpha agent spawn --type coder --name "dev"
npx claude-flow@alpha agent spawn --type tester --name "qa"
```

## Utilisation

### Commandes Essentielles

```bash
# Gestion du Swarm
npx claude-flow@alpha swarm init --topology mesh
npx claude-flow@alpha swarm status
npx claude-flow@alpha agent list

# Gestion des Tâches
npx claude-flow@alpha task create --type implementation --description "Ma tâche"
npx claude-flow@alpha task list
npx claude-flow@alpha hooks route --task "Description de la tâche"

# Mémoire
npx claude-flow@alpha memory store --key "data/key" --value '{"data": "value"}'
npx claude-flow@alpha memory search --query "recherche sémantique"
npx claude-flow@alpha memory stats

# Diagnostics
npx claude-flow@alpha doctor
npx claude-flow@alpha performance benchmark
```

### Intégration MCP avec Claude Code

```bash
# Ajouter le serveur MCP
claude mcp add claude-flow -- npx claude-flow@alpha mcp start

# Les outils MCP sont alors disponibles directement dans Claude Code
```

## Structure du Projet

```
claude-flow-datligent/
├── .claude/                    # Configuration Claude Code
│   ├── agents/                 # 99 agents pré-configurés
│   ├── commands/               # Commandes personnalisées
│   ├── skills/                 # 29 skills
│   └── settings.json           # Paramètres
├── .claude-flow/               # Runtime V3
│   ├── config.yaml             # Configuration
│   ├── data/                   # Données runtime
│   ├── logs/                   # Logs
│   └── sessions/               # Sessions persistantes
├── .swarm/                     # Données du swarm
│   ├── memory.db               # Base mémoire SQLite
│   ├── hnsw.index              # Index vectoriel HNSW
│   └── state.json              # État du swarm
├── docs/                       # Documentation
├── .mcp.json                   # Configuration MCP
├── CLAUDE.md                   # Instructions pour Claude
└── README.md                   # Ce fichier
```

## Cas d'Usage

### 1. Analyse et Optimisation de Code

```bash
# Router la tâche vers l'agent optimal
npx claude-flow@alpha hooks route --task "Analyser les performances de l'API"

# Résultat: architect (85% confidence)
```

### 2. Développement TDD

```bash
# Créer les tâches
npx claude-flow@alpha task create --type testing --description "Tests unitaires"
npx claude-flow@alpha task create --type implementation --description "Implémenter feature"
```

### 3. Code Review Multi-Agents

```bash
# Spawner une équipe de review
npx claude-flow@alpha agent spawn --type reviewer --name "security-reviewer"
npx claude-flow@alpha agent spawn --type reviewer --name "perf-reviewer"
```

## Comparaison avec Docker cagent

| Aspect | Claude-Flow | Docker cagent |
|--------|-------------|---------------|
| **Topologies** | 5 (mesh, hierarchical, etc.) | 1 (hierarchical) |
| **Agents pré-configurés** | 99 | Manuel |
| **Mémoire** | HNSW vectorielle | Basique |
| **Consensus** | 5 algorithmes | Aucun |
| **Apprentissage** | SONA + EWC++ | Non |
| **Distribution** | npm | OCI/Docker Hub |

## Performance

| Métrique | Valeur |
|----------|--------|
| SWE-Bench | 84.8% |
| Réduction tokens | 32.3% |
| Speedup parallèle | 2.8-4.4x |
| Recherche HNSW | 150x-12,500x plus rapide |

## Documentation

- [Architecture Technique](docs/ARCHITECTURE.md)
- [Guide de Démarrage](docs/GETTING_STARTED.md)
- [Workflows Multi-Agents](docs/WORKFLOWS.md)
- [Référence API](docs/API_REFERENCE.md)

## Ressources

- **Claude-Flow** : https://github.com/ruvnet/claude-flow
- **Documentation** : https://github.com/ruvnet/claude-flow/wiki
- **Issues** : https://github.com/ruvnet/claude-flow/issues

## Licence

MIT License - Voir le fichier LICENSE pour plus de détails.
