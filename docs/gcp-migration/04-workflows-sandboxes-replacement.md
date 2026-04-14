# Document 4: Replacing the Hard Parts — Agent Workflows + Sandbox Execution

This document details the technical implementation required to replace Vercel Workflows and Vercel Sandboxes on GCP.

## 1. Replacing Vercel Workflows
The current implementation (`apps/web/app/workflows/chat.ts`) relies on Vercel's "use workflow" and "use step" macros.

### Recommended Alternative: Temporal.io
Temporal is the gold standard for durable execution. It maps 1:1 to the "Workflows" concept but is open-source and can run on GKE.

**Refactor Example (`apps/web/app/workflows/chat.ts`):**

*   **Temporal (GCP Target)**:
    ```typescript
    import { proxyActivities } from '@temporalio/workflow';
    const { runAgentStep } = proxyActivities<Activities>({ startToCloseTimeout: '10m' });

    export async function runAgentWorkflow(options: Options) {
      // Temporal automatically persists state and handles retries
      const result = await runAgentStep(options);
    }
    ```

## 2. Replacing Vercel Sandboxes
The interface in `packages/sandbox/interface.ts` must be reimplemented without `@vercel/sandbox`.

### Option: GKE with gVisor (Scalable & Secure)
Use **Google Kubernetes Engine (GKE)** with **gVisor** (RuntimeClass: `gvisor`) for container isolation.
*   **Isolation**: Each user session gets a Pod.
*   **Lifecycle**: Use a custom "Sandbox Manager" service on Cloud Run that uses the Kubernetes API to spin up/down Pods.
*   **Persistence**: Mount a **GCE Persistent Disk** to the Pod. To "hibernate," you delete the Pod but keep the Disk.

## 3. Code Refactor: `packages/sandbox`
You must create a new implementation: `packages/sandbox/gcp/sandbox.ts`.

```typescript
// packages/sandbox/gcp/sandbox.ts
import { Compute } from '@google-cloud/compute';

export class GCPSandbox implements Sandbox {
  readonly type = "cloud";
  // ...
  async stop(): Promise<void> {
    const compute = new Compute();
    const zone = compute.zone('us-central1-a');
    const vm = zone.instance(this.name); // If using GCE
    await vm.stop();
  }

  // Implementation of readFile, writeFile, exec etc. using SSH or K8s API
}
```

## 4. Feature Parity Checklist

| Feature | Vercel Implementation | GCP Replacement |
| :--- | :--- | :--- |
| **Durable Execution** | Vercel Workflows SDK | Temporal.io on GKE |
| **Sandboxed VM** | Firecracker MicroVMs | GKE (gVisor) or GCE |
| **Hibernation** | Memory Snapshot (Native) | Disk persistence (Persistent Disk) |
| **Port Exposure** | `.vercel.run` subdomains | Cloud Load Balancer + GKE Ingress |
| **Streaming Logs** | `getWritable()` stream | Redis Pub/Sub |
