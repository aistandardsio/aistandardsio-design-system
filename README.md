# AIStandardsIO Design System

Design tokens and brand configuration for AIStandardsIO properties.

## Structure

```
aistandardsio-design-system/
├── design-system.json    # Single source of truth
├── package.json
└── README.md
```

## Color Palette

| Token | Value | Role |
|-------|-------|------|
| `bg` | `#0a0a0f` | TRON-style dark background |
| `human` | `#00d4ff` | Human/identity category (cyan) |
| `agent` | `#ff6b00` | Agent category (orange) |
| `workload` | `#a855f7` | Workload category (purple) |

## Semantic Identity Colors

The design system uses three semantic identity colors:

- **Human** (`#00d4ff`) - Human users and principals
- **Agent** (`#ff6b00`) - Non-deterministic LLM workloads
- **Workload** (`#a855f7`) - Deterministic apps and services

## Validation

```bash
ajv validate --spec=draft2020 --strict=false \
  -s path/to/design-system.schema.json \
  -d design-system.json
```

## License

MIT
