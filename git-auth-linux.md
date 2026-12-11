# Git Authentication, Commit Signing and Tokens on Linux

Technical setup for one Linux workstation (Pop!_OS or any Debian or Ubuntu based distribution) that uses several GitHub and GitLab accounts at the same time.

| Concern | How it is handled |
|---|---|
| Clone, pull and push | SSH, with one key per account |
| Which key is used | The org/owner in the remote URL, through `url.insteadOf` |
| Commit name and email | The org/owner in the remote URL, through `includeIf hasconfig` |
| Commit signing | SSH signing with the account's key (GPG where an org requires it) |
| Per-repo exceptions | Repo-local git config, which overrides all global config |
| API and package tokens | Stored in the system keyring, loaded into a terminal only when needed (`load-gh-tk`) |
| Docker and Compose | BuildKit or Compose secrets, never `ARG` or `ENV` |

**Requires:** Git 2.36+, OpenSSH 8.9+, gh 2.40+.

> **Tested on:** Pop!_OS 26.04 LTS (COSMIC desktop) with Git 2.53, OpenSSH 10.2, gh 2.46, Docker 29.10 and Docker Compose 5.8.
> It should work the same on Ubuntu, Debian and other distributions with the versions above. Package names in `apt install` commands may differ on non-Debian distributions.

---

## Before you start: replace the author's values

This guide uses the author's real values so the commands are copy-ready. **Replace them with your own** everywhere they appear:

| Value in this guide | Replace with | Where to find yours |
|---|---|---|
| `malwazan` | your GitHub username | your GitHub profile URL |
| `40620222+malwazan@users.noreply.github.com` | your GitHub noreply email | GitHub → Settings → Emails (tick "Keep my email addresses private") |
| `Muhammad Alwazan` | your name | — |

`acme` (`you-acme`, `acme-corp`, `you@acme.com`) and `client` (`you-client`, `client-group`, `you@client.com`) are **example** accounts. Replace them with your real work and client accounts, or leave those parts out.

The personal commit email is GitHub's noreply address. It keeps your real email out of public commit history, and commits made with it still count as yours.

## Example values

| Profile | Account | Orgs / owners | Email | Key |
|---|---|---|---|---|
| `personal` | GitHub `malwazan` | everything else on github.com | `40620222+malwazan@users.noreply.github.com` | `~/.ssh/github_personal` |
| `acme` | GitHub `you-acme` | `acme-corp` | `you@acme.com` | `~/.ssh/github_acme` |
| `client` | GitLab `you-client` | `client-group` | `you@client.com` | `~/.ssh/gitlab_client` |

---

## 1. Keyring and ssh-agent

### 1.1 Keyring (Secret Service)

The keyring is encrypted storage that gh, secret-tool and the Docker credential helper all use.

```bash
sudo apt install -y gnome-keyring libsecret-tools seahorse
```

Log out and back in, then test it:

```bash
printf probe | secret-tool store --label=probe service probe account probe
secret-tool lookup service probe account probe && echo " <- keyring OK"
secret-tool clear service probe account probe
```

### 1.2 ssh-agent

```bash
ssh-add -l
```

- If you see "The agent has no identities" or a list of keys, the agent is running. Skip to section 2.
- If you see "Could not open a connection", create a user service:

```bash
mkdir -p ~/.config/systemd/user ~/.config/environment.d

cat > ~/.config/systemd/user/ssh-agent.service <<'EOF'
[Unit]
Description=SSH key agent

[Service]
Type=simple
Environment=SSH_AUTH_SOCK=%t/ssh-agent.socket
ExecStart=/usr/bin/ssh-agent -D -a $SSH_AUTH_SOCK

[Install]
WantedBy=default.target
EOF

echo 'SSH_AUTH_SOCK=${XDG_RUNTIME_DIR}/ssh-agent.socket' > ~/.config/environment.d/ssh-agent.conf
systemctl --user daemon-reload
systemctl --user enable --now ssh-agent
```

Log out and back in.

---

## 2. SSH keys (one per account)

### 2.1 Generate the keys

