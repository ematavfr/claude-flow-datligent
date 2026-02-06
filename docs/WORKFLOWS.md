# Workflows Multi-Agents

Ce document décrit les workflows typiques avec Claude-Flow Datligent.

## Workflow 1 : Développement de Feature

### Objectif

Développer une nouvelle fonctionnalité avec une équipe d'agents spécialisés.

### Configuration

```bash
# Initialiser le swarm
npx claude-flow@alpha swarm init --topology hierarchical --max-agents 6

# Spawner l'équipe
npx claude-flow@alpha agent spawn --type coordinator --name "lead"
npx claude-flow@alpha agent spawn --type architect --name "architect"
npx claude-flow@alpha agent spawn --type coder --name "developer"
npx claude-flow@alpha agent spawn --type tester --name "qa"
npx claude-flow@alpha agent spawn --type reviewer --name "reviewer"
```

### Flux

```
┌─────────────────────────────────────────────────────────────────┐
│                    FEATURE DEVELOPMENT                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌──────────┐                                                   │
│  │ 1. SPEC  │  Architect analyse les requirements               │
│  └────┬─────┘                                                   │
│       │                                                         │
│       ▼                                                         │
│  ┌──────────┐                                                   │
│  │ 2. DESIGN│  Architect conçoit l'architecture                 │
│  └────┬─────┘                                                   │
│       │                                                         │
│       ▼                                                         │
│  ┌──────────┐                                                   │
│  │ 3. CODE  │  Developer implémente                             │
│  └────┬─────┘                                                   │
│       │                                                         │
│       ▼                                                         │
│  ┌──────────┐                                                   │
│  │ 4. TEST  │  QA écrit et exécute les tests                    │
│  └────┬─────┘                                                   │
│       │                                                         │
│       ▼                                                         │
│  ┌──────────┐                                                   │
│  │ 5. REVIEW│  Reviewer valide le code                          │
│  └──────────┘                                                   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Commandes

```bash
# Phase 1: Spécification
npx claude-flow@alpha task create \
  --type research \
  --description "Analyser les requirements pour la feature d'authentification" \
  --priority high

# Phase 2: Design
npx claude-flow@alpha task create \
  --type research \
  --description "Concevoir l'architecture du module auth" \
  --priority high

# Phase 3: Implémentation
npx claude-flow@alpha task create \
  --type implementation \
  --description "Implémenter le module d'authentification JWT" \
  --priority high

# Phase 4: Tests
npx claude-flow@alpha task create \
  --type testing \
  --description "Écrire les tests unitaires et d'intégration" \
  --priority normal

# Phase 5: Review
npx claude-flow@alpha task create \
  --type review \
  --description "Code review du module auth" \
  --priority normal
```

## Workflow 2 : Analyse de Performance

### Objectif

Identifier et résoudre les problèmes de performance.

### Configuration

```bash
npx claude-flow@alpha swarm init --topology mesh --max-agents 4

npx claude-flow@alpha agent spawn --type analyst --name "perf-analyst"
npx claude-flow@alpha agent spawn --type coder --name "optimizer"
npx claude-flow@alpha agent spawn --type tester --name "benchmark"
```

### Mémoire Partagée

```bash
# Stocker les métriques actuelles
npx claude-flow@alpha memory store \
  --namespace "perf/baseline" \
  --key "metrics" \
  --value '{
    "endpoints": {
      "/api/users": {"p95": "450ms", "p99": "1200ms"},
      "/api/products": {"p95": "2500ms", "p99": "5000ms"}
    },
    "target": {"p95": "100ms", "p99": "500ms"}
  }' \
  --tags "performance,baseline"

# Stocker les résultats d'analyse
npx claude-flow@alpha memory store \
  --namespace "perf/analysis" \
  --key "bottlenecks" \
  --value '{
    "issues": [
      {"endpoint": "/api/products", "cause": "N+1 queries", "severity": "high"},
      {"endpoint": "/api/users", "cause": "missing index", "severity": "medium"}
    ]
  }' \
  --tags "performance,analysis"
```

### Recherche Sémantique

```bash
# Trouver les problèmes de performance
npx claude-flow@alpha memory search --query "slow endpoint bottleneck"

# Trouver les solutions de caching
npx claude-flow@alpha memory search --query "redis caching optimization"
```

## Workflow 3 : Code Review Multi-Agents

### Objectif

Review approfondie avec plusieurs perspectives.

### Configuration

```bash
npx claude-flow@alpha swarm init --topology star --max-agents 5

# Hub central
npx claude-flow@alpha agent spawn --type coordinator --name "review-lead"

# Reviewers spécialisés
npx claude-flow@alpha agent spawn --type reviewer --name "security-review"
npx claude-flow@alpha agent spawn --type reviewer --name "perf-review"
npx claude-flow@alpha agent spawn --type reviewer --name "style-review"
npx claude-flow@alpha agent spawn --type tester --name "test-coverage"
```

### Flux

```
                    ┌─────────────────┐
                    │  Review Lead    │
                    │  (Coordinator)  │
                    └────────┬────────┘
                             │
           ┌─────────────────┼─────────────────┐
           │                 │                 │
           ▼                 ▼                 ▼
    ┌──────────────┐ ┌──────────────┐ ┌──────────────┐
    │   Security   │ │ Performance  │ │    Style     │
    │   Reviewer   │ │   Reviewer   │ │   Reviewer   │
    └──────────────┘ └──────────────┘ └──────────────┘
           │                 │                 │
           └─────────────────┼─────────────────┘
                             │
                             ▼
                    ┌─────────────────┐
                    │ Test Coverage   │
                    │    Checker      │
                    └─────────────────┘
