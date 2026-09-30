# Week 4 Lab: Multi-Container Apps with Docker Compose, and Your First Steps into Kubernetes

## What you'll be able to do after this lab

- Write a `docker-compose.yml` that runs your Flask app alongside a PostgreSQL database
- Use a Compose-managed volume so ticket data actually survives a restart, closing the gap from Week 3
- Pass configuration and secrets into more than one service without hardcoding either
- Explain what `depends_on` does and doesn't guarantee, and fix the gap with a real health check
- Explain the difference between a container's network and your VM's own network
- Convert a working Compose stack into Kubernetes manifests and deploy it on a single-node k3s cluster
- Describe, at a basic level, why teams eventually move from Compose to Kubernetes

Last week your app ran alone in a single container, and anything a student typed into it disappeared the moment that container was removed. This week the incident tracker gets a real database, and you'll watch that exact problem get solved twice, once with a Docker volume, and then again, in a different form, once you get to Kubernetes at the end.

---

## Quick Reference: Terms You'll See in This Lab

| Term | What it means |
| --- | --- |
| **Docker Compose** | A tool for defining and running multiple containers together as one unit, described in a single YAML file instead of a series of `docker run` commands. |
| **Service (Compose)** | One entry under `services:` in a `docker-compose.yml`, one service usually becomes one running container. |
| **Named volume** | Storage Docker manages for you, outside any container's filesystem. Survives `docker compose down` unless you explicitly remove it. |
| **`depends_on`** | Tells Compose the order to start containers in. On its own it only waits for a container to start, not for the application inside it to actually be ready. |
| **`healthcheck`** | A command Docker runs periodically inside a container to decide if it's actually healthy, not just running. Pairs with `depends_on: condition: service_healthy` to fix the gap above. |
| **Compose network** | Compose automatically creates a private network for your stack. Every service can reach every other service by its service name, no IP addresses needed. |
| **Pod** | The smallest deployable unit in Kubernetes. Usually wraps one container, conceptually close to what a single Compose service becomes. |
| **Node** | A machine (physical or virtual) that's part of a Kubernetes cluster. Your VM becomes a single-node cluster in Part 8. |
| **Deployment (Kubernetes)** | Describes how many copies of a Pod should be running and how to replace them if they fail. Roughly Kubernetes's version of what a Compose service does. |
| **Service (Kubernetes)** | A stable network address in front of a set of Pods. Same word as a Compose "service," different concept, context will make clear which one's meant. |
| **`kubectl`** | The command-line tool for talking to a Kubernetes cluster. |
| **k3s** | A lightweight, single-binary Kubernetes distribution built to run on smaller machines, including a single VM. |
| **`kompose`** | A conversion tool that reads a `docker-compose.yml` and generates the equivalent Kubernetes manifests. |
| **ConfigMap / Secret (Kubernetes)** | Kubernetes's equivalent of environment variables and `.env` files, a ConfigMap for ordinary config, a Secret for anything sensitive. |
| **PersistentVolumeClaim (PVC)** | Kubernetes's equivalent of a Compose named volume, a request for storage that outlives any individual Pod. |

---

## Before You Begin

Pick up where Week 3 left off. SSH or reconnect through VS Code, then check what's still running from last week:

```
docker ps -a
```

If `incident-tracker` is still running, stop and remove it, this week's version replaces it entirely:

```
docker stop incident-tracker
docker rm incident-tracker
```

Create a new Google Doc for Week 4, same as previous weeks.

> **Discussion Q1:** Week 3 ended with a question you couldn't answer yet: what would have to be different for data to survive a container being removed and recreated? Write down your best guess now, before reading any further, you'll check it against what you actually build in Part 5.

---

## Part 1: Pull In This Week's Starter Files

```
git clone https://github.com/INET4031-Labs/inet4031-week4.git temp-week4
ls -la temp-week4
```

Check the layout before moving anything, same habit as Week 3. Once you've confirmed where `app.py`, `requirements.txt`, and any templates actually live in the clone:

```
mkdir -p week-4/app
mv temp-week4/* week-4/app/
mv temp-week4/.[!.]* week-4/app/ 2>/dev/null
rm -rf temp-week4
git rm --cached week-4/app
```

