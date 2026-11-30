# Deploy

Documentation for deploying the project docs and publishing the library.

## Table of contents

- [Deploy methods](#deploy-methods)
- [Automatic deploy with GitHub Actions](#automatic-deploy-with-github-actions)
- [Manual deploy (without CI)](#manual-deploy-without-ci)
- [Local verification](#local-verification)
- [Publish the library to npm (manual)](#publish-the-library-to-npm-manual)
- [Rollback](#rollback)
- [Troubleshooting](#troubleshooting)

---

## Deploy methods

There are two ways to deploy the project docs:

| Method | When to use | Requirements |
|--------|-------------|--------------|
| **GitHub Actions** | Official releases with tag | Write access to the repo, SSH configured in the workflow |
| **Manual** | Debug, hotfix, local dev | Node + pnpm + direct SSH access to server |

Choose the one that best fits your case.

---

## Automatic deploy with GitHub Actions

The pipeline runs automatically when a tag matching `v*.*.*` is created.

### Requirements (CI/CD)

- **Write access to the GitHub repository** (to push the release tag).
- **GitHub Actions enabled** for this repository.
- **SSH access to the target server** where docs will be deployed.
- **Private SSH key** to authenticate against the server.

### Configure secrets and variables

The workflow reads secrets and variables instead of hardcoded values.
Configure them at:

#### GitHub path

```
Settings → Secrets and variables → Actions
```

`SSH_PRIVATE_KEY` and `SSH_KNOWN_HOSTS` are repository **secrets**; the rest
are repository **variables** (the Variables tab):

| Variable | Description | Example |
|----------|-------------|---------|
| `SSH_PRIVATE_KEY` | Private SSH key | `-----BEGIN OPENSSH PRIVATE KEY-----...` |
| `SSH_KNOWN_HOSTS` | Host fingerprint line | `|1|abc… ssh-ed25519 AAAA…` |
| `NPM_TOKEN` | npm automation token. Optional: only needed when trusted publishing (OIDC) is not configured on npmjs.com | `npm_…` |
| `SSH_HOST` | Server IP or domain | `deploy.ejemplo.com` |
| `SSH_PORT` | SSH port | `22` |
| `SSH_USER` | SSH user | `deploy_user` |
| `DEPLOY_PATH_DOCS` | Server path for docs | `/var/www/herdrate-docs` |

`SSH_KNOWN_HOSTS` is obtained once locally with `ssh-keyscan -p <port> <host>`.

### SSH key preflight

Before anything is built, the `ssh_preflight` job checks that the deploy key
is actually accepted by the server. The check lives in
`.github/scripts/ssh-preflight.sh` and it tells apart the ways it can fail,
because each one needs a different fix:

| Message | What it means | What to do |
| --- | --- | --- |
| `the deploy key secret is empty` | `SSH_PRIVATE_KEY` is not set | Set the secret |
| `the deploy key secret does not hold a valid private key` | The secret is not a valid private key | Replace the secret with the real key |
| `the deploy key is not authorized on ...` | The server rejected the key (`Permission denied (publickey)`) | Add the public key in the hosting panel (SSH Keys) |
| `the host key of ... does not match the known_hosts entry` | The server host key changed | Update `SSH_KNOWN_HOSTS` |
| `the deploy host ... did not answer after 3 attempts` | The server did not answer (network or host down) | Retry the release; the check already retries three times on its own |

Only an unreachable server is retried: a timeout or a refused connection is
attempted three times with an exponential backoff of 10s, 20s and 40s. A
rejected key or a host key mismatch fails immediately, because retrying cannot
fix either one.

The script is covered by `.github/scripts/ssh-preflight.test.sh`, which runs on
every workflow run, pull requests and releases, in the `workflow_scripts` job: it replaces `ssh` with a stub
that reproduces each failure and asserts the message, the retry count and the
exit code.

### Trigger a deploy

The pipeline runs only when a tag matching `v*.*.*` is created:

```bash
git checkout main
git pull origin main
git tag v0.2.0
git push origin v0.2.0
```

View the workflow run at: **GitHub → Actions**

### SSH key preflight

Before anything is built, the `ssh_preflight` job checks that the deploy key
is actually authorized on the server: the secret is not empty, it is a valid
private key, and the host accepts it. A missing or unauthorized key fails in
seconds with a message that says what to do, instead of failing at the end of
the deploy. The npm publish does not depend on that job, so publishing the
package is not blocked by it.

To authorize it, add the **public** key of `SSH_PRIVATE_KEY` to the hosting
panel (SSH keys of the deploy user) and make sure `SSH_KNOWN_HOSTS` holds the
matching host key entry.

### Validation deploys (dryrun)

To exercise the pipeline end-to-end against the real server without polluting
release history, push a tag with the `-dryrun.N` suffix:

```bash
git tag -a v0.0.0-dryrun.1 -m "dryrun: validate CI changes against server"
git push origin v0.0.0-dryrun.1
# ... watch pipeline, verify behaviour ...
git tag -d v0.0.0-dryrun.1
git push origin :refs/tags/v0.0.0-dryrun.1
```

The pipeline accepts `vX.Y.Z`, `vX.Y.Z-alpha.N`, `vX.Y.Z-beta.N`,
`vX.Y.Z-rc.N`, and `vX.Y.Z-dryrun.N`. Anything else is ignored.

### Pipeline stages explained

| Stage | Job | Command | Description |
|-------|-----|---------|-------------|
| gate | `release_gate` | bash | Validates the tag against the semver pattern; nothing else runs unless it is a valid release tag |
| `lint` | `lint` | `pnpm check` | Biome + pipe check in markdown |
| `test` | `test` | `pnpm test` | Unit tests with Vitest |
| `build` | `build` | `pnpm build` | Builds library + docs |
| preflight | `ssh_preflight` | `ssh-preflight.sh` | Checks the deploy key against the server before anything is published |
| scripts | `workflow_scripts` | `ssh-preflight.test.sh` | Runs the 23-case preflight test suite on every workflow run |
| `deploy` | `deploy_docs` | `tar + scp + ssh` | Packages, uploads and extracts docs on server (`environment: production`) |
| rollback | `rollback` | workflow_dispatch | Rebuilds and redeploys the previous tag, or the tag given as input |
| publish | `publish_npm` | `npm publish --provenance --access public` | Publishes the library to npm with trusted publishing (OIDC) |

```text
[Create tag v*.*.*] → release_gate → lint → test → build → deploy_docs → publish_npm
[Every run]         → workflow_scripts
[workflow_dispatch] → rollback
```

If **lint** or **test** fail, the pipeline stops and nothing is deployed.

The workflow runs on `pull_request`, on `v*.*.*` tags and on `workflow_dispatch`.
Runs are grouped by workflow and ref with `cancel-in-progress: true`, so a new
push to the same branch cancels the previous run, and the build artifact is
kept for one day.

---

## Manual deploy (without CI)

For deploying from your local machine without the CI pipeline.

### Requirements (manual)

- **Node 24** (see `mise.toml`)
- **pnpm 11.3.0** (`corepack enable && corepack prepare pnpm@11.3.0 --activate`)
- **SSH access** to the target server (public key added to `authorized_keys`)
- **Know** the server host, port, user, and path for the docs

### Step by step

```bash
# 1. Install dependencies
pnpm install --frozen-lockfile

# 2. Build the library first (docs depend on it)
pnpm --filter @dowardev/herdrate-vue build

# 3. Build the docs
pnpm --filter herdrate-docs docs:build

# 4. Package docs
tar czvf dist.tar.gz -C docs/.vitepress/dist .

# 5. Upload to server (replace <…> with your values)
scp -P <SSH_PORT> dist.tar.gz <SSH_USER>@<SSH_HOST>:<DEPLOY_PATH_DOCS>

# 6. Extract on server
ssh -p <SSH_PORT> <SSH_USER>@<SSH_HOST> \
  "cd <DEPLOY_PATH_DOCS> && tar xzvf dist.tar.gz && rm dist.tar.gz"
```

### Local preview (optional)

```bash
pnpm docs:dev
# Opens at http://localhost:5173
```

---

## Local verification

Before deploying (by any method), verify everything works:

```bash
# Tests
pnpm test

# Lint + format
pnpm lint
pnpm check

# Full build (library + docs)
pnpm build

# Docs preview (optional)
pnpm docs:dev
```

---

## Publish the library to npm

The `@dowardev/herdrate-vue` library is published by the pipeline, in the
`publish_npm` job, on the same valid release tag that deploys the docs. The
job downloads the artifact that `build` already produced and tested, so it
never recompiles the library.

Before publishing it asks the registry whether that version already exists;
if it does, the job skips the publication instead of failing. The publication
runs with `npm publish --provenance --access public`, and the provenance
statement is signed by GitHub Actions through OIDC (trusted publishing).

The manual path below is the fallback, for publishing outside a release tag:

```bash
# 1. Build the library (if not already built)
pnpm --filter @dowardev/herdrate-vue build

# 2. Publish to npm
cd packages/vue
npm publish
```

### Trusted publishing (the normal path)

The job publishes with trusted publishing, so the release is authorized by
the workflow itself and nothing has to be stored in the repository. Setting
it up for this package is a one-time step on npmjs.com; npm documents it in
[Trusted publishers](https://docs.npmjs.com/trusted-publishers). The
repository, the workflow file (`release.yml`) and the environment are the
values npm asks for.

Leave the environment field empty: the publish job does not declare one. Only
the deploy and rollback jobs use a GitHub environment, and npm matches the
trusted publisher against the environment of the job that asks for the token,
so naming an environment the publish job never declares makes the publication
fail.

### The fallback path

If trusted publishing is not configured, the job falls back to the
`NPM_TOKEN` repository secret, and a registry credential is only needed in
that case. The job warns when the secret is missing and the publication fails
with a clear message instead of failing silently.

### Requirements (npm)

- An account at [npmjs.com](https://npmjs.com)
- Either trusted publishing configured for this repository and workflow, or
  a logged-in session with publish permissions for `@dowardev/herdrate-vue`

---

## Rollback

### Roll back from the Actions tab

The `rollback` job runs on `workflow_dispatch`, in the `production`
environment. It rebuilds a previous tag and redeploys it, running the same
preflight and deploy steps as a release.

- **Actions → Release → Run workflow**
- **tag**: optional. Leave it empty and the job resolves the previous `v*` tag
  automatically (the second newest by version order). Set it to rebuild a
  specific tag.

### Revert deployed docs

```bash
# Option 1: Push a tag with the previous stable version
git tag v0.1.0
git push origin v0.1.0

# Option 2: Restore manually on the server
ssh -p <SSH_PORT> <SSH_USER>@<SSH_HOST>
cd <DEPLOY_PATH_DOCS>
# Replace with a backup if available
```

### Delete a tag (does not revert the deploy)

```bash
git tag -d v0.2.0
git push origin --delete v0.2.0
```

> This prevents the pipeline from triggering again, but does not undo
> the last deploy on the server.

---

## Troubleshooting

| Problem | Likely cause | Solution |
|---------|--------------|----------|
| Pipeline does not run on push | Tag does not match `v*.*.*` | Verify: `git tag -l` and that it starts with `v` |
| `SSH_PRIVATE_KEY` does not work | Key not loaded correctly | Verify the variable has the full key value |
| `ssh: handshake failed` | Host key mismatch or wrong port | Check `SSH_HOST` and `SSH_PORT` |
| `Permission denied (publickey)` | Key not authorized on server | Add the public key to `authorized_keys` |
| `pnpm install --frozen-lockfile` fails | Lockfile not up to date | Run `pnpm install` locally and commit `pnpm-lock.yaml` |
| Deployed docs look empty/broken | `DEPLOY_PATH_DOCS` does not exist on server | Create the directory or verify the path |