```

### Routing Intelligent

```bash
# Router les différentes revues
npx claude-flow@alpha hooks route --task "Check for SQL injection vulnerabilities"
# → security-review (92% confidence)

npx claude-flow@alpha hooks route --task "Optimize database queries for speed"
# → perf-review (88% confidence)

npx claude-flow@alpha hooks route --task "Check code formatting and naming conventions"
# → style-review (85% confidence)
```

## Workflow 4 : Recherche et Documentation

### Objectif

Rechercher des informations et produire de la documentation.

### Configuration

```bash
npx claude-flow@alpha swarm init --topology ring --max-agents 3

npx claude-flow@alpha agent spawn --type researcher --name "tech-researcher"
npx claude-flow@alpha agent spawn --type analyst --name "doc-analyst"
npx claude-flow@alpha agent spawn --type coder --name "example-writer"
```

### Flux en Anneau

```
┌─────────────────┐
│   Researcher    │ ──── Recherche les informations
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│    Analyst      │ ──── Synthétise et structure
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Example Writer  │ ──── Crée les exemples de code
└────────┬────────┘
         │
         └──────────► Output: Documentation complète
```

## Workflow 5 : Orchestration MCP

### Utilisation via Claude Code

```javascript
// Exemple d'orchestration complète via MCP

// 1. Initialiser le swarm
mcp__ruv-swarm__swarm_init({
  topology: "mesh",
  maxAgents: 6,
  strategy: "adaptive"
})

// 2. Spawner les agents
mcp__ruv-swarm__agent_spawn({ type: "coordinator", name: "lead" })
mcp__ruv-swarm__agent_spawn({ type: "coder", name: "dev" })
mcp__ruv-swarm__agent_spawn({ type: "tester", name: "qa" })

// 3. Orchestrer une tâche
mcp__ruv-swarm__task_orchestrate({
  task: "Développer et tester une API REST complète",
  strategy: "adaptive",
  maxAgents: 3,
  priority: "high"
})

// 4. Vérifier le statut
mcp__ruv-swarm__task_status({ detailed: true })

// 5. Récupérer les résultats
mcp__ruv-swarm__task_results({ taskId: "task-xxx", format: "detailed" })
```

## Bonnes Pratiques

### 1. Choisir la Bonne Topologie

| Cas d'Usage | Topologie Recommandée |
|-------------|----------------------|
| Collaboration intensive | Mesh |
| Tâches séquentielles | Hierarchical ou Ring |
| Coordination centralisée | Star |
| Charge variable | Adaptive |

### 2. Dimensionner le Swarm

```bash
# Petit projet (1-2 features)
--max-agents 4

# Projet moyen (3-5 features)
--max-agents 8

# Grand projet (6+ features)
--max-agents 12-15
```

### 3. Utiliser la Mémoire Efficacement

```bash
# Namespaces recommandés
swarm/<project>/requirements
swarm/<project>/design
swarm/<project>/analysis
swarm/<project>/results
```

### 4. Monitorer le Progrès

```bash
# Vérifier régulièrement
npx claude-flow@alpha swarm status
npx claude-flow@alpha task list
npx claude-flow@alpha agent metrics
```

## Templates de Workflow

### Template: Bug Fix

```bash
#!/bin/bash
# workflow-bugfix.sh

npx claude-flow@alpha swarm init --topology hierarchical --max-agents 4
npx claude-flow@alpha agent spawn --type analyst --name "bug-analyzer"
npx claude-flow@alpha agent spawn --type coder --name "bug-fixer"
npx claude-flow@alpha agent spawn --type tester --name "regression-tester"

npx claude-flow@alpha task create --type bug-fix --description "$1" --priority high
```

### Template: Feature Development

```bash
#!/bin/bash
# workflow-feature.sh

npx claude-flow@alpha swarm init --topology mesh --max-agents 6
npx claude-flow@alpha agent spawn --type coordinator --name "lead"
npx claude-flow@alpha agent spawn --type architect --name "architect"
npx claude-flow@alpha agent spawn --type coder --name "developer"
npx claude-flow@alpha agent spawn --type tester --name "qa"
npx claude-flow@alpha agent spawn --type reviewer --name "reviewer"

npx claude-flow@alpha task create --type implementation --description "$1" --priority high
```

### Template: Security Audit

```bash
#!/bin/bash
# workflow-security.sh

npx claude-flow@alpha swarm init --topology star --max-agents 4
npx claude-flow@alpha agent spawn --type security-auditor --name "auditor"
npx claude-flow@alpha agent spawn --type security-architect --name "sec-architect"
npx claude-flow@alpha agent spawn --type reviewer --name "code-reviewer"

npx claude-flow@alpha task create --type security --description "$1" --priority critical
```