Open `week-4/app/app.py` and find how it connects to a database. Look for something like `os.environ.get("DATABASE_URL")` or similar, you'll need that exact variable name in Part 3.

```
git add week-4/app
git commit -m "feat: add week 4 starter application files"
git push origin master
```

---

## Part 2: Write the Compose File

Create `week-4/docker-compose.yml`:

```yaml
services:
  web:
    build: ./app
    ports:
      - "${HOST_PORT:-8080}:5000"
    env_file:
      - .env
    depends_on:
      db:
        condition: service_healthy
    healthcheck:
      test: ["CMD", "python", "-c", "import urllib.request; urllib.request.urlopen('http://localhost:5000')"]
      interval: 10s
      timeout: 5s
      retries: 5

  db:
    image: postgres:16
    environment:
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_DB: ${POSTGRES_DB}
    volumes:
      - db-data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER} -d ${POSTGRES_DB}"]
      interval: 5s
      timeout: 5s
      retries: 5

volumes:
  db-data:
```

A few things worth noticing before you move on:

- There's no `version:` key at the top. Modern Docker Compose doesn't need one, the field is a leftover from years ago and current versions will just warn that it's obsolete if you include it.
- `db`'s health check uses `pg_isready -U ${POSTGRES_USER} -d ${POSTGRES_DB}`, naming the specific database, not just the server. A Postgres server can report itself as up while the specific database your app needs still isn't reachable.
- `web`'s health check doesn't use `curl`. The `python:3.12-slim` base image doesn't include it, and installing it just for a health check adds a dependency for one command. `urllib` is already part of Python, so the check works with nothing extra installed.
- `web` won't even start until `db` reports healthy, not just running. That's the difference between plain `depends_on` and `depends_on` with `condition: service_healthy`.

> **Discussion Q2:** If `web`'s `depends_on` only said `depends_on: [db]` with no health condition, what's the actual failure mode? Walk through what Postgres is doing in the first second or two after its container starts, and why "the container started" and "the database is ready to accept connections" aren't the same moment.

---

## Part 3: Secrets and Configuration, Same Order as Week 3

The `.env` file this compose setup reads from needs to exist, with real values, before `docker compose up` will work. Same rule as last week: the `.gitignore` rule comes first.

### Step 1: `.gitignore` first

From your repo root:

```
echo "week-4/.env" >> .gitignore
git add .gitignore
git commit -m "chore: ignore week 4 .env before it exists"
git push origin master
```

### Step 2: Create the example and real files

```
cd week-4
cat > .env.example << 'EOF'
HOST_PORT=8080
POSTGRES_USER=replace-me
POSTGRES_PASSWORD=replace-me
POSTGRES_DB=replace-me
EOF
cp .env.example .env
```

Fill in real values in `.env`. `POSTGRES_USER` and `POSTGRES_DB` can be simple names like `incident_app` and `incidents`, generate a real password for `POSTGRES_PASSWORD`:

```
python3 -c "import secrets; print(secrets.token_hex(16))"
```

Restrict who can even read the file, since it now holds a real credential:

```
chmod 600 .env
```

### Step 3: Verify the rule works

```
cd ..
git check-ignore -v week-4/.env
```

**Take a screenshot of `git check-ignore -v week-4/.env` confirming the ignore rule works, and add it to your Google Doc.**

> **Discussion Q3:** `HOST_PORT` sits in `.env` right alongside the database credentials. Unlike `docker run`, `docker compose up` reads `.env` automatically for variable substitution, that's what makes `"${HOST_PORT:-8080}:5000"` in the compose file actually work. Why is a hardcoded port less of a real problem to fix than a hardcoded password, even though the mechanism for fixing both is the same file?

---

## Part 4: Bring the Stack Up

```
cd week-4
docker compose up -d --build
```

Watch it come up:

```
docker compose ps
```

Both services should eventually show as `healthy` or `running`, not just `Up`. If `web` stays unhealthy or restarts in a loop, check its logs before doing anything else:

```
docker compose logs web
```

**Take a screenshot of `docker compose ps` showing both services healthy, and add it to your Google Doc.**