```bash
ssh-keygen -t ed25519 -a 100 -f ~/.ssh/github_personal -C "malwazan@$(hostname)"
ssh-keygen -t ed25519 -a 100 -f ~/.ssh/github_acme     -C "you-acme@$(hostname)"
ssh-keygen -t ed25519 -a 100 -f ~/.ssh/gitlab_client   -C "you-client@$(hostname)"
chmod 600 ~/.ssh/github_personal ~/.ssh/github_acme ~/.ssh/gitlab_client
```

- `-C "malwazan@$(hostname)"` is only a label stored inside the public key. It is not used for authentication. The shell replaces `$(hostname)` with this machine's name (run `hostname` to see it), so the label reads something like `malwazan@pop-os`. On GitHub's key list, the label shows which account and which machine each key belongs to.
- `-f` sets the key's file name. `-a 100` makes the passphrase harder to brute-force.

Give every key a passphrase. The agent caches it, so you type it once per login.

### 2.2 Register each public key

Register each `.pub` file on its own account, **twice**: once as an Authentication key and once as a Signing key.

- **GitHub:** Settings → SSH and GPG keys → New SSH key. Add the key with Key type "Authentication Key", then add it again with "Signing Key". If the org uses SSO, click **Configure SSO** next to the key and authorize it.
- **GitLab:** Preferences → SSH Keys, with Usage type "Authentication & Signing".

The commit email of each account must also be a **verified** email on that account (Settings → Emails). Otherwise signed commits show as "Unverified".

### 2.3 Create `~/.ssh/config`

Each account gets a host alias:

```sshconfig
# GitHub personal (default for github.com)
Host github.com
    HostName github.com
    User git
    IdentityFile ~/.ssh/github_personal

# GitHub work account
Host github-acme
    HostName github.com
    User git
    IdentityFile ~/.ssh/github_acme

# GitLab client account
Host gitlab.com
    HostName gitlab.com
    User git
    IdentityFile ~/.ssh/gitlab_client

# Defaults (keep last)
Host *
    IdentitiesOnly yes
    AddKeysToAgent 1h
```

`IdentitiesOnly yes` is required. Without it, ssh offers every key in the agent, and GitHub logs you in as whichever account matches first.

`AddKeysToAgent 1h` keeps a key unlocked in the agent for 1 hour after you enter its passphrase. After that, the next pull, push or signed commit asks for the passphrase again. You don't need to log in to the OS again. If the passphrase prompt has an "Automatically unlock this key whenever I'm logged in" checkbox, leave it unticked: ticking it saves the passphrase in the keyring and cancels the 1-hour limit.

### 2.4 Test each key

```bash
ssh -T git@github.com      # Hi malwazan!
ssh -T git@github-acme     # Hi you-acme!
ssh -T git@gitlab.com      # Welcome to GitLab, @you-client!
```

---

## 3. Git config (chosen by the org in the remote URL)

The org or owner in the remote URL decides two things:

1. **Which SSH key is used.** `url.insteadOf` rewrites `github.com/acme-corp/...` to the `github-acme` alias.
2. **Which name, email and signing key are used.** `includeIf "hasconfig:remote.*.url:..."` loads that account's profile.

You keep cloning normal URLs, either HTTPS or SSH form.

### 3.1 Profiles: one file per account

```bash
mkdir -p ~/.config/git
```

`~/.config/git/personal.gitconfig`

```ini
[user]
    email = 40620222+malwazan@users.noreply.github.com
    signingKey = ~/.ssh/github_personal.pub
```

`~/.config/git/acme.gitconfig`

```ini
[user]
    email = you@acme.com
    signingKey = ~/.ssh/github_acme.pub
```

`~/.config/git/client.gitconfig`

```ini
[user]
    email = you@client.com
    signingKey = ~/.ssh/gitlab_client.pub
```

### 3.2 Global `~/.gitconfig`

