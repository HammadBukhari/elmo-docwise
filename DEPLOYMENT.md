# Docwise deployment

Dokploy builds the `docwise-v0.3.0` branch of `HammadBukhari/elmo-docwise` using `compose.dokploy.yaml`. The branch name is retained for deployment continuity; it includes upstream `main` through `1ae48eae` (2026-12-17), including Elmo 0.8.2.

Service `dcXDB0tMmq9acyXH15yfo` in Elmo / production serves https://grow.docwise.org. Retain app name `elmo-grow-wm02lj` and its PostgreSQL volume. Application, worker, and migrations build from the same source revision. Deployment runs the upstream migrations before starting the application.

Keep the Docwise logo and website link. Secrets stay in Dokploy Environment. Preserve provider configuration, `COMPOSE_PROFILES=tracking`, `SCRAPE_TARGETS`, and `DEFAULT_DELAY_HOURS=168`.

Before a schema upgrade, take a database backup. A rollback across schema changes requires restoring that matching backup as well as the prior application revision; redeploying an older image alone is insufficient.

Elmo sets the default country for new brands to the United States. Use **Settings → Brand** to change the default country for a brand. Use **Settings → Prompts** to select a country for one prompt.

For databases that applied the UK version of migration 0035, set the default once with `ALTER TABLE brands ALTER COLUMN country SET DEFAULT 'US';`. This command keeps all existing country values.
