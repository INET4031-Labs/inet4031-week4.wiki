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
mkdir -p week-4/app
mv temp-week4/app/* week-4/app/
mv temp-week4/app/.[!.]* week-4/app/ 2>/dev/null
rm -rf temp-week4
```

The starter repo keeps its files inside its own `app/` folder, alongside a `.gitignore` and `README.md` you don't need, so the move targets `temp-week4/app/`, not `temp-week4/` itself. Confirm what landed:

```
ls -la week-4/app/
```

You should see `app.py`, `requirements.txt`, `Dockerfile`, `.dockerignore`, and a `templates/` folder directly inside `week-4/app/`, not nested any deeper.

Open `week-4/app/app.py` and skim how it connects to a database. It reads `DATABASE_URL` if set, otherwise it builds a connection string from `POSTGRES_USER`, `POSTGRES_PASSWORD`, and `POSTGRES_DB` against a host named `db`, the Compose service name from Part 2. It also reads `FLASK_SECRET_KEY`, you'll set that for real in Part 3 instead of leaving it at its default.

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
FLASK_SECRET_KEY=replace-me
EOF
cp .env.example .env
```

Fill in real values in `.env`. `POSTGRES_USER` and `POSTGRES_DB` can be simple names like `incident_app` and `incidents`, generate real values for `POSTGRES_PASSWORD` and `FLASK_SECRET_KEY`:

```
python3 -c "import secrets; print(secrets.token_hex(16))"
```

Run that twice, once for each. The app defaults `FLASK_SECRET_KEY` to `'dev'` if it's missing, which works, but leaving a real deployment on a default secret is exactly the habit Week 3 was about breaking.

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

Same workflow as Week 3. Make sure you're back at your repo root first, not still inside `week-4/`:

```
cd ~/inet4031-<your-username>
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

Stay in `week-4/` for the rest of Part 8, everything below assumes you're still here.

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

`kubectl` checks the `KUBECONFIG` environment variable before it falls back to `~/.kube/config`, so if anything already set `KUBECONFIG` to point at the root-owned `/etc/rancher/k3s/k3s.yaml`, it'll ignore the file you just made readable. Force it explicitly rather than hoping nothing else set it first:

```
echo 'export KUBECONFIG=$HOME/.kube/config' >> ~/.bashrc
export KUBECONFIG=$HOME/.kube/config
```

Now plain `kubectl get nodes` should work without `sudo` or the `k3s` prefix, assuming `kubectl` is on your `PATH` (k3s installs it as `/usr/local/bin/kubectl` by default).

> **⚠️ If you still get a permission error mentioning `/etc/rancher/k3s/k3s.yaml`:** this isn't a case of something else overriding a correctly-set `KUBECONFIG`, it's that `/usr/local/bin/kubectl` on a k3s install is a symlink to the k3s binary itself, not the standalone upstream `kubectl`, and it hardcodes `/etc/rancher/k3s/k3s.yaml` as its default the moment `KUBECONFIG` isn't set in the *current* shell. Unsetting `KUBECONFIG` will not fix this, it needs to be actively set. If you already ran the `export` above and it's still failing, you're almost certainly in a different terminal window or a fresh SSH session than the one you ran it in, `~/.bashrc` only takes effect for new shells, not ones already open. Run `echo $KUBECONFIG` right now, if it's empty, run the `export KUBECONFIG=$HOME/.kube/config` line again in this exact terminal.

> **Discussion Q7:** You just turned a single VM into a "cluster." What word is doing a lot of work in that sentence? How is a one-node Kubernetes cluster different from the kind you'd actually run in production, and why practice on one anyway?

### Get your web image into containerd

k3s runs its own container runtime (containerd), completely separate from the Docker daemon that built your `web` image back in Part 4. Before Kubernetes can run that image later in this Part, containerd needs an actual copy of it, having it sit in Docker doesn't make it visible to k3s at all. This step needs k3s actually installed and running first, which is why it comes after Step 1, not before.

Compose names the image it builds after the project folder and the service, `week-4-web`, don't confuse it with `incident-tracker`, that's Week 3's image, a different one sitting in the same `docker images` list.

Export it and import it into containerd:

```
docker save week-4-web:latest -o web-image.tar
sudo k3s ctr images import web-image.tar
rm web-image.tar
```

Confirm it landed:

```
sudo k3s ctr images ls | grep -i web
```

You should see `docker.io/library/week-4-web:latest` in the output, that's the exact reference Step 3 uses.

### Step 2: Install kompose

```
curl -L https://github.com/kubernetes/kompose/releases/latest/download/kompose-linux-$(dpkg --print-architecture) -o kompose
chmod +x kompose
sudo mv kompose /usr/local/bin/kompose
kompose version
```

`$(dpkg --print-architecture)` grabs the right build for your VM's actual CPU architecture (`amd64` or `arm64`), same approach Part 4 already used for Docker's repo. If you hardcode `amd64` here instead and your VM happens to be `arm64` (common if you're running VirtualBox or UTM on Apple Silicon), the binary downloads fine but fails with `Exec format error` the moment you try to run it, that's a kernel-level architecture mismatch, not a bad download.

### Step 3: Convert your Compose file

```
kompose convert
ls
```

You should see new YAML files, roughly one `-deployment.yaml` per service, a `-service.yaml` for each, and a `-persistentvolumeclaim.yaml` for the volume. Open each one and skim it.

> **⚠️ `kompose` will skip the `db` Service entirely, and warn about it:** `WARN Service "db" won't be created because 'ports' is not specified`. Compose gives every service a hostname automatically, regardless of whether it publishes a port, Kubernetes doesn't, a Service object is what creates that DNS entry. Since `db` never declared a `ports:` block (on purpose, it never needed to be reachable from outside the Compose network), `kompose` has nothing to build a Service from, and skips it. Without fixing this, `web`'s connection to a host named `db` will fail once deployed, there's no such name inside the cluster.
>
> Create `db-service.yaml` yourself, matching the exact structure `kompose` already used for `web-service.yaml`, just pointed at `db` and Postgres's port instead:
> ```
> cat > db-service.yaml << 'EOF'
> apiVersion: v1
> kind: Service
> metadata:
>   labels:
>     io.kompose.service: db
>   name: db
> spec:
>   ports:
>     - name: "5432"
>       port: 5432
>       targetPort: 5432
>   selector:
>     io.kompose.service: db
> EOF
> ```
>
> A second warning, `File don't exist or failed to check if the directory is empty: stat :/var/lib/postgresql/data`, is a separate `kompose` quirk, it's trying to inspect that path as if it were a real directory on your VM, when it only exists inside the container or inside Docker's own volume storage. `db-data-persistentvolumeclaim.yaml` still got created despite the warning, this one isn't expected to block you, confirm that once you actually deploy rather than assuming.
>
> **A third problem `kompose` won't warn you about at all:** open `web-deployment.yaml` and look at its `image:` line, it says `image: web`. Your compose file never gave `web` a real image, it used `build: ./app`, so `kompose` had nothing to convert and just guessed. `web:latest` doesn't exist anywhere, deploying this as-is fails with `ImagePullBackOff` the moment Kubernetes tries to pull it from Docker Hub. Fix it now, before Step 5:
> ```yaml
>           image: docker.io/library/week-4-web:latest
>           imagePullPolicy: IfNotPresent
> ```
> `imagePullPolicy: IfNotPresent` matters here too, without it Kubernetes may still try to check a registry for a newer version and fail the same way.

### Step 4: Wire up the secrets `kompose` won't handle for you

`kompose` treats variable names that look sensitive (`PASSWORD`, `SECRET`, and similar) inconsistently, sometimes it inlines them as plain text, sometimes it puts them in a ConfigMap, and sometimes, as you may have already found, it just drops them entirely, no ConfigMap entry, no Secret, nothing. A silent drop is worse than a leak, a leak at least shows up in a search, a drop just looks fine until the app fails to connect at runtime. So don't treat this as "fix it if you find it leaked", both Deployments need explicit references to the Secret regardless of what `kompose` actually did with these variables.

**1. Create the Secret**, pulling straight from `.env` rather than retyping any value anywhere:

```
kubectl create secret generic db-credentials --from-env-file=.env
```

**2. `db-deployment.yaml` always needs an explicit `POSTGRES_PASSWORD` override.** Look for an entry like this:

```yaml
            - name: POSTGRES_PASSWORD
              value: f4d86aacc6041760ded053bb0e6c4e9d
```

If it's there as a literal `value:`, delete that line and replace it with:

```yaml
              valueFrom:
                secretKeyRef:
                  name: db-credentials
                  key: POSTGRES_PASSWORD
```

If there's no `POSTGRES_PASSWORD` entry in `db-deployment.yaml` at all, add a whole new `env:` list entry with that same `name:`/`valueFrom:` block. Either way, the end result is the same: an explicit `secretKeyRef` for `POSTGRES_PASSWORD`.

**3. `web-deployment.yaml` always needs the same, for both `POSTGRES_PASSWORD` and `FLASK_SECRET_KEY`.** Find this part of the file, the single container entry under `containers:`:

```yaml
      containers:
        - envFrom:
            - configMapRef:
                name: env
          image: docker.io/library/week-4-web:latest
```

Add a new `env:` key as a sibling of `envFrom:` and `image:`, same indentation, right between them:

```yaml
      containers:
        - envFrom:
            - configMapRef:
                name: env
          env:
            - name: FLASK_SECRET_KEY
              valueFrom:
                secretKeyRef:
                  name: db-credentials
                  key: FLASK_SECRET_KEY
            - name: POSTGRES_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: db-credentials
                  key: POSTGRES_PASSWORD
          image: docker.io/library/week-4-web:latest
```

`envFrom:`, `env:`, and `image:` are three separate properties of the same one container, the `-` before `envFrom:` marks where that container's block starts, everything at that same indent level underneath it, `env:` and `image:` included, belongs to it too. An explicit `env:` entry overrides whatever the same variable name would otherwise get from `envFrom:`, so `web` keeps getting everything else (`POSTGRES_USER`, `POSTGRES_DB`, and anything else non-sensitive) from the ConfigMap regardless.

> **⚠️ Type every `key:` exactly, underscores, not hyphens.** It has to match the variable name in `.env` character-for-character. Get it wrong (`POSTGRES-PASSWORD` instead of `POSTGRES_PASSWORD`) and nothing fails immediately, `kubectl describe pod` will still show the value as `<set to the key 'POSTGRES-PASSWORD' in secret 'db-credentials'>` looking basically fine at a glance. The actual failure, `CreateContainerConfigError`, `couldn't find key ... in Secret`, only shows up once you deploy. Sanity-check every `key:` line against `.env` before moving on:
> ```
> grep -A3 secretKeyRef *.yaml
> ```
> Compare what that prints against `cat .env`, every `key:` value should match a variable name in `.env` exactly.

**4. Now sweep for anything that actually did leak**, in either a literal `value:` or a ConfigMap, and remove it, this is real cleanup, not just tidiness, a plaintext copy sitting anywhere in these files is exactly what Week 3 taught you to avoid:

```
grep -l "$(grep POSTGRES_PASSWORD .env | cut -d '=' -f2)" *.yaml
grep -l "$(grep FLASK_SECRET_KEY .env | cut -d '=' -f2)" *.yaml
```

If `env-configmap.yaml` shows up in either result, that's a ConfigMap, not a Secret, Kubernetes gives it no special protection at all, anyone who can read it can read the value in plain text. It'll look something like this, with one or both sensitive keys sitting right next to the ones that are actually fine to leave as plain config:

```yaml
apiVersion: v1
data:
  HOST_PORT: "8080"
  POSTGRES_DB: incidents
  POSTGRES_PASSWORD: f4d86aacc6041760ded053bb0e6c4e9d
  POSTGRES_USER: incident_app
  FLASK_SECRET_KEY: 04f598e0451e089e1b00c6c9786da974
kind: ConfigMap
metadata:
  labels:
    io.kompose.service: web-env
  name: env
```

Delete the `POSTGRES_PASSWORD:` and `FLASK_SECRET_KEY:` lines specifically, nothing else, so it ends up looking like this instead:

```yaml
apiVersion: v1
data:
  HOST_PORT: "8080"
  POSTGRES_DB: incidents
  POSTGRES_USER: incident_app
kind: ConfigMap
metadata:
  labels:
    io.kompose.service: web-env
  name: env
```

`HOST_PORT`, `POSTGRES_DB`, and `POSTGRES_USER` aren't secrets, a port number, a database name, and a username don't need protecting the way a password does, they're fine to leave in the ConfigMap as-is. The explicit `env:` entries you added in Step 3 already cover `web` getting the real values for the two you just deleted here, from the Secret instead, so nothing actually breaks by removing them from the ConfigMap, this step is purely about not leaving a second, unprotected copy sitting around.

After editing, apply the updated ConfigMap so the change actually takes effect, not just on disk:

```
kubectl apply -f env-configmap.yaml
```

> **Discussion Q8:** `kompose` handled the exact same kind of variable three different ways across `db` and `web`, inlined, dropped, and (if you saw it happen) leaked into a ConfigMap. Why would a conversion tool be this inconsistent about something as basic as "is this a secret"? What is it actually looking at to decide?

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

> **⚠️ If `web` goes into `CrashLoopBackOff` with a password authentication error in its logs** (`kubectl logs <pod-name>`, look for `psycopg2.OperationalError: ... password authentication failed`), this isn't a config mistake, it's a Postgres quirk worth knowing about. Postgres only reads `POSTGRES_PASSWORD` the very first time its data directory gets initialized, every restart after that, it ignores the env var entirely and uses whatever password got baked in at that first init. If you've deleted and recreated pods, edited the Secret, or changed `.env` at any point without also clearing out `db-data`, the PVC may be holding a Postgres instance whose real password no longer matches what `web` is sending it. Since there's no real data worth preserving yet, the fix is to wipe the volume and let it reinitialize clean:
> ```
> kubectl delete deployment db
> kubectl delete pvc db-data
> kubectl apply -f db-data-persistentvolumeclaim.yaml
> kubectl apply -f db-deployment.yaml
> kubectl apply -f web-deployment.yaml
> ```
> Deleting the Deployment first frees the PVC to actually be deleted, k3s's default storage provisioner removes the underlying data when the PVC goes, it doesn't just detach it. The Deployment only *references* a PVC by name, it doesn't create one, so `db-data-persistentvolumeclaim.yaml` has to be reapplied explicitly or `db`'s pod will sit stuck in `Pending`, waiting on a volume that no longer exists.

Give it a minute, then check again until both pods show `Running`.

**Take a screenshot of `kubectl get pods` with both pods in `Running` status, and add it to your Google Doc.**

```
kubectl get svc
```

**Take a screenshot of `kubectl get svc`, and add it to your Google Doc.**

### Step 6: Reach the app

Kubernetes Services aren't automatically reachable from outside the cluster the way Compose's `ports:` mapping was. Use `kubectl port-forward` to bridge your VM's port 8080 to the app running inside the cluster:

```
kubectl port-forward --address 0.0.0.0 service/web 8080:8080
```

Two things about this command worth knowing:

- **The port**, `8080:8080`, not `8080:5000`. `kubectl port-forward` needs the *Service's* own port, not the container's. `web-service.yaml` (generated back in Step 3) maps `port: 8080` to `targetPort: 5000`, that translation to the container's actual port already happens inside the Service.
- **`--address 0.0.0.0`**, without it, `kubectl port-forward` binds to `127.0.0.1` only, the VM's loopback interface, not its actual network interface. SSH and Docker's `-p` flag both default to binding every interface, which is why VirtualBox's port forwarding rule has worked for everything else so far without needing a second thought. `kubectl port-forward` is the exception, traffic arriving through the VirtualBox rule reaches the VM's real interface and finds nothing listening there without this flag, it just gets silently dropped, no error, nothing loads.

Leave that running, then open `http://localhost:8080` on your own computer, same port forwarding rule from Week 3, same address, but Kubernetes is what's actually serving the request now, not Compose.

**Take a screenshot of the app loading in your browser at `http://localhost:8080`, served through Kubernetes this time, and add it to your Google Doc.**

`kubectl port-forward` runs in the foreground and doesn't give you your prompt back, it's meant to keep running while you test. Open a **second terminal** (or SSH session) for everything else from here on, including Step 7, don't `Ctrl+C` out of this one until you're done testing.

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
- `week-4/*-deployment.yaml`, `week-4/*-service.yaml` (including the hand-written `db-service.yaml`), `week-4/*-persistentvolumeclaim.yaml`, `week-4/env-configmap.yaml` (from `kompose convert`)
- `.gitignore` (repo root, now containing both `week-3/app/.env` and `week-4/.env`)

Files that should **not** exist in your repo:

- `week-4/.env`
- Any Kubernetes manifest, including `env-configmap.yaml`, still containing a plain-text `POSTGRES_PASSWORD` or `FLASK_SECRET_KEY`

Plus answers to all eleven discussion questions above, submitted in your Google Doc via Canvas.

---

## Preparing for Next Week

Everything you built this week lived and died inside a single VM, manifests applied by hand with `kubectl`, whatever configuration existed only because someone remembered to type it. Next week starts treating that infrastructure as actual code instead, Infrastructure as Code, using OpenTofu (an open-source fork of Terraform) to define the same kind of resources declaratively, so a change goes through a reviewable plan instead of a one-off command nobody wrote down.