From your browser, `http://localhost:8080` should reach the app the same way it did last week, same port forwarding rule, nothing new to configure.

**Take a screenshot of the app loading in your browser at `http://localhost:8080`, and add it to your Google Doc.**

---

## Part 5: Prove the Network and the Persistence

### Service-name networking

Compose gave your two services a private network where each can reach the other by name. From inside the `web` container:

```
docker compose exec web python -c "import socket; print(socket.gethostbyname('db'))"
```

That resolves, even though you never configured any IP address. `db` is a hostname Compose made up out of the service name in your YAML file, nothing more.

> **Discussion Q4:** Where does that name resolution actually happen? It isn't your VM's `/etc/hosts`, and it isn't a public DNS server. What's providing it?

### Persistence, the answer to Week 3's Discussion Q8

Create a ticket through the app in your browser, then tear the whole stack down and bring it back:

```
docker compose down
docker compose up -d
```

`docker compose down` removes the containers, the same thing `docker rm` did to your single container last week. Check the app again.

> **Discussion Q5:** The ticket is still there. Compare this to what happened in Week 3. What's actually different this time, be specific about where the data physically lives now versus where it lived before, not just "it's in a volume now."

**Take a screenshot of the app showing your ticket still present after `docker compose down` and `docker compose up -d`, and add it to your Google Doc.**

If you want to see persistence actually fail, you can run `docker compose down -v` (the `-v` removes named volumes too) and watch the ticket disappear, then don't forget you just deleted your data on purpose.

---

## Part 6: Branch, Commit, and Open a Pull Request

Same workflow as Week 3.

```
git checkout -b add-compose-stack
git status
git add week-4/docker-compose.yml week-4/.env.example week-4/app
git commit -m "feat: add docker compose stack with postgres"
```

Check `.env` isn't in that staged list before you push.

```
git push origin add-compose-stack
gh pr create --fill
```

Review the diff yourself, then:

```
gh pr merge --merge --delete-branch
```

**Take a screenshot of your merged pull request on GitHub, and add it to your Google Doc.**

```
git checkout master
git pull origin master
git branch -d add-compose-stack
```

---

## Part 7: Document What You Built

Create `week-4/README.md`:

```markdown
# Week 4, Docker Compose with PostgreSQL

## What this does
Runs the incident tracker and a PostgreSQL database as a two-service Compose stack, with data persisted in a named volume.

## Requirements
- Docker Compose
- A `.env` file in `week-4/` (copy `.env.example` and fill in real values)

## Run it
\`\`\`
docker compose up -d --build
\`\`\`

## Verify
\`\`\`
docker compose ps
\`\`\`
Or visit http://localhost:8080 in a browser.

## Stop it
\`\`\`
docker compose down
\`\`\`
Add `-v` only if you want to delete the database volume along with the containers.
```

```
git add week-4/README.md
git commit -m "docs: add week 4 README"
git push origin master
```

---

## Part 8: From Compose to Kubernetes

Compose is enough for one machine running one copy of your app. It has no idea what to do if that machine dies, and it can't run your app across more than one host. Kubernetes solves both problems, at the cost of a lot more moving parts. This part doesn't try to teach you Kubernetes in one sitting, it gets your existing stack running on it once, so the next several weeks have something real to build on.

### Shut down the Compose stack first

From here on, Kubernetes is what actually serves the app, not Compose. Running both at once means two Postgres containers, two copies of the Flask app, and a full Kubernetes control plane all competing for the same VM's CPU and RAM at the same time, and it would also mean two different things trying to bind port 8080, which fails outright rather than just running slowly.

```
cd week-4
docker compose down
```

`down` without `-v` leaves the `db-data` volume on disk, so nothing you built in Part 5 is lost, it's just not what the app will be reading from anymore. Confirm nothing's left running:

```
docker ps
```

**Take a screenshot of `docker ps` showing no containers running, and add it to your Google Doc.**

> **Discussion Q6:** The Postgres data sitting in Compose's `db-data` volume and the Postgres data Kubernetes is about to create for itself in Part 8 are not the same storage. If you check the app right after it comes up under Kubernetes, do you expect your earlier ticket to be there? What would actually have to happen for it to carry over?

