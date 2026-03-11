# PayloadCMS Cloudflare Migration

Migrate a PayloadCMS project from MongoDB to Cloudflare's edge-native stack (D1, R2, Workers).

## Folder Map

```
payload-cloudflare-migration/
├── CLAUDE.md                   (you are here)
├── CONTEXT.md                  (start here for task routing)
├── setup/
│   └── questionnaire.md        (onboarding -- collects project details)
├── cloudflare-config/          (shared Cloudflare configuration)
│   ├── CONTEXT.md
│   ├── d1-patterns.md
│   └── r2-patterns.md
├── stages/
│   ├── 01-inventory/           (audit existing Payload config)
│   ├── 02-scaffold/            (clone Cloudflare template)
│   ├── 03-port-schema/         (adapt collections for D1)
│   ├── 04-storage/             (configure R2 media storage)
│   ├── 05-migrate/             (export MongoDB, import to D1)
│   ├── 06-custom-code/         (refactor Mongo-specific hooks)
│   ├── 07-test/                (local testing with Wrangler)
│   └── 08-deploy/              (production deployment)
└── shared/                     (cross-stage reference files)
    ├── wrangler-template.toml
    └── migration-helpers.md
```

## Triggers

| Keyword | Action |
|---------|--------|
| `setup` | Run onboarding questionnaire -- collects project-specific details |
| `status` | Show pipeline completion for all stages |

### How `status` works

Scan `stages/*/output/` folders. For each stage, if the output folder contains files (other than .gitkeep), the stage is COMPLETE. Otherwise PENDING.

```
Pipeline Status: payload-cloudflare-migration

  [01-inventory] --> [02-scaffold] --> [03-port-schema] --> [04-storage] --> [05-migrate] --> [06-custom-code] --> [07-test] --> [08-deploy]
      STATUS            STATUS             STATUS               STATUS           STATUS            STATUS            STATUS         STATUS
```

## Routing

| Task | Go To |
|------|-------|
| Audit existing Payload project | `stages/01-inventory/CONTEXT.md` |
| Scaffold new Cloudflare project | `stages/02-scaffold/CONTEXT.md` |
| Port collections and schema | `stages/03-port-schema/CONTEXT.md` |
| Configure file storage | `stages/04-storage/CONTEXT.md` |
| Migrate data from MongoDB | `stages/05-migrate/CONTEXT.md` |
| Refactor custom code | `stages/06-custom-code/CONTEXT.md` |
| Test locally | `stages/07-test/CONTEXT.md` |
| Deploy to production | `stages/08-deploy/CONTEXT.md` |

## What to Load

| Task | Load These | Do NOT Load |
|------|-----------|-------------|
| Run inventory | User's project files, cf-payload-kb `core/cloudflare-essentials.md` | Stages 02-08 |
| Scaffold project | cf-payload-kb `core/payload-fundamentals.md`, cf-payload-kb `cloudflare/bindings.md` | Stages 01, 03-08 |
| Port schema | Stage 01 output, Stage 02 output, cf-payload-kb `payload/collections.md`, cf-payload-kb `cloudflare/d1-database.md` | Stages 04-08 |
| Configure storage | Stage 03 output, cf-payload-kb `cloudflare/r2-storage.md` | Stages 01-02, 05-08 |
| Migrate data | Stage 03 output, MongoDB data, cf-payload-kb `cloudflare/d1-database.md` | Stages 01-02, 04, 06-08 |
| Refactor code | Stage 05 output, Stage 01 inventory, cf-payload-kb `payload/hooks.md` | Stages 01-04, 07-08 |
| Test | All prior stage outputs, cf-payload-kb `troubleshooting/` | External refs not needed for testing |
| Deploy | Stage 07 output | Earlier stage outputs (use tested codebase) |

## Stage Handoffs

Each stage writes its output to its own `output/` folder. The next stage reads from there. If you edit an output file between stages, the next stage picks up your edits.

The typical flow is sequential (01 through 08), with two optional stages:
- Stage 04 (storage) can be skipped if no media collections
- Stage 06 (custom code) can be skipped if no Mongo-specific code

## External Knowledge Base

This workspace integrates with cf-payload-kb (https://github.com/dvogeldev/cf-payload-kb) for domain knowledge. During setup, you'll be asked to provide the local path or confirm automatic cloning.