```ini
[user]
    name = Muhammad Alwazan
    # No global email on purpose. If no profile matches the repo,
    # git refuses to commit instead of using the wrong identity.
    useConfigOnly = true

[init]
    defaultBranch = main

# ---------- Signing (section 4) ----------
[gpg]
    format = ssh
[gpg "ssh"]
    allowedSignersFile = ~/.config/git/allowed_signers
[commit]
    gpgSign = true
[tag]
    gpgSign = true

# ---------- SSH key routing by org ----------
# acme-corp repos use the work key
[url "git@github-acme:acme-corp/"]
    insteadOf = git@github.com:acme-corp/
    insteadOf = https://github.com/acme-corp/
# all other GitHub HTTPS URLs use SSH with the default (personal) key
[url "git@github.com:"]
    insteadOf = https://github.com/

# ---------- Identity by org ----------
# Order matters: the general rule comes first, specific orgs after (last match wins).
[includeIf "hasconfig:remote.*.url:git@github.com:*/**"]
    path = ~/.config/git/personal.gitconfig
[includeIf "hasconfig:remote.*.url:https://github.com/**"]
    path = ~/.config/git/personal.gitconfig

[includeIf "hasconfig:remote.*.url:git@github.com:acme-corp/**"]
    path = ~/.config/git/acme.gitconfig
[includeIf "hasconfig:remote.*.url:https://github.com/acme-corp/**"]
    path = ~/.config/git/acme.gitconfig
[includeIf "hasconfig:remote.*.url:git@github-acme:*/**"]
    path = ~/.config/git/acme.gitconfig

[includeIf "hasconfig:remote.*.url:git@gitlab.com:client-group/**"]
    path = ~/.config/git/client.gitconfig
[includeIf "hasconfig:remote.*.url:https://gitlab.com/client-group/**"]
    path = ~/.config/git/client.gitconfig
```

To add another org to an account, add one `insteadOf` pair and its `includeIf` lines.

`hasconfig` matches the URL as stored in `.git/config`, before any `insteadOf` rewrite. That is why each org has rules for both the HTTPS and the SSH form.

### 3.3 Check a repo

```bash
git clone https://github.com/acme-corp/api.git
cd api
git config user.email                # you@acme.com
git ls-remote --get-url origin       # git@github-acme:acme-corp/api.git
```

---

## 4. Commit signing

### 4.1 SSH signing (default)

Section 3.2 already turns signing on for every commit and tag (`gpg.format = ssh`, `commit.gpgSign = true`). Each profile supplies its own `signingKey`. The only remaining step is the allowed signers file, which lets git verify your signatures locally:

One line per account in the format `<email> <public key>`. Run one line per key you have:

```bash
sed 's/^/40620222+malwazan@users.noreply.github.com /' ~/.ssh/github_personal.pub >  ~/.config/git/allowed_signers
sed 's/^/you@acme.com /'                               ~/.ssh/github_acme.pub     >> ~/.config/git/allowed_signers
sed 's/^/you@client.com /'                             ~/.ssh/gitlab_client.pub   >> ~/.config/git/allowed_signers
```

Check that the file is clean: `cat -A ~/.config/git/allowed_signers`. Each line should start with the email and end with `$`. If a line starts with something like `^[]633;...`, VS Code's integrated terminal wrote hidden codes into the file. Run the commands again in a regular terminal.

Test it:

```bash
git commit --allow-empty -m "test signing"
git log --show-signature -1      # Good "git" signature for you@acme.com
```

After you push, the commit should show **Verified** on GitHub or GitLab.

### 4.2 GPG signing (only for an org that requires it)

```bash
sudo apt install -y gnupg pinentry-gnome3
echo 'export GPG_TTY=$(tty)' >> ~/.bashrc

# One key per account. The UID email must equal that account's commit email.
gpg --quick-generate-key "Muhammad Alwazan <you@acme.com>" ed25519 sign 2y

gpg --list-secret-keys --keyid-format=long you@acme.com   # copy the key ID after "ed25519/"
gpg --armor --export <KEYID>   # paste into GitHub → Settings → SSH and GPG keys → New GPG key
```

Switch only that profile to GPG. Every other profile keeps SSH signing.

`~/.config/git/acme.gitconfig`

