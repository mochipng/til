<div align="right"><i>Kubernetes Main Groupings</i><br> Friday December 4th, 2026</div>

# Containers, Pods, ReplicaSets, & Deployments

---

Every app has an environment it relies on to run.

**Docker containers** provide isolated environments where both an app and its environment can run.
    - need to be managed and connected to external internet

<p align="center">app -> web server -> container first, then...</p>

```mermaid
graph LR
    Containers --> Pods --> ReplicaSets/Controllers --> Deployments
```

**Pod** = runnable unit of work, usually run single container each or a single with its closely related

**Replication Controllers** give methods to manage arbitrary # of pods
    - contains pod template, can be replicated any number of times
    - Manage pod lifecycle (scaling, deployments, monitoring)

Now we have **ReplicaSets**, which act as their newer replacement. They achieve the same goal, but ReplicaSets use more flexible label rules, allowing deployments to manage several versions during a rollout.

> [!NOTE]
> You almost never make replication controllers or replicasets directly, instead you create a deployment that makes and manages them for you!

*I actually really like how containers keep certain applications isolated from the rest of the system, and how ReplicaSets will automatically create replacement pods when others fail.*