Now check how much room is left on the VM's disk, k3s and its own images are going to take a real bite even with Compose stopped, since stopping containers frees CPU and RAM, not disk:

```
df -h /
```

If you're under roughly 10 GB free, run `docker image prune` before continuing.

### Step 1: Install k3s

```
curl -sfL https://get.k3s.io | sh -
```

This installs k3s as a systemd service and turns your VM into a single-node Kubernetes cluster. Verify:

```
sudo k3s kubectl get nodes
```

You should see your VM's hostname listed with a status of `Ready`. To avoid typing `sudo k3s kubectl` every time, set up a shortcut:

```
mkdir -p ~/.kube
sudo k3s kubectl config view --raw | tee ~/.kube/config > /dev/null
chmod 600 ~/.kube/config
sudo chown $USER ~/.kube/config
```

Now plain `kubectl get nodes` should work without `sudo` or the `k3s` prefix, assuming `kubectl` is on your `PATH` (k3s installs it as `/usr/local/bin/kubectl` by default).

> **Discussion Q7:** You just turned a single VM into a "cluster." What word is doing a lot of work in that sentence? How is a one-node Kubernetes cluster different from the kind you'd actually run in production, and why practice on one anyway?

### Step 2: Install kompose

```
curl -L https://github.com/kubernetes/kompose/releases/latest/download/kompose-linux-amd64 -o kompose
chmod +x kompose
sudo mv kompose /usr/local/bin/kompose
kompose version
```

### Step 3: Convert your Compose file

```
cd week-4
kompose convert
ls
```

You should see new YAML files, roughly one `-deployment.yaml` per service, a `-service.yaml` for each, and a `-persistentvolumeclaim.yaml` for the volume. Open each one and skim it.

> **⚠️ Check this before going further:** open **both** `web-deployment.yaml` and `db-deployment.yaml` and look for your Postgres password. `web` reads the same `.env` file `db` does, so if `kompose convert` inlines secrets as plain text, it's just as likely to show up in `web`'s manifest as `db`'s. This is exactly the kind of thing Week 3 taught you to keep out of version control. If you find it sitting there in plain text in either file, don't commit these files yet, fix it in Step 4 first.

### Step 4: Fix any leaked secret

Create a real Kubernetes Secret directly from the `.env` file you already have, rather than retyping the password on the command line where it would sit in your shell history in plain text:

```
kubectl create secret generic db-credentials --from-env-file=.env
```

This creates one Secret holding every key in `.env` (`HOST_PORT`, `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB`), keyed by the same variable names. Now edit **every** generated deployment file where `POSTGRES_PASSWORD` shows up as a literal value, `db-deployment.yaml` for sure, and `web-deployment.yaml` too if it's there, replacing the plain-text value with a reference to the secret:

```yaml
        - name: POSTGRES_PASSWORD
          valueFrom:
            secretKeyRef:
              name: db-credentials
              key: POSTGRES_PASSWORD
```

> **Discussion Q8:** Why does this problem exist at all, given that you were already careful with `.env` and `.gitignore` back in Week 3 and again this week? What changed about where the secret was stored the moment `kompose convert` ran?

### Security checkpoint

Worth naming explicitly what this lab did and didn't cover on the security side, before you move on:

**Covered:**
- Secrets never touched the repo, `.env` stayed `.gitignore`d in both Compose and Kubernetes form, and the fix above pulled from that same file instead of typing the password inline
- `.env` is restricted to owner-only read/write (`chmod 600`), not left world-readable
- The app stays reachable only through `kubectl port-forward`, which binds to your VM alone, rather than a `NodePort` Service, which would expose it more broadly for no real benefit at this stage
- The web image stays minimal, no `curl` installed just to satisfy a health check

**Not covered, worth knowing about:** the `web` container still runs as `root` inside its own filesystem, because the Week 3 Dockerfile never set a non-root `USER`, root inside a container isn't the same as root on your VM, but it's still more than the app actually needs. Neither Deployment has CPU or memory limits set, so one runaway process could still starve everything else on the VM. There's no `NetworkPolicy` restricting which Pods can talk to which. And `postgres:16` is a floating tag, not pinned to a specific digest, so what actually gets pulled can change over time without you asking it to. None of these are urgent for a single-student VM that never leaves your laptop, but they're exactly the kind of thing that matters the moment anything here is reachable by more than just you.

