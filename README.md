# WordPress on OpenShift (PHP image + MySQL + health checks)

Lab project: WordPress files on a volume, served by the Red Hat PHP image, with MySQL.

```
Browser -> Route -> Service wordpress:8080 -> Pod (PHP 8.3) -> Service mysql:3306 -> Pod (MySQL 8.4)
                                                |
                                                PVC wordpress-pvc (site files)
```

| File | What it does |
|---|---|
| `k8s/pvc.yaml` | 1Gi storage for the site files |
| `k8s/db.yaml` | MySQL deployment |
| `k8s/web.yaml` | PHP deployment: volume, secret files, probes |
| `k8s/services-route.yaml` | Two services and the route |
| `NOTES.md` | Concepts, mistakes and fixes |

**Status:** the site reached the WordPress Installation page in the lab. The probes and these rebuilt files have not been run together on a cluster.

## Run order

Run `oc apply` from the repo folder.

### 1. Secrets (not stored in any file)

```bash
read -s -p "DB password: " DB_PASS; echo
oc create secret generic wp-db --from-literal=MYSQL_DATABASE=wordpress \
  --from-literal=MYSQL_USER=wpuser --from-literal=MYSQL_PASSWORD="$DB_PASS"
unset DB_PASS

podman login registry.redhat.io --authfile ~/rh-auth.json
oc create secret generic redhat-pull --from-file=.dockerconfigjson=$HOME/rh-auth.json --type=kubernetes.io/dockerconfigjson
oc secrets link default redhat-pull --for=pull
```

### 2. YAML files

```bash
oc apply -f k8s/
oc get pods
```

The wordpress pod stays `0/1` and may restart until step 3 copies the site files.

### 3. WordPress files

Run inside the `wordpress` folder.

```bash
sed -e "s/'database_name_here'/file_get_contents('\/etc\/wp-db\/MYSQL_DATABASE')/" \
    -e "s/'username_here'/file_get_contents('\/etc\/wp-db\/MYSQL_USER')/" \
    -e "s/'password_here'/file_get_contents('\/etc\/wp-db\/MYSQL_PASSWORD')/" \
    -e "s/'localhost'/'mysql'/" wp-config-sample.php > wp-config.php

POD=$(oc get pods -o name | grep wordpress | head -1 | cut -d/ -f2)
oc rsync ./ $POD:/opt/app-root/src/ --no-perms=true
oc get pods
oc get route wordpress
```

MySQL has no persistent storage: if its pod is recreated, the database is lost.
