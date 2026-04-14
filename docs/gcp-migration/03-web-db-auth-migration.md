# Document 3: Migration Strategy for Easier Layers (Web + DB + Auth)

This guide covers the migration of the Next.js frontend, the PostgreSQL database, and the authentication flow to Google Cloud.

## 1. Containerizing the Next.js App
Open Agents uses **Bun**. We must use a Bun-compatible Dockerfile for Cloud Run.

### `Dockerfile`
```dockerfile
# Use official Bun image
FROM oven/bun:1.2-slim AS base
WORKDIR /app

# Install dependencies
COPY package.json bun.lock turbo.json ./
COPY apps/web/package.json ./apps/web/
COPY packages/agent/package.json ./packages/agent/
COPY packages/sandbox/package.json ./packages/sandbox/
COPY packages/shared/package.json ./packages/shared/

RUN bun install --frozen-lockfile

# Copy source
COPY . .

# Build the app
ENV NODE_ENV=production
RUN bun run build --filter=web

# Runner
FROM oven/bun:1.2-slim AS runner
WORKDIR /app
COPY --from=base /app/apps/web/.next ./apps/web/.next
COPY --from=base /app/apps/web/public ./apps/web/public
COPY --from=base /app/node_modules ./node_modules
COPY --from=base /app/package.json ./package.json

EXPOSE 3000
CMD ["bun", "run", "--cwd", "apps/web", "start"]
```

## 2. Database Migration (Cloud SQL)
The current app uses `POSTGRES_URL` (Neon).

*   **Provisioning**: Create a Cloud SQL for PostgreSQL instance (v16+).
*   **Connection**: Use the **Cloud SQL Auth Proxy** for local development and **Unix Sockets** in Cloud Run.
*   **Migrations**: Open Agents uses Drizzle (`apps/web/lib/db/migrate.ts`).
    *   Set `POSTGRES_URL` to the Cloud SQL connection string.
    *   The `build` script in `apps/web/package.json` already runs `db:migrate:apply`.

## 3. Authentication Overhaul
Open Agents is hardcoded to Vercel OAuth.

### Step 1: Replace Vercel OAuth
Update `apps/web/lib/vercel/oauth.ts` to use Google's OpenID Connect (OIDC) endpoints.

### Step 2: Update Schema
Modify `apps/web/lib/db/schema.ts` to support Google as a provider:
```typescript
// apps/web/lib/db/schema.ts
export const users = pgTable("users", {
  // ...
  provider: text("provider", {
    enum: ["github", "vercel", "google"], // Add "google"
  }).notNull(),
  // ...
});
```

## 4. GitHub App Integration
GitHub App credentials must be moved to **GCP Secret Manager**.

1.  **Secret Manager**: Store `GITHUB_APP_PRIVATE_KEY` and `GITHUB_CLIENT_SECRET`.
2.  **Mounting**: Mount these secrets as environment variables in the Cloud Run service configuration.

## 5. Deployment Example (Terraform)
```hcl
resource "google_cloud_run_v2_service" "web_app" {
  name     = "open-agents-web"
  location = "us-central1"

  template {
    containers {
      image = "gcr.io/${var.project_id}/open-agents-web"
      env {
        name  = "POSTGRES_URL"
        value = "postgres://${var.db_user}:${var.db_pass}@/${var.db_name}?host=/cloudsql/${google_sql_database_instance.main.connection_name}"
      }
    }
  }
}
```
