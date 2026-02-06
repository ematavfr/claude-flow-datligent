# Référence API

Documentation complète des commandes CLI et outils MCP de Claude-Flow.

## CLI Commands

### Swarm

#### `swarm init`

Initialise un nouveau swarm.

```bash
npx claude-flow@alpha swarm init [options]
```

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `--topology` | string | mesh | Topologie: mesh, hierarchical, ring, star |
| `--max-agents` | number | 5 | Nombre maximum d'agents |
| `--v3-mode` | boolean | false | Activer le mode V3 |

**Exemple:**
```bash
npx claude-flow@alpha swarm init --topology mesh --max-agents 8
```

#### `swarm status`

Affiche le statut du swarm.

```bash
npx claude-flow@alpha swarm status [--swarm-id <id>]
```

#### `swarm stop`

Arrête un swarm.

```bash
npx claude-flow@alpha swarm stop --swarm-id <id>
```

---

### Agent

#### `agent spawn`

Crée un nouvel agent.

```bash
npx claude-flow@alpha agent spawn [options]
```

| Option | Type | Required | Description |
|--------|------|----------|-------------|
| `--type` | string | Yes | Type d'agent |
| `--name` | string | No | Nom personnalisé |

**Types disponibles:**
- `coordinator` - Orchestration
- `architect` - Conception système
- `coder` - Développement
- `tester` - Tests
- `reviewer` - Code review
- `researcher` - Recherche
- `analyst` - Analyse
- `optimizer` - Optimisation
- `security-architect` - Architecture sécurité
- `security-auditor` - Audit sécurité

**Exemple:**
```bash
npx claude-flow@alpha agent spawn --type coder --name "my-developer"
```

#### `agent list`

Liste tous les agents actifs.

```bash
npx claude-flow@alpha agent list [--filter <status>]
```

| Filter | Description |
|--------|-------------|
| `all` | Tous les agents |
| `active` | Agents actifs |
| `idle` | Agents inactifs |
| `busy` | Agents occupés |

#### `agent status`

Statut détaillé d'un agent.

```bash
npx claude-flow@alpha agent status <agent-id>
```

#### `agent metrics`

Métriques de performance des agents.

```bash
npx claude-flow@alpha agent metrics
```

---

### Task

#### `task create`

Crée une nouvelle tâche.

```bash
npx claude-flow@alpha task create [options]
```

| Option | Type | Required | Description |
|--------|------|----------|-------------|
| `--type` | string | Yes | Type de tâche |
| `--description` | string | Yes | Description |
| `--priority` | string | No | Priorité |

**Types de tâches:**
- `implementation` - Implémentation
- `bug-fix` - Correction de bug
- `refactoring` - Refactoring
- `testing` - Tests
- `documentation` - Documentation
- `research` - Recherche
- `review` - Review
- `optimization` - Optimisation
- `security` - Sécurité
- `custom` - Personnalisé

**Priorités:**
- `critical`
- `high`
- `normal`
- `low`

**Exemple:**
```bash
npx claude-flow@alpha task create \
  --type implementation \
  --description "Implémenter l'authentification JWT" \
  --priority high
```

#### `task list`

Liste les tâches.

```bash
npx claude-flow@alpha task list [--all]
```

#### `task status`

Statut d'une tâche.

```bash
npx claude-flow@alpha task status <task-id>
```

---

### Memory

#### `memory init`

Initialise la base de données mémoire.

```bash
npx claude-flow@alpha memory init
```

#### `memory store`

Stocke une valeur en mémoire.

```bash
npx claude-flow@alpha memory store [options]
```

| Option | Type | Required | Description |
|--------|------|----------|-------------|
| `--key` | string | Yes | Clé unique |
| `--value` | string | Yes | Valeur (JSON) |
| `--namespace` | string | No | Namespace |
| `--tags` | string | No | Tags séparés par virgule |
| `--ttl` | number | No | Time-to-live en secondes |

**Exemple:**
```bash
npx claude-flow@alpha memory store \
  --namespace "project/data" \
  --key "config" \
  --value '{"version": "1.0.0"}' \
  --tags "config,metadata"
```

#### `memory retrieve`

Récupère une valeur par clé.

```bash
npx claude-flow@alpha memory retrieve --key <key>
```

#### `memory search`

Recherche sémantique.

