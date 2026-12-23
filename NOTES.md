# Notes: concepts, mistakes and fixes

## Concepts

| Term | Meaning |
|---|---|
| Pod | A running container |
| Deployment | Keeps the pod running and updates it |
| Service | Stable internal name for pods, chosen by labels |
| Route | Address from outside the cluster |
| PVC | A request for storage, linked to a pod by `claimName` |
| Secret | Sensitive values. base64 is encoding, not encryption |
| ConfigMap | Non-secret settings (1MB limit) |
| `envFrom` | All keys of a Secret or ConfigMap as variables |
| readinessProbe | Ready for traffic? If not, no traffic is sent |
| livenessProbe | Still alive? If not, the container restarts |

## YAML mistakes

| Mistake | Error or effect | Fix |
|---|---|---|
| `apiVersion: app/v1` | `no matches for kind "Deployment"` | `apps/v1` |
| Name `DBDeploy` | Capitals are not allowed in names | `mysql` |
| `databse:` typo | Label does not match what you expect | `database:` |
| `label:` | Unknown field | `labels:` |
| `labels:` not indented under `template.metadata` | `selector does not match template labels` | Indent 2 spaces |
| `image: mysql` | Wrong image | `registry.redhat.io/rhel9/mysql-84` |
| `presistentVolumeClaim`, `ClaimName` | Volume not attached | `persistentVolumeClaim`, `claimName` |
| `volumes:` inside the container | `volumeMounts[0].name: Not found` | Same level as `containers:` |
| `containerPort: 80` | PHP image listens on 8080 | `8080` |
| Uneven indentation | `mapping values are not allowed`, `did not find expected '-'` | Spaces only, align keys |

## Command mistakes

| Mistake | Fix |
|---|---|
| `secre`, `RH-AUTH.JASON` | `secret`, `rh-auth.json` (case matters) |
| `exactly one NAME is required, got 2` | Put the command on one line, no stray `\` or spaces |
| `cd worpress` | `cd wordpress` |
| `watch get pods` | `watch oc get pods` |

## Problems on the cluster

| Symptom | Cause | Fix |
|---|---|---|
| `ImagePullBackOff`, `unauthorized` | `registry.redhat.io` needs a login | `podman login`, pull secret, `oc secrets link default redhat-pull --for=pull` |
| MySQL `Unknown MySQL server host 'mysql'` | `MYSQL_HOST` was in the secret MySQL reads (the assistant's first instructions put it there) | `oc set data secret/wp-db MYSQL_HOST-` |
| PHP pod prints S2I usage and restarts | The image does not start the web server by itself | `command: ... /usr/libexec/s2i/run` |
| `rsync ... Permission denied` | PVC not mounted (`df` showed `overlay`) | Add `volumeMounts` and `volumes` |
| `Error establishing a database connection`, CLI test says `OK` | Web requests apparently did not get the variables (inferred) | Mount the secret as files, read with `file_get_contents` |
| Browser `DNS_PROBE_FINISHED_NXDOMAIN` | Lab domain exists only inside the lab | Open it from the workstation desktop, or use `curl` |

## Not needed

- `wordpress:cli` image: a command line tool, not a web server.
- `PersistentVolume` from the Kubernetes tutorial: the storage class creates it from the PVC.

## Debug commands

```bash
oc get pods,svc,route,pvc
oc describe pod <pod>
oc logs deployment/<name> --previous
oc exec deployment/wordpress -- df -h /opt/app-root/src
oc set data secret/<name> KEY-
oc rollout restart deployment/<name>     # after changing a secret
```

## Security habits

- Never paste or commit `rh-auth.json` or any auth string. Anyone can decode it. If one was shared, change that password.
- Keep passwords out of YAML and Git.
- Type passwords with `read -s`.

## Better for production

Build an image with the code (S2I or Containerfile), keep only `wp-content/uploads` on a volume, give MySQL its own PVC, set resource limits, and use an HTTPS route.
