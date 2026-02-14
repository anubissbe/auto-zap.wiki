# Monorepo Support

Auto-ZAP detects monorepo structures and navigates to the web application automatically.

---

## Detected Monorepo Types

| Tool | Detection File |
|------|---------------|
| Turborepo | `turbo.json` |
| Nx | `nx.json` |
| pnpm workspaces | `pnpm-workspace.yaml` |
| npm/yarn workspaces | `"workspaces"` in `package.json` |

---

## Web App Detection Strategy

In a monorepo, Auto-ZAP finds the web app by:

1. **Config override** — `"webAppDir"` in `.auto-zap.json`
2. **Smart scan** — Searches subdirectories for web framework dependencies, preferring:
   - `apps/` directory
   - Names like `web`, `frontend`, `client`, `app`
3. **Fallback** — Common paths: `apps/web`, `apps/frontend`, `packages/web`

---

## Configuration

Specify the web app location explicitly:

```json
{
  "webAppDir": "apps/web"
}
```

Or use the `working-directory` input in GitHub Actions:

```yaml
- uses: anubissbe/auto-zap@v1
  with:
    working-directory: './apps/web'
```

---

## Example: Turborepo Project

```
my-monorepo/
  turbo.json
  package.json
  apps/
    web/              <-- Auto-ZAP scans this
      package.json    (has "next" dependency)
      src/
    api/
      package.json    (has "@nestjs/core" dependency)
  packages/
    ui/
    shared/
```

Auto-ZAP detects `turbo.json`, searches `apps/`, finds `web/` with a Next.js dependency, and runs the scan there.

---

## Example: pnpm Workspace

```
my-monorepo/
  pnpm-workspace.yaml
  package.json
  apps/
    frontend/         <-- Auto-ZAP scans this
      package.json    (has "vite" dependency)
    backend/
      package.json    (has "fastify" dependency)
```

---

## Install Commands in Monorepos

Auto-ZAP runs install from the monorepo root (where the lockfile is) and the app directory:

```json
{
  "webAppDir": "apps/web",
  "install": "pnpm install --filter web..."
}
```

If not specified, the default install command runs at both the root and the web app directory.