### Step 5: Deploy

```
kubectl apply -f .
kubectl get pods
```

Give it a minute, then check again until both pods show `Running`.

**Take a screenshot of `kubectl get pods` with both pods in `Running` status, and add it to your Google Doc.**

```
kubectl get svc
```

**Take a screenshot of `kubectl get svc`, and add it to your Google Doc.**

### Step 6: Reach the app

Kubernetes Services aren't automatically reachable from outside the cluster the way Compose's `ports:` mapping was. Use `kubectl port-forward` to bridge your VM's port 8080 to the app running inside the cluster:

```
kubectl port-forward service/web 8080:5000
```

Leave that running, then open `http://localhost:8080` on your own computer, same port forwarding rule from Week 3, same address, but Kubernetes is what's actually serving the request now, not Compose.

**Take a screenshot of the app loading in your browser at `http://localhost:8080`, served through Kubernetes this time, and add it to your Google Doc.**

Check whether your Discussion Q6 guess was right:

> **Discussion Q9:** Was your earlier ticket there or not? Either way, explain why, in terms of which volume or PVC the running app is actually reading from right now.

You didn't touch VirtualBox at all this week, and the app moved from a single container, to two containers under Compose, to nothing running at all for a few minutes, to a Kubernetes cluster, all while `localhost:8080` stayed the address you tested against.

> **Discussion Q10:** What stayed constant across all of that, and what actually changed underneath it at each step? Include the gap where nothing was running at all, what was the actual cost of shutting Compose down before Kubernetes was ready, versus the cost of leaving both running together?

### Step 7: Commit the Kubernetes manifests

Before you commit, update the `## Run it` section of `week-4/README.md` to point at `kubectl apply -f .` instead of `docker compose up`, and add a line noting that Compose is stopped and Kubernetes is now how this app actually runs.

```
cd ..
git checkout -b add-k8s-manifests
git add week-4/*.yaml week-4/README.md
git commit -m "feat: add kubernetes manifests generated from compose"
git push origin add-k8s-manifests
gh pr create --fill
gh pr merge --merge --delete-branch
git checkout master
git pull origin master
git branch -d add-k8s-manifests
```

> **Discussion Q11:** You now have three descriptions of the same application: the Dockerfile, the `docker-compose.yml`, and the Kubernetes manifests. Are these redundant, or is each one actually doing a different job? What would you lose if you deleted any one of them?

---

## Deliverables

Screenshots showing:

1. `git check-ignore -v week-4/.env` confirming the ignore rule works
2. `docker compose ps` showing both services healthy
3. The app loading in your browser at `http://localhost:8080` (via Compose)
4. The app showing your ticket still present after `docker compose down` and `docker compose up -d`
5. Your merged pull request for the Compose stack
6. `docker ps` showing no containers running, before you moved on to Kubernetes
7. `kubectl get pods` with both pods `Running`
8. `kubectl get svc`
9. The app loading in your browser at `http://localhost:8080` (via `kubectl port-forward`)

Files that should exist in your repo:

- `week-4/app/` (starter application files)
- `week-4/docker-compose.yml`
- `week-4/.env.example`
- `week-4/README.md`
- `week-4/*-deployment.yaml`, `week-4/*-service.yaml`, `week-4/*-persistentvolumeclaim.yaml` (from `kompose convert`)
- `.gitignore` (repo root, now containing both `week-3/app/.env` and `week-4/.env`)

Files that should **not** exist in your repo:

- `week-4/.env`
- Any Kubernetes manifest still containing a plain-text `POSTGRES_PASSWORD`

Plus answers to all eleven discussion questions above, submitted in your Google Doc via Canvas.

---

## Preparing for Next Week

Everything you built this week lived and died inside a single VM, manifests applied by hand with kubectl, whatever configuration existed only because someone remembered to type it. Next week starts treating that infrastructure as actual code instead, Infrastructure as Code, using OpenTofu (an open-source fork of Terraform) to define the same kind of resources declaratively, so a change goes through a reviewable plan instead of a one-off command nobody wrote down.
