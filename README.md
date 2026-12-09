# App Template

A GitHub template repository for deploying many small apps to a single VPS.
Each app lives in its own repo, is built into a Docker image by GitHub Actions,
and is pushed to GitHub Container Registry (GHCR).

> **Current status:** the template builds the Docker image and pushes it to GHCR.
> The VPS step (SSH, `docker compose up`, Nginx, SSL) will be added once the server is ready.

---

## How it works

```
Use this template  ->  new repo
        |
Edit app.json (subdomain) and push to main
        |
init.yml runs ONCE:
   - validates app.json
   - replaces __SUBDOMAIN__ in public/
   - replaces app.json with .app-lock.json
   - deletes itself
   - creates the dev (staging) branch
        |
From now on, every push to main or dev runs deploy.yml:
   build Docker image -> push to GHCR
```

| Branch | Environment | Image tags |
|--------|-------------|------------|
| `main` | Production  | `latest`, `prod-<commit-sha>` |
| `dev`  | Staging     | `dev-latest`, `dev-<commit-sha>` |

---

## One-time prerequisite: create a Personal Access Token (PAT)

`init.yml` has to modify and delete workflow files, which the default `GITHUB_TOKEN` is not allowed to do.
A PAT solves this.

1. Open https://github.com/settings/tokens/new (classic token).
2. **Note:** `template-init`
3. **Expiration:** choose what suits you (for example 90 days).
4. **Scopes:** tick both `repo` and `workflow`.
5. Click **Generate token** and copy the `ghp_...` value. It is shown only once.
6. Store it somewhere safe. Never commit it or paste it into chat or code.

You only create the token once. You reuse the same token in every new repo.

---

## Creating a new app (step by step)

### Step 1: Create the repo from the template

1. Open the `app-template` repository on GitHub.
2. Click **Use this template** > **Create a new repository**.
3. Choose your account as the owner.
4. Name the repo (for example `inventory-frontend`).
5. Select **Private** (recommended).
6. Do **not** tick "Include all branches".
7. Click **Create repository**.

A workflow run may appear in the Actions tab right away. It will be green and do nothing,
because `app.json` still contains `CHANGE_ME`. Ignore it.

### Step 2: Add the `PAT_TOKEN` secret (before editing anything)

Secrets are **not** copied from a template, so this is required for every new repo.

1. In the **new repo**, go to **Settings > Secrets and variables > Actions**.
2. Click **New repository secret**.
3. **Name:** `PAT_TOKEN` (exactly, in capitals)
4. **Secret:** paste your `ghp_...` token.
5. Click **Add secret**.

Or with GitHub CLI:

```bash
gh secret set PAT_TOKEN --repo <your-username>/<new-repo> --body "ghp_xxxxx"
```

> **Order matters.** Add the secret **before** you edit `app.json`. If you edit first, init runs
> without the token and fails.

### Step 3: Edit `app.json` on the `main` branch

Open `app.json` in the new repo and change `CHANGE_ME`:

```json
{
  "subdomain": "my-tool",
  "database": false
}
```

| Field | Meaning |
|-------|---------|
| `subdomain` | Lowercase letters, numbers and hyphens. Must start with a letter. Final URL will be `<subdomain>.<your-domain>`. |
| `database` | `false` for a static or frontend app. `true` is reserved for backend apps with PostgreSQL (added in a later step). |

Naming convention:

- Frontend: `my-tool`
- Backend (later): `my-tool-api` (the `-api` suffix is stripped to derive the database schema name)

Commit the change **directly to `main`**.

> **Warning: commit to `main` only.** The init workflow triggers only on pushes to `main` that change
> `app.json`. A push to any other branch does nothing, silently.

> **Warning: do not create a `dev` branch yourself.** The init workflow creates it. If a `dev`
> branch already exists, delete it first.

### Step 4: Wait for the workflows

Open the **Actions** tab. You should see, in order:

| Run | What it does |
|-----|--------------|
| **Initialize from template** | The real setup work (runs once) |
| **Build and Deploy** (`main`) | Builds the image and pushes to GHCR |
| **Build and Deploy** (`dev`) | Same, for staging |

All three should turn green (this takes a few minutes).

### Step 5: Verify that init actually ran

A green check does not prove init ran, because a skipped run is also green. Confirm all of these:

- [ ] `.app-lock.json` exists and `app.json` is gone
- [ ] `public/index.html` shows your subdomain instead of `__SUBDOMAIN__`
- [ ] A commit named `Initialize: <subdomain>` exists on `main`
- [ ] `.github/workflows/init.yml` is gone (only `deploy.yml` remains)
- [ ] The `dev` branch exists
- [ ] The **Packages** section (right side of the repo page) shows your image with tags
      `latest`, `prod-<sha>`, `dev-latest`, `dev-<sha>`

If these files are still there after all runs are green, init was skipped. Re-read the warnings in Step 3.

---

## Replacing the hello-world with your real app

The template ships with a placeholder page.

1. Replace `public/` and the `Dockerfile` with your actual app.
2. Update the smoke test (when it is added to `deploy.yml`) so it checks for text your real app serves,
   instead of the placeholder text `Your app is live`.
3. Keep a `/health` endpoint for health checks.

---

## Troubleshooting

| Problem | Likely cause | Fix |
|---------|--------------|-----|
| Init run is red: `refusing to allow a Personal Access Token to create or update workflow` | Token is missing the `workflow` scope | Create a new token with `repo` + `workflow` and update the secret |
| Init run is red: `Input required and not supplied: token` | `PAT_TOKEN` secret missing or misspelled | Add a secret named exactly `PAT_TOKEN`, then re-run |
| Nothing happened after editing `app.json` | Edit was not on `main`, or `subdomain` is still `CHANGE_ME` | Commit the change to `main` |
| Init failed on subdomain validation | Capital letters, spaces or symbols in `subdomain` | Use lowercase letters, numbers and hyphens only |
| First `dev` deploy is red with `permission_denied: write_package` | `main` and `dev` deploys ran at the same time and raced to create the package (first run only) | Actions > failed run > **Re-run failed jobs** |
| Still `permission_denied` after re-run | Workflow permissions too strict | Repo **Settings > Actions > General > Workflow permissions** > **Read and write permissions** > Save. Also check the package's **Manage Actions access** and add the repo with **Write** |
| `invalid reference format` on push | Uppercase letters in the image name | Image names must be lowercase (the workflow lowercases the repo name) |

---

## Rollback

- **Standard:** `git revert` the bad commit and push. The new build is pushed automatically.
- **Fast (after the VPS step exists):** SSH into the server, pull a previous `prod-<sha>` image tag,
  update the compose file and run `docker compose up -d`.

---

## Secrets reference

| Secret | Where | Needed for |
|--------|-------|------------|
| `PAT_TOKEN` | Each new repo (manual) | `init.yml` |
| `DEPLOY_SSH_KEY` | Each new repo (manual) | SSH deploy to the VPS (later) |
| `STAGING_DB_PASSWORD`, `PROD_DB_PASSWORD` | Set automatically by init | Backend apps with `database: true` (later) |

`GITHUB_TOKEN` (used to push images to GHCR) is provided by GitHub automatically and needs no setup.

---

## Template repository checklist (for the template owner)

- [ ] **Settings > General > Template repository** is ticked
- [ ] Files present: `app.json`, `Dockerfile`, `.dockerignore`, `.gitignore`, `README.md`,
      `public/index.html`, `public/health`
- [ ] Workflows present: `.github/workflows/init.yml`, `.github/workflows/deploy.yml`
- [ ] Replace `example.com` in `public/index.html` with your real domain

## PAT_TOKEN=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