```bash
npx claude-flow@alpha memory search --query "<query>" [--limit <n>]
```

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `--query` | string | - | Requête de recherche |
| `--limit` | number | 5 | Nombre de résultats |

**Exemple:**
```bash
npx claude-flow@alpha memory search --query "performance optimization" --limit 10
```

#### `memory stats`

Statistiques de la mémoire.

```bash
npx claude-flow@alpha memory stats
```

#### `memory delete`

Supprime une entrée.

```bash
npx claude-flow@alpha memory delete --key <key>
```

---

### Hooks

#### `hooks route`

Route une tâche vers l'agent optimal.

```bash
npx claude-flow@alpha hooks route --task "<description>"
```

**Exemple:**
```bash
npx claude-flow@alpha hooks route --task "Analyser les performances de l'API"
```

**Sortie:**
```
Primary Recommendation:
  Agent: architect
  Confidence: 85.0%
  Reason: Task contains keywords matching architect specialization
```

---

### Neural

#### `neural status`

Statut du système neural.

```bash
npx claude-flow@alpha neural status
```

#### `neural train`

Entraîne les patterns.

```bash
npx claude-flow@alpha neural train --pattern <pattern>
```

---

### Performance

#### `performance benchmark`

Exécute des benchmarks.

```bash
npx claude-flow@alpha performance benchmark [--iterations <n>]
```

---

### Diagnostics

#### `doctor`

Diagnostics système.

```bash
npx claude-flow@alpha doctor [--fix]
```

---

## MCP Tools

### Swarm Tools

#### `swarm_init`

```json
{
  "tool": "mcp__claude-flow__swarm_init",
  "parameters": {
    "topology": "mesh",
    "maxAgents": 8
  }
}
```

#### `swarm_status`

```json
{
  "tool": "mcp__claude-flow__swarm_status",
  "parameters": {
    "swarmId": "swarm-xxx"
  }
}
```

### Agent Tools

#### `agent_spawn`

```json
{
  "tool": "mcp__ruv-swarm__agent_spawn",
  "parameters": {
    "type": "coder",
    "name": "my-agent",
    "capabilities": ["typescript", "testing"]
  }
}
```

#### `agent_list`

```json
{
  "tool": "mcp__ruv-swarm__agent_list",
  "parameters": {
    "filter": "all"
  }
}
```

### Task Tools

#### `task_orchestrate`

```json
{
  "tool": "mcp__ruv-swarm__task_orchestrate",
  "parameters": {
    "task": "Description de la tâche",
    "strategy": "adaptive",
    "maxAgents": 4,
    "priority": "high"
  }
}
```

| Strategy | Description |
|----------|-------------|
| `parallel` | Exécution parallèle |
| `sequential` | Exécution séquentielle |
| `adaptive` | Sélection automatique |

#### `task_status`

```json
{
  "tool": "mcp__ruv-swarm__task_status",
  "parameters": {
    "taskId": "task-xxx",
    "detailed": true
  }
}
```

#### `task_results`

```json
{
  "tool": "mcp__ruv-swarm__task_results",
  "parameters": {
    "taskId": "task-xxx",
    "format": "detailed"
  }
}
```

### Memory Tools

#### `memory_store`

```json
{
  "tool": "mcp__claude-flow__memory_store",
  "parameters": {
    "key": "data/key",
    "value": {"data": "value"},
    "namespace": "project",
    "tags": ["tag1", "tag2"]
  }
}
```

#### `memory_search`

```json
{
  "tool": "mcp__claude-flow__memory_search",
  "parameters": {
    "query": "semantic search query",
    "limit": 5
  }
}
```

#### `memory_retrieve`

```json
{
  "tool": "mcp__claude-flow__memory_retrieve",
  "parameters": {
    "key": "data/key"
  }
}
```

---

## Codes de Retour

| Code | Description |
|------|-------------|
| 0 | Succès |
| 1 | Erreur générale |
| 2 | Arguments invalides |
| 3 | Ressource non trouvée |
| 4 | Timeout |
| 5 | Erreur de connexion |

## Variables d'Environnement

| Variable | Description | Default |
|----------|-------------|---------|
| `CLAUDE_FLOW_CONFIG` | Chemin config | `.claude-flow/config.yaml` |
| `CLAUDE_FLOW_LOG_LEVEL` | Niveau de log | `info` |
| `CLAUDE_FLOW_MEMORY_PATH` | Chemin mémoire | `.swarm/memory.db` |