```ini
[user]
    email = you@acme.com
    signingKey = <KEYID>
[gpg]
    format = openpgp
```

---

## 5. Per-repo override

Repo-local config (`.git/config`) is read after global config, so it **takes precedence over everything in section 3**. Use it for one-off repos that don't follow the org rules.

### Option A: apply an existing profile to this repo

```bash
cd some-repo
git config --local include.path ~/.config/git/acme.gitconfig          # identity + signing key
git remote set-url origin git@github-acme:some-owner/some-repo.git    # SSH key
```

### Option B: set individual values

```bash
git config --local user.email   you@acme.com
git config --local user.signingKey ~/.ssh/github_acme.pub
git config --local core.sshCommand "ssh -i ~/.ssh/github_acme -o IdentitiesOnly=yes"
```

`core.sshCommand` forces the SSH key for this repo even if the remote URL is a plain `git@github.com:...`.

### Check what is in effect and where each value comes from

```bash
git config --show-origin --show-scope user.email
git config --show-origin --show-scope user.signingKey
git ls-remote --get-url origin
```

### Undo the override

```bash
git config --local --unset include.path
git config --local --unset core.sshCommand
```

---

## 6. Tokens (npm packages, ghcr, API)

SSH keys only work for git itself. Private npm packages (`npm.pkg.github.com`), ghcr.io images and the GitHub API need a **token**.

| Before | After |
|---|---|
| `export GITHUB_TOKEN=ghp_...` in `~/.bashrc`: every terminal, process and container always has it, and the token sits in a plain file | The token is stored encrypted in the keyring. You load it into **the one terminal** where you need it with `load-gh-tk malwazan` |

How it works:

```
keyring ──(gh auth token)──▶ load-gh-tk ──▶ GITHUB_TOKEN in this terminal
                                                 └▶ docker compose ──▶ container ──▶ pnpm reads .npmrc
```

Other terminals don't have it. It is gone when you run `unload-gh-tk` or close the terminal.

### 6.1 Install gh and log in (one time)

```bash
sudo apt install gh
gh --version        # needs 2.40+ for multiple accounts
```

Log in once per GitHub account. `read:packages` gives the token permission to download private packages and images:

```bash
gh auth login --hostname github.com --git-protocol ssh --web --scopes read:packages
```

If it asks **"Upload your SSH public key to your GitHub account?"**, choose **Skip**. The key was already added in section 2.2. Newer gh versions accept `--skip-ssh-key` to skip this question.

The command prints a one-time code and opens the browser. Sign in as **malwazan**, enter the code, and approve.

If the org that owns the packages uses SSO, click **Authorize** next to that org on the same approval page.

For a second account, run the same command again and sign in as that account (use a private browser window).

Check where the token is stored:

```bash
gh auth status
#   ✓ Logged in to github.com account malwazan (keyring)    ← must say "keyring"
```

Optional test: this prints the token, so only use it to confirm the login worked:

```bash
gh auth token --user malwazan | cut -c1-4    # prints only "gho_"
```

Managing scopes (what the token may do). Login always includes `repo` (read **and write** to all your repos), `read:org` and `gist`. `--scopes` adds extra ones:

```bash
# Show current scopes (see the "Token scopes:" line)
gh auth status

# Scopes are changed on the ACTIVE account, so switch to it first
gh auth switch --user malwazan

# Allow publishing packages / pushing images to ghcr.io (includes read:packages)
gh auth refresh -h github.com -s write:packages

# Allow pushing changes to GitHub Actions workflow files (.github/workflows/)
gh auth refresh -h github.com -s workflow

# Add several at once
gh auth refresh -h github.com -s write:packages,workflow,delete:packages

# Remove a scope
gh auth refresh -h github.com -r delete:packages

# Request extra scopes in the first login instead
gh auth login --hostname github.com --git-protocol ssh --web --scopes read:packages,workflow
```

There is no single "all" scope. Add only what you need. Each refresh opens the browser to approve. Afterwards, run `load-gh-tk` again in terminals that hold the old token.

### 6.2 The `load-gh-tk` helper

