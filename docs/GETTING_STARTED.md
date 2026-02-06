# Guide de Démarrage

Ce guide vous accompagne dans la prise en main de Claude-Flow Datligent.

## Prérequis

### Système

- **OS** : macOS, Linux, Windows (WSL2 recommandé)
- **Node.js** : >= 20.0.0
- **npm** : >= 9.0.0
- **Espace disque** : 500 MB minimum

### Vérification

```bash
node --version   # v20.x.x ou supérieur
npm --version    # 9.x.x ou supérieur
```

## Installation

### Étape 1 : Cloner le Projet

```bash
git clone <repository-url>
cd claude-flow-datligent
```

### Étape 2 : Initialiser Claude-Flow

```bash
npx claude-flow@alpha init
```

Cette commande crée :
- `.claude/` - Configuration Claude Code (99 agents, 29 skills)
- `.claude-flow/` - Runtime et configuration
- `.mcp.json` - Configuration du serveur MCP
- `CLAUDE.md` - Instructions pour Claude

### Étape 3 : Initialiser la Mémoire

```bash
npx claude-flow@alpha memory init
```

Crée la base de données vectorielle dans `.swarm/`.

### Étape 4 : Vérifier l'Installation

```bash
npx claude-flow@alpha doctor
```

Résultat attendu :
```
✓ Node.js Version: v22.x.x
✓ npm Version: v11.x.x
✓ Memory Database: .swarm/memory.db
✓ MCP Servers: 1 servers configured
```

## Premier Swarm

### Lancer le Swarm

```bash
# Initialiser avec topologie mesh
npx claude-flow@alpha swarm init --topology mesh --max-agents 8
```

### Spawner des Agents

```bash
# Agent coordinateur (leader)
npx claude-flow@alpha agent spawn --type coordinator --name "leader"

# Agent développeur
npx claude-flow@alpha agent spawn --type coder --name "developer"

# Agent testeur
npx claude-flow@alpha agent spawn --type tester --name "qa"

# Agent reviewer
npx claude-flow@alpha agent spawn --type reviewer --name "reviewer"
```

### Vérifier le Statut

```bash
# Liste des agents
npx claude-flow@alpha agent list

# Statut du swarm
npx claude-flow@alpha swarm status
```

## Première Tâche

### Créer une Tâche

```bash
npx claude-flow@alpha task create \
  --type implementation \
  --description "Créer une fonction de validation d'email" \
  --priority high
```

### Router Intelligemment

```bash
npx claude-flow@alpha hooks route --task "Créer une fonction de validation d'email"
```

Résultat :
```
Primary Recommendation:
  Agent: coder
  Confidence: 88.0%
  Reason: Task contains keywords matching coder specialization
```

### Lister les Tâches

```bash
npx claude-flow@alpha task list
```

## Utiliser la Mémoire

### Stocker des Données

```bash
# Stocker des requirements
npx claude-flow@alpha memory store \
  --namespace "project/config" \
  --key "requirements" \
  --value '{"features": ["auth", "api", "dashboard"]}' \
  --tags "requirements,planning"
```

### Rechercher (Sémantique)

```bash
npx claude-flow@alpha memory search --query "authentication features"
```

### Récupérer par Clé

```bash
npx claude-flow@alpha memory retrieve --key "project/config/requirements"
```

### Statistiques

```bash
npx claude-flow@alpha memory stats
```

## Intégration Claude Code

### Ajouter le Serveur MCP

```bash
claude mcp add claude-flow -- npx claude-flow@alpha mcp start
```

### Utiliser les Outils MCP

Une fois configuré, les outils suivants sont disponibles dans Claude Code :

| Outil | Description |
|-------|-------------|
| `swarm_init` | Initialiser un swarm |
| `agent_spawn` | Créer un agent |
| `task_orchestrate` | Orchestrer une tâche |
| `memory_store` | Stocker en mémoire |
| `memory_search` | Recherche sémantique |

### Exemple dans Claude Code

```
Utilisateur: Crée un swarm et assigne une tâche d'analyse de code

Claude: [Utilise mcp__claude-flow__swarm_init]
        [Utilise mcp__claude-flow__agent_spawn]
        [Utilise mcp__claude-flow__task_orchestrate]
```

## Commandes Utiles

### Gestion du Swarm

```bash
# Initialiser
npx claude-flow@alpha swarm init --topology mesh

# Statut
npx claude-flow@alpha swarm status

# Arrêter
npx claude-flow@alpha swarm stop --swarm-id <id>
```

### Gestion des Agents

```bash
# Lister
npx claude-flow@alpha agent list

# Spawner
npx claude-flow@alpha agent spawn --type <type> --name <name>

# Métriques
npx claude-flow@alpha agent metrics
```

### Gestion des Tâches

```bash
# Créer
npx claude-flow@alpha task create --type <type> --description "<desc>"

# Lister
npx claude-flow@alpha task list

# Statut
npx claude-flow@alpha task status <task-id>
```

### Mémoire

```bash
# Stocker
npx claude-flow@alpha memory store --key <key> --value '<json>'

# Rechercher
npx claude-flow@alpha memory search --query "<query>"

# Stats
npx claude-flow@alpha memory stats
```

### Diagnostics

```bash
# Santé système
npx claude-flow@alpha doctor

# Performance
npx claude-flow@alpha performance benchmark

# Statut neural
npx claude-flow@alpha neural status
```

## Dépannage

### Le swarm ne démarre pas

```bash
# Vérifier les prérequis
npx claude-flow@alpha doctor

# Réinitialiser
npx claude-flow@alpha swarm stop
npx claude-flow@alpha swarm init --topology mesh
```

### Erreur de mémoire

```bash
# Réinitialiser la base
rm -rf .swarm/memory.db
npx claude-flow@alpha memory init
```

### MCP non connecté

```bash
# Vérifier la configuration
cat .mcp.json

# Redémarrer le serveur
npx claude-flow@alpha mcp restart
```

## Prochaines Étapes

1. **Explorer les workflows** : Voir [WORKFLOWS.md](WORKFLOWS.md)
2. **Comprendre l'architecture** : Voir [ARCHITECTURE.md](ARCHITECTURE.md)
3. **Référence API** : Voir [API_REFERENCE.md](API_REFERENCE.md)
