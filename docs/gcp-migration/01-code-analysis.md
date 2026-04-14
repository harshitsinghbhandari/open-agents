# Document 1: Deep Code Analysis & Vercel Dependency Mapping

This document provides a technical breakdown of the Open Agents architecture and maps its tight coupling to Vercel's proprietary infrastructure.

## 1. Architecture Overview
As defined in the `README.md`, Open Agents follows a three-layer decoupled architecture:

1.  **Web UI (`apps/web`)**: A Next.js 15 application that manages user sessions, authentication, and the real-time streaming chat interface. It acts as the orchestrator, triggering background workflows and displaying their state.
2.  **Agent Workflow (`packages/agent` & `apps/web/app/workflows`)**: The brain of the system. Instead of running inline, the agent is implemented as a **Durable Workflow**. This allows long-running coding tasks to persist across execution environments, handle retries, and resume streaming even if the user disconnects.
3.  **Sandbox VM (`packages/sandbox`)**: Isolated execution environments where the actual code changes happen. It provides a filesystem, shell, and network isolation using Firecracker MicroVMs.

## 2. Exhaustive Vercel Dependency Map

The project is heavily optimized for the Vercel ecosystem, leveraging several proprietary SDKs.

### A. Vercel Workflows (`workflow` package)
The core of the "Background Agent" capability relies on the `workflow` SDK. This is used to define durable, multi-step functions that can survive serverless timeouts.

*   **Usage in API Route**: `apps/web/app/api/chat/route.ts`
    ```typescript
    import { start } from "workflow/api";
    // ...
    const run = await start(runAgentWorkflow, [{ ... }]);
    ```
*   **Workflow Definition**: `apps/web/app/workflows/chat.ts`
    ```typescript
    import { getWorkflowMetadata, getWritable } from "workflow";
    // ...
    export async function runAgentWorkflow(options: Options) {
      "use workflow";
      const { workflowRunId } = getWorkflowMetadata();
      const writable = getWritable<UIMessageChunk>();
      // ...
      const result = await runAgentStep(...); // "use step"
    }
    ```
*   **Implication**: The `workflow` package is an abstraction over Vercel's internal durable execution engine. Porting this requires a system like Temporal.io.

### B. Vercel Sandboxes (`@vercel/sandbox`)
The execution environment is entirely abstracted by the `@vercel/sandbox` SDK.

*   **Dependency**: Found in `packages/sandbox/package.json`: `"@vercel/sandbox": "2.0.0-beta.11"`
*   **Core Implementation**: `packages/sandbox/vercel/sandbox.ts`
    ```typescript
    import { Sandbox as VercelSandboxSDK } from "@vercel/sandbox";
    // ...
    export class VercelSandbox implements Sandbox {
      private sdk: VercelSandboxSDK;
      // ...
      async snapshot(): Promise<SnapshotResult> {
        const snapshot = await this.session.snapshot(); // Proprietary snapshotting
        this.isStopped = true;
        return { snapshotId: snapshot.snapshotId };
      }
    }
    ```
*   **Implication**: Vercel Sandboxes provide unique features like `snapshot()` (instant hibernation to disk) and `resume` (restoring a VM from a snapshot in seconds). GCP does not have a native "Serverless MicroVM Snapshot" API with this level of latency.

### C. Vercel OAuth & Identity
The application uses Vercel for primary user authentication.

*   **Implementation**: `apps/web/lib/vercel/oauth.ts`
*   **API Route**: `apps/web/app/api/auth/vercel/callback/route.ts`
*   **Schema Integration**: In `apps/web/lib/db/schema.ts`, the `users` table explicitly expects `provider: 'vercel'`.

### D. Vercel-Specific Environment Variables
The `turbo.json` and `README.md` list several critical Vercel-managed variables:
*   `POSTGRES_URL`: Provided by the Neon integration.
*   `KV_URL`: Provided by the Upstash KV integration.
*   `VERCEL_SANDBOX_BASE_SNAPSHOT_ID`: Proprietary ID for the base image.
*   `NEXT_PUBLIC_VERCEL_APP_CLIENT_ID`: Vercel OAuth.

## 3. Non-Vercel-Friendly Patterns

1.  **Durable Streaming**: The app uses `run.getReadable<T>()` from the workflow SDK to stream agent thoughts back to the UI. This requires a persistent buffer that survives workflow suspensions.
2.  **Snapshot-Based Resume**: The `apps/web/lib/sandbox/lifecycle.ts` manages hibernating sandboxes after inactivity.
    ```typescript
    // apps/web/lib/sandbox/lifecycle.ts
    await sandbox.stop(); // Triggers Vercel snapshot
    const clearedState = clearSandboxState(sandboxState);
    await updateSession(sessionId, { ...buildHibernatedLifecycleUpdate() });
    ```
3.  **Extended Execution Limits**: The app relies on `maxDuration = 800` in `apps/web/app/api/chat/route.ts`, which is a Vercel-specific limit for serverless functions. Standard Cloud Run or Lambda would need different timeout handling or a fully asynchronous architecture.