Save this as `~/.config/bash/gh-token.sh`:

```bash
# load-gh-tk USER [VAR]
#   Export USER's GitHub token into this terminal as VAR (default: GITHUB_TOKEN).
load-gh-tk() {
    local user="${1:?usage: load-gh-tk USER [VAR]}" var="${2:-GITHUB_TOKEN}" value
    value="$(gh auth token --hostname github.com --user "$user")" && [ -n "$value" ] \
        || { echo "load-gh-tk: no token for '$user' (run: gh auth login)" >&2; return 1; }
    export "$var=$value"
    echo "$var loaded ($user) for this terminal" >&2
}

# unload-gh-tk [VAR ...]
#   Remove the variables from this terminal (default: GITHUB_TOKEN).
unload-gh-tk() {
    if [ $# -eq 0 ]; then unset GITHUB_TOKEN; else unset "$@"; fi
}
```

Load it from your shell config, then open a new terminal:

```bash
echo '[ -f ~/.config/bash/gh-token.sh ] && . ~/.config/bash/gh-token.sh' >> ~/.bashrc
```

Usage:

```bash
load-gh-tk malwazan                  # GITHUB_TOKEN = malwazan's token
load-gh-tk malwazan NPM_TOKEN        # same token, variable named NPM_TOKEN
load-gh-tk you-acme ACME_TOKEN       # second account in its own variable
unload-gh-tk                         # remove GITHUB_TOKEN
unload-gh-tk NPM_TOKEN ACME_TOKEN    # remove the others
```

To load several tokens, call it several times with different variable names. Calling it again with the same variable name replaces the previous value.

### 6.3 Example: a docker compose project that needs `GITHUB_TOKEN`

A common setup for projects that use private packages:

`.npmrc` asks for the token through a variable. The token itself is not in the file:

```ini
@your-org:registry=https://npm.pkg.github.com
//npm.pkg.github.com/:_authToken=${GITHUB_TOKEN}
```

The compose file copies `GITHUB_TOKEN` from the shell that runs compose into the container:

```yaml
services:
  app:
    environment:
      GITHUB_TOKEN: ${GITHUB_TOKEN:-}
    command: sh -c "pnpm install && pnpm run dev"
```

The container runs `pnpm install`, which replaces `${GITHUB_TOKEN}` in `.npmrc` and downloads the `@your-org/*` packages.

So the token only has to be present **in the terminal that runs docker compose**:

```bash
load-gh-tk malwazan
docker compose up -d
docker compose run --rm app pnpm install
docker compose exec -e GITHUB_TOKEN app pnpm add some-pkg
```

- `exec` doesn't pick up the variable by itself. `-e GITHUB_TOKEN` passes the current value through.
- If the project wraps compose in a script such as `./dev`, the same applies: run `load-gh-tk malwazan`, then `./dev up`.
- Without Docker it works the same way: `load-gh-tk malwazan`, then `pnpm install`.

Things to know:

- **The running container keeps its copy of the token.** It stays in the container's environment until the container is removed (`docker inspect` shows it), because the compose file passes it as `environment:`. To keep it out of the container entirely, use Compose secrets instead (section 7.3).
- **`docker compose restart` reuses the old token.** A container keeps the environment it was created with. After logging in again, run `load-gh-tk malwazan`, then recreate it with `docker compose up -d --force-recreate`.
- **A 401 or 403 from `npm.pkg.github.com` means a permission problem.** The token lacks `read:packages`, or SSO isn't authorized for the org. Fix it with `gh auth refresh -h github.com -s read:packages`, then authorize SSO in the browser.

---

## 7. Docker and Docker Compose

The rules:

- The token is never put in `ARG` or `ENV`, never written to a file inside the image, and never typed into the compose file.
- **At build time** it reaches the build through a BuildKit secret mount, which exists only during that one `RUN` step.
- **At run time** it is a Compose secret: a file at `/run/secrets/<name>`, which does not show up in `docker inspect`.

### 7.1 `.npmrc` (commit it; it contains no secret)

