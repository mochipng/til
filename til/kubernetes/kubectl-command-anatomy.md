<div align="right"><i>Formatting Commands</i><br> Friday December 4th, 2026</div>

# Kubectl Command Anatomy

---

General command structure: `kubectl <verb> <resource type> <name> [flags]` 

- or `...<resource type>/<name>...` (shorthand)

**Verbs**
- `create`, `delete`, `get`
- `scale` (set how many copies)
- `set image` (for container)
- `describe` (details in readable format, events at the bottom, best debug command!)
- `rollout` (manage updates)
    - + `status` (watch update progress)
    - + `history` (list past versions)
    - + `restart` (restart all pods gradually)


**Resource Types**
- `deployment` (manages set of identical pods)
- `replicasets` || `rs` (made by deployment, keep exact # of identical pods running)
- `pod` (get one specific pod)

**Flags**
- `--image=nginx` (container image each pod runs, **nginx** is web server from Docker)
- `container-name=new-image:<tag>` (first is container's name in the pod, second is new image, third after : is the tag/version)
- `--replicas=#` (desired # of pods, use with scale)
- `-o yaml` || `--output yaml` (-o here means you ask for the full object details)
    - get the apiVersion, kind, metadata, rollout history revision #, spec (desired state), status

> [!NOTE]
> These commands are shortcuts, in the workplace you would create a YAML file and run `kubectl apply -f` instead

*Looking forward to learning the formatting and general process of creating a YAML file, I'll start by attempting to recreate a simple image before moving to more exploratory ideas (gain a good grasp first). Also towards just generally learning more with kubectl.*