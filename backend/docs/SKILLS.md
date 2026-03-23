# Skills System

Skills are reusable prompt extensions that augment the agent's capabilities. Each skill is a directory containing a `SKILL.md` file with YAML frontmatter and markdown content that gets injected into the agent's system prompt.

## Directory Structure

```
deer-flow/skills/
├── public/           # Public skills (committed to repo)
│   ├── my-skill/
│   │   └── SKILL.md
│   └── another-skill/
│       └── SKILL.md
└── custom/           # Custom skills (gitignored)
    └── user-skill/
        └── SKILL.md
```

## SKILL.md Format

Each skill is defined by a `SKILL.md` file with YAML frontmatter:

```markdown
---
name: web-researcher
description: Expert web research and summarization
license: MIT
allowed-tools:
  - tavily_search
  - web_fetch
---

# Web Researcher

You are an expert web researcher. When the user asks for information:

1. Search for relevant sources using tavily_search
2. Fetch and read the most relevant pages
3. Summarize findings with citations

Always cite your sources with URLs.
```

### Frontmatter Fields

| Field | Required | Description |
|-------|----------|-------------|
| `name` | Yes | Unique skill identifier |
| `description` | Yes | Short description of what the skill does |
| `license` | No | License type (e.g., MIT, Apache-2.0) |
| `allowed-tools` | No | List of tools this skill is allowed to use |
| `version` | No | Skill version |
| `author` | No | Skill author |
| `compatibility` | No | Compatibility information |

## Configuration

### Enabling/Disabling Skills

Skills state is managed in `extensions_config.json`:

```json
{
  "skills": {
    "web-researcher": { "enabled": true },
    "code-analyzer": { "enabled": false }
  }
}
```

### Skills Path Configuration

In `config.yaml`:

```yaml
skills:
  path: ../skills              # Host path to skills directory
  container_path: /mnt/skills  # Virtual path visible to agent
```

## Loading Process

1. `load_skills()` recursively scans `skills/{public,custom}/` directories
2. Each `SKILL.md` file is parsed for YAML frontmatter and markdown content
3. Enabled state is read from `extensions_config.json`
4. Enabled skills are listed in the agent's system prompt with their container paths

**Implementation**: `packages/harness/deerflow/skills/`
- `loader.py` — Recursive skill discovery and loading
- `parser.py` — YAML frontmatter parsing
- `types.py` — Skill dataclass definition
- `validation.py` — Frontmatter validation

## API Endpoints

### List Skills

```http
GET /api/skills
```

Returns all discovered skills with their enabled state.

### Get Skill

```http
GET /api/skills/{name}
```

Returns details for a specific skill.

### Update Skill

```http
PUT /api/skills/{name}
Content-Type: application/json

{ "enabled": true }
```

Enables or disables a skill. Updates `extensions_config.json`.

### Install Skill

```http
POST /api/skills/install
Content-Type: multipart/form-data

file: <.skill archive>
```

Installs a skill from a `.skill` ZIP archive into the `custom/` directory. The archive is expected to contain a directory with a `SKILL.md` file.

## Embedded Client Usage

```python
from deerflow.client import DeerFlowClient

client = DeerFlowClient()

# List all skills
skills = client.list_skills()

# Enable a skill
client.update_skill("web-researcher", enabled=True)

# Install from archive
client.install_skill("/path/to/skill.skill")
```

## Creating a Skill

1. Create a directory under `skills/public/` or `skills/custom/`:
   ```
   skills/custom/my-skill/
   └── SKILL.md
   ```

2. Write the `SKILL.md` with frontmatter and instructions:
   ```markdown
   ---
   name: my-skill
   description: Description of what this skill does
   ---

   # My Skill

   Instructions for the agent when this skill is enabled...
   ```

3. Enable it via the API or `extensions_config.json`

4. The skill content will be injected into the agent's system prompt on the next interaction