```ini
@your-org:registry=https://npm.pkg.github.com
//npm.pkg.github.com/:_authToken=${GITHUB_TOKEN}
```

npm reads `GITHUB_TOKEN` from the environment when it runs. This is the same `.npmrc` as in section 6.3.

### 7.2 Dockerfile (Next.js example)

```dockerfile
# syntax=docker/dockerfile:1
FROM node:22-alpine AS deps
WORKDIR /app
COPY package.json package-lock.json .npmrc ./
RUN --mount=type=secret,id=github_token,env=GITHUB_TOKEN \
    npm ci

FROM node:22-alpine AS build
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .
RUN npm run build
# ... runtime stage as usual (no .npmrc, no token)
```

### 7.3 `compose.yaml`

```yaml
services:
  web:
    build:
      context: .
      secrets: [github_token]   # for RUN --mount=type=secret,id=github_token
    secrets: [github_token]     # runtime: /run/secrets/github_token (only if needed)

secrets:
  github_token:
    environment: GITHUB_TOKEN   # read from the shell that runs docker compose
```

Run it:

```bash
load-gh-tk malwazan
docker compose up --build
```

If the container itself runs `npm install` at startup, read the token from the file in the entrypoint:

```sh
#!/bin/sh
set -e
[ -f /run/secrets/github_token ] && export GITHUB_TOKEN="$(cat /run/secrets/github_token)"
npm install
unset GITHUB_TOKEN
exec "$@"
```

### 7.4 Pulling private images (ghcr.io): store the login in the keyring

Plain `docker login` saves the token in `~/.docker/config.json` in readable form. Use the credential helper instead:

```bash
sudo apt install -y golang-docker-credential-helpers
```

`~/.docker/config.json`

```json
{ "credsStore": "secretservice" }
```

Log in:

```bash
gh auth token --user you-acme | docker login ghcr.io -u you-acme --password-stdin
```

Docker keeps one login per registry host. If two accounts both need ghcr.io, give the second account its own Docker config directory:

```bash
DOCKER_CONFIG=~/.docker-acme docker login ghcr.io ...
DOCKER_CONFIG=~/.docker-acme docker compose pull
```

---

## 8. Adding a new account or org

1. Create a key: `ssh-keygen -t ed25519 -f ~/.ssh/<host>_<acct> -C "<acct>@$(hostname)"`.
2. Register the `.pub` file as an **Authentication** key and again as a **Signing** key, then Configure SSO if the org uses it.
3. Add a `Host <alias>` block to `~/.ssh/config`.
4. Create `~/.config/git/<acct>.gitconfig` with the account's email and signingKey.
5. In `~/.gitconfig`, add the `url.insteadOf` pair and the `includeIf hasconfig` lines for each org.
6. Add a line to `~/.config/git/allowed_signers`.
7. Log in with `gh auth login` (section 6.1). After that, `load-gh-tk <user>` works for the new account.
8. Test:

```bash
ssh -T git@<alias>
# then clone a repo of that org and run:
git config user.email
git commit --allow-empty -m test && git log --show-signature -1
```

---

## 9. Troubleshooting

| Symptom | Check |
|---|---|
| `Repository not found` / `Permission denied (publickey)` | `git ls-remote --get-url origin` should show the right alias. `ssh -T git@<alias>` should greet the right account. Is the key SSO-authorized? |
| Commit shows **Unverified** | Is the key added as a *Signing* key on the right account? Is the commit email verified on that account? |
| `no email was given and auto-detection is disabled` | No profile matched this remote. Add an `includeIf` rule, or set a per-repo override (section 5). |
| Wrong identity on the last commit | Fix the config, then run `git commit --amend --reset-author --no-edit`. |
| `gpg failed to sign the data` | `export GPG_TTY=$(tty); gpgconf --kill gpg-agent` |
| `gh auth status` shows the token is not in the keyring | The keyring isn't running (section 1.1). Run `gh auth logout`, then log in again. |
| npm 401/403 from `npm.pkg.github.com` | Run `load-gh-tk <user>` first (use the variable name your `.npmrc` expects). The token needs `read:packages` and SSO authorization. |
