# Document 5: Complete Prioritized Roadmap, Alternatives & Recommendations

This document outlines a phased approach to migrate Open Agents from Vercel to GCP.

## 1. Phased Migration Plan

### Phase 1: Foundation (Web + DB)
*   **Goal**: Get the UI running on GCP and connected to a persistent database.
*   **Tasks**:
    1.  Provision Cloud SQL (Postgres).
    2.  Replace Vercel OAuth with Google OAuth or Clerk.
    3.  Containerize `apps/web` and deploy to Cloud Run.
*   **Result**: Users can log in and see their chat history, but cannot start new agent runs.

### Phase 2: Agent Runtime (Temporal + AI SDK)
*   **Goal**: Enable long-running agent execution on GCP.
*   **Tasks**:
    1.  Deploy Temporal.io on GKE.
    2.  Refactor `apps/web/app/workflows/chat.ts` to use Temporal Workflows/Activities.
    3.  Implement a streaming bridge (e.g. Redis Pub/Sub) to send agent tokens from Temporal to Cloud Run.
*   **Result**: The agent can plan in the cloud, but lacks a filesystem (sandbox).

### Phase 3: Sandbox Orchestration
*   **Goal**: Full feature parity with Vercel Sandboxes.
*   **Tasks**:
    1.  Implement `GCPSandbox` in `packages/sandbox`.
    2.  Build the "Port Proxy": Use a Cloud Load Balancer with dynamic SNI routing to expose ports from the sandboxes.
    3.  Implement Hibernation logic using Disk Snapshots.
*   **Result**: Full production-ready system on GCP.

## 2. Recommended "Best" Architecture
*   **Frontend**: Next.js on Cloud Run (Scales to zero).
*   **Database**: Cloud SQL for PostgreSQL.
*   **Durable Execution**: Temporal.io on GKE.
*   **Sandboxes**: GKE Pods with gVisor.

## 3. Final Checklist

1.  **Code Changes**:
    - [ ] Re-implement `packages/sandbox` interface for GCP.
    - [ ] Replace `workflow` SDK with Temporal.
    - [ ] Transition `apps/web/lib/db/schema.ts` to support Google Auth.
2.  **Infrastructure**:
    - [ ] Create GCP Project and enable APIs (Compute, Cloud Run, GKE, Cloud SQL).
    - [ ] Configure VPC and Serverless VPC Access connector.

## 4. What You Gain / Lose

*   **Gain**: Full control over hardware (e.g., attach GPUs to sandboxes).
*   **Gain**: Bypass 800s timeout limits; runs can last for days.
*   **Lose**: Instant snapshotting (GCP disk snapshots are slower than Firecracker).
*   **Lose**: Seamless Vercel developer experience.
