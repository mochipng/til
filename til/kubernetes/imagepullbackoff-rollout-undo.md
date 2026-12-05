<div align="right"><i>When Breaks Lead to Discovery</i><br> Friday December 4th, 2026</div>

# ImagePullBackOff & Rollout Undo

---

When attempted to break my "web" deployment with:
```
kubectl set image deployment/web nginx=nginx:doesnotexist
```
**only one pod broke!** But why is that?

1. **A ReplicaSet only knows how to keep the count correct, not how to change pods to a new version.** As a result, when changing images, a new ReplicaSet is made with no initial pods, so that the pods can slowly be shifted from the inital version to the new one (Raise new # -> wait until pod is healthy/ready -> Lower old #).

2. By default, a rolling update may add 25% extra pods and allow 25% to be unavailable, so Kubernetes created one new pod from new ReplicaSet (extra), and waited for it to become healthy before removing an old one. The new pod never became healthy, so update stopped (could not download the image). **Kubernetes always rounds to the safer option!**

```
lily@Lilys-MacBook-Pro-5 ~ % kubectl get replicasets
NAME             DESIRED   CURRENT   READY   AGE
web-5dfdff6869   0         0         0       6m7s
web-5fc9f4bf66   2         2         2       51m
```

*<sub>`kubectl get replicasets` displays all active + all previous (default max kept = last 10) ReplicaSets.</sub>*

However when setting the image back to plain `nginx`, I noticed that the time matched my original set (reused it instead of making a new one), meaning **the one with zero pods is actually the broken `doesnotexist` version.**

But why would youever keep a ReplicaSet with no pods? 
- Each one is saved version of deployment, and `kubectl rollout undo` works by scaling an old ReplicaSet back up (part of the rollout history).

*Doing this experiment got me really excited to test more failures, seeing what systems are affected when something goes wrong, and what exactly can be done (chaos engineering).*