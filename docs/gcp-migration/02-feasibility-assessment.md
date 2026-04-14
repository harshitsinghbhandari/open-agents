# Document 2: Feasibility Assessment — What Is Possible vs. What Is Not on GCP

Migrating Open Agents from Vercel to GCP is **Highly Feasible** for the Web and Database layers, but **Technically Complex** for the Workflow and Sandbox layers due to the lack of "serverless-native" equivalents for Vercel's proprietary durable execution and MicroVM snapshotting.

## Component Feasibility Matrix

| Component | GCP Equivalent | Feasibility | Difficulty | Est. Effort |
| :--- | :--- | :--- | :--- | :--- |
| **Next.js Web App** | Cloud Run | Yes | Low | 1-2 Days |
| **PostgreSQL** | Cloud SQL (Postgres) | Yes | Low | 1 Day |
| **Auth (Vercel OAuth)** | Google OAuth / Firebase | Partially | Medium | 3-5 Days |
| **Agent Workflow** | Temporal.io on GKE | Partially | High | 3-4 Weeks |
| **Sandbox (Firecracker)** | GKE with gVisor | Yes | High | 2-3 Weeks |
| **Hibernation/Snapshot** | GCE Persistent Disk Snapshots | Partially | High | 1-2 Weeks |
| **GitHub App Integration** | Secret Manager + Cloud Run | Yes | Low | 2 Days |

## Detailed Breakdown & Risks

### 1. The Web Layer (Cloud Run)
*   **Feasibility**: **YES**.
*   **Evidence**: The app is a standard Next.js 15 app (`apps/web/package.json`). Cloud Run handles the `POST` request to `/api/chat` easily.
*   **Risk**: The Vercel-specific `maxDuration = 800` in `apps/web/app/api/chat/route.ts` is higher than the default Cloud Run timeout (300s), but Cloud Run supports up to 3600s.

### 2. The Agent Workflow (Durable Execution)
*   **Feasibility**: **PARTIALLY**.
*   **Blocker**: Vercel Workflows (`apps/web/app/workflows/chat.ts`) uses a "use workflow" macro that magically handles state persistence between "use step" calls.
*   **GCP Alternative**: Google Cloud Workflows is too restrictive.
*   **Recommendation**: Use **Temporal.io** hosted on GKE. This provides the same durable "stateful code" guarantees.
*   **Complexity**: High. Requires rewriting the workflow logic in `apps/web/app/workflows/chat.ts` to use Temporal SDK.

### 3. The Sandbox VM (Firecracker replacement)
*   **Feasibility**: **YES / HIGH DIFFICULTY**.
*   **Blocker**: `packages/sandbox/vercel/sandbox.ts` relies on `@vercel/sandbox` which manages a fleet of Firecracker VMs.
*   **GCP Alternative**:
    *   **Option A**: GKE with **gVisor** (Cloud Run's backend). Pros: Fast, secure container isolation.
    *   **Option B**: Google Compute Engine (GCE) instances. Pros: Full VM isolation. Cons: Slow boot times (30s+ vs 1s on Vercel).
*   **Evidence**: The `snapshot()` method in `packages/sandbox/interface.ts` is critical for the "hibernation" feature mentioned in `README.md`. GCE snapshots take minutes, not seconds.

## Hard Blockers & Compromises

1.  **Instant Resumption**: Vercel Sandboxes resume from snapshots nearly instantly. On GCP, resuming a VM from a snapshot involves disk operations that will take significant time. You will lose the "instant start" feel unless you maintain a pool of "warm" instances.
2.  **Durable Streaming**: The workflow SDK handles "reconnecting to an existing stream" (`reconcileExistingActiveStream` in `apps/web/app/api/chat/route.ts`). On GCP, you must build a signaling layer (e.g., Redis Pub/Sub) to proxy agent logs from the background worker (Temporal) to the frontend.
