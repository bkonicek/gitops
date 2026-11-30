---
tags: [cnpg-restore]
max_turns: 30
timeout_seconds: 900
allowed_tools: [Read, Glob, Grep, Skill, Write, Edit, Bash]
---

the node group-wishlist-db was on died and when it came back argocd made a fresh empty db. i need the real data back, same name. here's what i see:

$ kubectl get cluster -n group-wishlist
NAME               AGE   INSTANCES   READY   STATUS                     PRIMARY
group-wishlist-db  9m    1           1       Cluster in healthy state   group-wishlist-db-1

$ kubectl exec -n group-wishlist group-wishlist-db-1 -c postgres -- psql -d wishlist -c '\dt'
Did not find any relations.

$ kubectl cnpg status group-wishlist-db -n group-wishlist
... Continuous Backup status: First Point of Recoverability: Not Available, Last archived WAL: 000000010000000000000001 (4m ago)
