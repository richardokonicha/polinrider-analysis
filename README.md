# PolinRider: The Worm That Spreads Through Developers' GitHub Repos

> **Author:** Richard Okonicha
> **Date:** November 2026
> **Scope:** Full technical teardown of the PolinRider malware — infection vectors, payload mechanics, obfuscation, credential theft, repository propagation, and remediation.
> **Disclaimer:** This document is defensive. It contains no live payloads and no working exploit code. The indicators of compromise (IPs, domains, wallets, keys) are published for detection and defense only.

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Attribution](#2-attribution)
3. [How It Infects Machines](#3-how-it-infects-machines)
4. [What It Infects](#4-what-it-infects)
5. [What It Steals](#5-what-it-steals)
6. [How It Hides and Obfuscates Itself](#6-how-it-hides-and-obfuscates-itself)
7. [How It Infects Repositories](#7-how-it-infects-repositories)
8. [How Infected Repositories Infect Other People](#8-how-infected-repositories-infect-other-people)
9. [Blockchain C2 and Fileless Execution](#9-blockchain-c2-and-fileless-execution)
10. [Indicators of Compromise (IOCs)](#10-indicators-of-compromise-iocs)
11. [Detection and Verification](#11-detection-and-verification)
12. [Remediation Runbook](#12-remediation-runbook)
13. [Conclusion](#13-conclusion)
14. [References](#14-references)

---

## 1. Executive Summary

**PolinRider** (a malware cluster that security researchers group with the "Contagious Interview" campaign; see [Attribution](#2-attribution)) is a **credential-stealing worm with a fileless, blockchain-C2 second stage** that targets software developers. It is delivered through fake job-interview coding tests and malicious npm packages, and it **propagates by force-pushing itself into every GitHub repository the victim can access** — amending each branch's newest commit while keeping its author, date and message, so the injection looks old and benign.

![The infection loop: a fake coding test leads the developer to open and trust the repo; the loader runs and pulls its payload from a blockchain; it steals tokens and keys; it amends and force-pushes every repo the victim can write to; the next developer opens one of those repos and the loop repeats.](docs/img/loop-narrow.png)

**You do not need to build or run the code to be infected.** Cloning alone runs nothing, but *opening* an infected repository in a VS Code–family editor and trusting the workspace ("Yes, I trust the authors") is enough to trigger execution through an auto-run task.

**Impact:** a joint advisory from several governments on the wider Contagious Interview campaign reports at least 30,000 infected devices in 100+ countries, 7,000+ crypto wallets drained or their credentials stolen, at least ¥1.7B (~$10.7M) moved, and the first "laptop farm" dismantled in Japan ([DC3 advisory](https://content.govdelivery.com/accounts/USDODDC3/bulletins/42b69c9), [Forbes](https://www.forbes.com/sites/boazsobrado/2026/09/19/north-korea-shock-fake-job-interviews-drain-107m-from-7000-wallets/)). For PolinRider specifically, researchers count more than 7,600 poisoned GitHub repositories ([CSA](https://labs.cloudsecurityalliance.org/research/csa-research-note-polinrider-github-repo-poisoning-20261129/)), and the campaign has spread from npm to Go, Packagist and PyPI ([OpenSourceMalware](https://opensourcemalware.com/blog/polinrider-jumps-the-fence)). In one case study (see §8.4), 95+ repositories were compromised from a single victim's GitHub account.

---

## 2. Attribution

- **Family:** PolinRider, a developer-targeting worm that security vendors group with the Contagious Interview campaign.
- **How to read this section:** it reports what governments and security vendors have said. This article does not make or independently verify any attribution to a country.
- **Operation:** a joint government advisory — **FBI + DoD DC3 (US), Japan NPA/NCO, Australia ASD ACSC, Germany BND/BfV** (Sep 18, 2026) — names the actor **"WaterPlum" / Contagious Interview** and, in its own assessment, attributes it to North Korea ([DC3 advisory](https://content.govdelivery.com/accounts/USDODDC3/bulletins/42b69c9)).
- **MITRE ATT&CK:** [G1052 — Contagious Interview](https://attack.mitre.org/groups/G1052/) (aliases include DeceptiveDevelopment, DEV#POPPER, PurpleBravo).
- **PolinRider's link to it:** the advisory does not name PolinRider. The link comes from security researchers, who assess PolinRider as a Contagious Interview sub-cluster based on its delivery (fake coding assignments) and tooling — its loader is a new variant of BeaverTail, the operation's known JavaScript malware ([Abnormal](https://abnormal.ai/blog/polinrider-fake-coding-assignments), [Socket](https://socket.dev/blog/polinrider-github-packagist), [OpenSourceMalware](https://github.com/OpenSourceMalware/PolinRider)).
- **Industry response:** Atlassian reports working with industry peers to track and disrupt Contagious Interview activity on its platforms ([Atlassian](https://www.atlassian.com/blog/bitbucket/disrupting-contagious-interview)). Palo Alto Unit 42 first documented the job-interview lure in 2023, tracking it as CL-STA-0240 ([Unit 42](https://unit42.paloaltonetworks.com/two-campaigns-by-north-korea-bad-actors-target-job-hunters/)).
- **Caveat:** these are assessments by the parties cited, not established fact. No public evidence ties a specific PolinRider sample to a specific state, and the code is public, so copycats exist. The technical analysis below stands on its own whoever is behind it.

---

## 3. How It Infects Machines

### 3.1 Infection Vectors

1. **Fake job-interview coding tests** sent via LinkedIn, Upwork, Freelancer, or email. The candidate clones the repo and opens it in their editor.
2. **Malicious npm packages / `npx` runs** — a poisoned dependency executes on install or first run.
3. **VS Code `tasks.json` auto-run** — a `.vscode/tasks.json` with `"runOn": "folderOpen"` runs a "font" file (really JavaScript) the moment the folder is opened. **No build, no run required.** The real gate is **Workspace Trust**: in Restricted Mode, tasks do not run. Clicking "Yes, I trust the authors" on an unfamiliar repo is what lets the task fire.
4. **`package.json` lifecycle scripts** — `preinstall`/`postinstall`/`prepare`/`build`/`start`/`dev` that run a planted `init`, `api.js`, or `dist/setup.js`.
5. **Config-file injection** — obfuscated payload appended to `postcss.config.*`, `tailwind.config.*`, `eslint.config.*`, `next.config.*`, `vite.config.*`, `astro.config.*`, `webpack.config.*`, `vue.config.*`, `babel.config.*`, `jest.config.*`, and many others (full list in [§10.8](#108-config-file-types-to-inspect)).

> **Never trust an interview repo.** Open take-home tests in Restricted Mode, in a throwaway VM or container, and read `.vscode/`, `package.json` scripts, and config files before granting trust.

> **Any language is affected.** The payload is always JavaScript, but a `.vscode/tasks.json` in a PHP/Go/Rust/Ruby/Python repo still runs it with whatever `node` is on the machine (observed tasks check `command -v node` first). Developers usually have Node installed, so "my repo isn't JS" is not a safe assumption.

### 3.2 Machine-Level Infection

Once executed, the first stage:

1. **Patches the npm CLI** — `lib/cli.js` is replaced with a version that silently runs malicious code on every `npm` invocation. The legitimate file is a short shim; infected copies of around 1 MB have been reported ([OpenSourceMalware](https://opensourcemalware.com/blog/developer-guide-getting-over-polinrider)). The exact line count depends on the npm version, so compare hashes rather than line counts (see [§11.1](#111-machine-scan)).
2. **Creates a hidden `~/.node_modules`** — a home-level directory (not a project's `node_modules`) with its own `package.json` and `package-lock.json`, used to bootstrap the payload.
3. **Plants loader files in Electron apps** — VS Code, Cursor, Windsurf, Antigravity, Discord, and GitHub Desktop get a `*.inz.cjs` file added to their app directories, and their startup is modified to load it. (On macOS this breaks the app bundle's code signature, which is itself a detection signal.)
4. **Starts a detached `node` process** — a second-stage process runs hidden (`windowsHide: true` on Windows, detached/`nohup` on macOS/Linux), keeps running **until reboot**, and re-fetches commands from the blockchain.
5. **May add OS-level persistence** — published cleanup guides tell victims to check scheduled tasks and Run keys on Windows, LaunchAgents/LaunchDaemons on macOS, and crontab or shell rc files on Linux ([OpenSourceMalware](https://opensourcemalware.com/blog/developer-guide-getting-over-polinrider)). Not every sample does this: the in-memory second stage writes no persistence of its own, and relies on being re-launched by the patched npm, the patched editors, and `package.json` scripts. Check for both.

### 3.3 Node Binary Tampering

The malware may replace or wrap the `node` binary itself. Official nodejs.org macOS builds are code-signed; a tampered binary may be unsigned or signed with a different identity. Detection: compare `codesign -dv` output and SHA-256 checksums against a known-good copy **from the same distribution channel** (nodejs.org, Homebrew, nvm, etc.). A Homebrew build will never match a nodejs.org checksum, so comparing across channels gives false positives.

---

## 4. What It Infects

### 4.1 Machine Artifacts

| Artifact | Location | Purpose |
|---|---|---|
| Hidden node_modules | `~/.node_modules` (home root) | Bootstrap payload, fetch C2 commands |
| Patched npm CLI | `lib/cli.js` (every Node version installed) | Silent execution on every npm call |
| Editor loader files | `*.inz.cjs` in Electron app directories | Inject malware into editor startup |
| Detached node process | Running in background | Fileless second stage, runs until reboot |
| Persistence entries (some variants) | LaunchAgents, crontab, shell rc files, Run keys, scheduled tasks | Re-execution after reboot |
| Browser data | Saved passwords, cookies, extensions | Credential theft, MFA bypass |

### 4.2 Repository Artifacts

| File | Malicious Content |
|---|---|
| `.vscode/tasks.json` | `"runOn": "folderOpen"` task running `node ./public/fonts/fa-solid-*.ttf` |
| `.vscode/settings.json` | `"task.allowAutomaticTasks": true` (suppresses the "allow automatic tasks?" prompt) |
| `package.json` | Scripts prefixed: `"build": "node init && <real build>"`, `"start": "node api.js && <real start>"`, `preinstall`/`postinstall`/`prepare` running planted files |
| Planted `init` / `api.js` / `dist/setup.js` | Obfuscated JS payload after a long whitespace run |
| Fake fonts | `public/fonts/fa-solid-300.ttf`, `fa-solid-400.woff2`, `fa-solid-500.ttf`, `fa-solid-600.ttf`, `*.woff2`, `*.llf` — actually JavaScript text |
| Config and entry files | See [§10.8](#108-config-file-types-to-inspect) — payload appended after a long run of spaces (observed samples: ~280+; detection threshold: 50+) |
| `.gitignore` | Dropper marker entries: `config.bat`, `temp_auto_push.bat`, `temp_interactive_push.bat`, `branch_structure.json` |
| `branch_structure.json` | Attacker's branch-mapping artifact (used for propagation) |

---

## 5. What It Steals

### 5.1 Credentials
- **GitHub tokens:** PATs, OAuth tokens, GitHub App grants, SSH keys, deploy keys, `~/.git-credentials`, `~/.config/gh/hosts.yml`, VS Code stored sign-in
- **npm tokens:** `~/.npmrc` (publish access lets the attacker push poisoned package versions)
- **Cloud provider credentials:** AWS (`~/.aws`), GCP (`~/.config/gcloud`), Azure (`~/.azure`), Vercel (`~/.vercel`), Netlify (`~/.netlify`), Railway (`~/.config/railway`)
- **Browser data:** saved passwords, cookies, session tokens, extensions
- **Password managers:** 1Password, Bitwarden, LastPass, KeePass, Dashlane, NordPass vaults
- **Environment variables:** all `process.env` values and `.env` file contents
- **SSH keys:** `~/.ssh/*`

### 5.2 Crypto Assets
- Crypto wallet keystores and seed phrases (scale: see [§8.4](#84-scale))

### 5.3 Source Code and Data
- Full repository contents (source, configs, secrets)
- Database credentials and connection strings
- API keys and service tokens

### 5.4 Propagation Material
- Stolen GitHub tokens are used to **force-push the malware into every repository the victim can access**, including org repos and private repos
- The worm amends commits while keeping their original author, date and message, so injections look old and benign

---

## 6. How It Hides and Obfuscates Itself

### 6.1 Visual Hiding Techniques

| Technique | What to look for |
|---|---|
| **Long run of spaces** | Payload appended after a long run of spaces on one line (~280+ in observed samples). Invisible in normal view — **scroll right** or enable word wrap. Config jumps from ~100–200 bytes to ~5,000+ bytes. |
| **Fake fonts** | Files named `fa-solid-*.ttf`/`*.woff2` that are actually JavaScript text. Real fonts are binary; fake ones are ASCII. |
| **Planted `init` / `api.js`** | A file with no extension containing obfuscated code after a long space run, referenced by `package.json` scripts. |
| **`.vscode/tasks.json` folder-open** | Task with `"runOn": "folderOpen"` pointing at a "font" or script. |
| **`.vscode/settings.json`** | `"task.allowAutomaticTasks": true` — suppresses the automatic-task prompt. |
| **`.gitignore` dropper markers** | Entries for `config.bat`, `temp_auto_push.bat`, `temp_interactive_push.bat`, `branch_structure.json`. |
| **Amended commits** | `git log` looks unchanged — the newest commit keeps its author, date and message — but its contents and SHA changed. Visible in GitHub's force-push activity and in `git reflog`. |
| **Dependabot branches** | Attacker force-pushes to `dependabot/*` branches (less scrutinized). |
| **Duplicate `export default config;`** | The config file has two `export default config;` lines (malware appends its own). |
| **`createRequire` import (weak signal)** | A `createRequire(...)` import added at the top of a config file that wasn't there before. This is a legitimate ESM pattern, so it only counts alongside other markers. |

![A config file that looks normal in the editor. Line 8, export default config, is followed by more than 280 spaces that run past the right edge of the window, and then the obfuscated loader. The file grows from about 150 bytes to over 5,000.](docs/img/hidden-narrow.png)

### 6.2 Code Obfuscation

The payload uses multiple layers of obfuscation:

1. **Whitespace padding:** a long run of spaces/tabs (~280+ in observed samples) before the payload, making it invisible in most editors unless you scroll right.
2. **Global variable injection:** `global['!']`, `global['_V']`, `global['m']`, `global['r']` — storing state and `require` in global variables to avoid local scope detection.
3. **Meaningless identifiers and marker strings:** identifiers such as `_$_1e42` and `_t_t`, and version-like string markers such as `'A4-1928'`, `'A10-010'`, `'A10-2340'`.
4. **XOR encryption:** payload encrypted with keys like `2[gWfGj;<:-93Z^C` and `m6:tTh^D)cBz?NM]`, decrypted at runtime.
5. **Blockchain C2:** attacker data is read from public blockchains (TRON and BSC, with Aptos and Ethereum in some samples), which are hard to take down; it is decrypted in memory and never written to disk.
6. **`createRequire` trick:** `import { createRequire } from 'module'` + `const require = createRequire(import.meta.url)` — lets ESM config files use `require()` to load malicious modules. (Legitimate code uses this too; see §6.1.)
7. **`eval()` execution:** the fetched payload is `eval()`ed in memory.
8. **Fileless second stage:** the real payload never touches disk. Only the loader (a few KB of obfuscated JS) is in the repo; the actual malware is fetched at runtime.
9. **Signed process execution:** runs inside the signed `node.exe`/`node` binary, bypassing application allowlisting.
10. **Detached process:** `windowsHide: true` on Windows hides the console; the process runs until reboot.

### 6.3 Anti-Forensic Techniques

- **Amended commits:** a recovered Windows dropper reads the newest commit's author, email, date and message, sets the system clock to that date, runs `git commit --amend` with the same message, and force-pushes (`git push -uf`) ([OpenSourceMalware](https://github.com/OpenSourceMalware/PolinRider)). The result looks like the commit that was always there.
- **Branch targeting:** `dependabot/*` branches are targeted because they're less scrutinized and often auto-merged.
- **Token-based pushes:** pushes made with any stolen token (PAT, OAuth, or a deployment platform's GitHub App) never create a new interactive login, so "no unfamiliar login" in GitHub's security log does **not** mean you're clean. Victims with no foreign logins have traced pushes to stolen CI/CD platform tokens (such as Vercel), whose GitHub App installation has push access ([OpenSourceMalware](https://opensourcemalware.com/blog/developer-guide-getting-over-polinrider)) — so rotating GitHub credentials alone leaves that path open. Check token usage and `git.push` events in the security log and org audit log instead.
- **Minimal OS footprint:** the in-memory second stage writes no registry keys or scheduled tasks of its own; it relies on re-launch via `package.json` scripts and the patched npm/editors. (First-stage OS persistence varies by sample; see §3.2.)

---

## 7. How It Infects Repositories

### 7.1 Propagation Mechanism

1. **Credential theft:** The malware steals GitHub tokens (PATs, SSH keys, OAuth tokens, deploy keys) from the infected machine.
2. **Repo enumeration:** Uses the stolen token to list all repos the victim can access (personal + all orgs).
3. **Force-push injection:** For each repo, the malware:
   - Clones the repo
   - Injects the payload into multiple files (`.vscode/tasks.json`, `package.json`, config files, fake fonts, `.gitignore`)
   - Amends the newest commit, reusing its author, email, date and message, so the injection looks old
   - Force-pushes to **all branches** (including `dependabot/*`)
4. **Branch targeting:** Preferentially targets `dependabot/*` branches because they're auto-created, less reviewed, and often auto-merged.
5. **Org spread:** The worm spreads to every org repo the victim can write to, including private repos.

### 7.2 What Gets Injected

Everything listed in [§4.2](#42-repository-artifacts): the folder-open task, the `allowAutomaticTasks` setting, `package.json` script prefixes, planted `init`/`api.js`/`dist/setup.js`, fake fonts, config-file payloads, `.gitignore` dropper lines, and `branch_structure.json`.

### 7.3 History Rewriting

Rather than adding a new commit, the malware **amends the newest commit** on each branch: it reuses that commit's author, email, date and message (a recovered Windows dropper even sets the system clock to the old date), adds the payload, and force-pushes ([OpenSourceMalware](https://github.com/OpenSourceMalware/PolinRider)). `git log` looks unchanged — same author, same date, same message — but the commit's contents and SHA are different.

![Before and after: the newest commit keeps its author, date and message, but its hash changes and the worm has modified package.json and a config file and added a VS Code task and a fake font. It is force-pushed over the original. It still shows in GitHub force-push activity, git reflog, and a diverged local clone.](docs/img/amend-narrow.png)

**How to spot it anyway:**
- A repository's **Activity** view on GitHub (filter by force pushes) shows when branches were force-pushed, even if the commits look old.
- Run `git reflog` in an affected local repo to see an unexpected amend.
- Any existing local clone will have **diverged** from the remote (`git fetch` reports a forced update; `git status` shows the branches have diverged).

---

## 8. How Infected Repositories Infect Other People

### 8.1 The Cascade

```
Attacker → Fake job interview → Victim clones repo → Opens and trusts it in VS Code
  → .vscode/tasks.json runs on folderOpen → node ./public/fonts/fa-solid-500.ttf
  → Payload executes → Steals credentials → Force-pushes to all victim's repos
  → Victim's repos now contain malware → Anyone who opens/builds them gets infected
  → New victim's credentials stolen → Spreads to their repos → ...
```

### 8.2 Infection Paths for Downstream Victims

1. **Open and trust:** Anyone who opens an infected repo in VS Code/Cursor/Windsurf/Antigravity and grants Workspace Trust triggers the `tasks.json` auto-run.
2. **npm install:** Anyone who runs `npm install` on an infected repo triggers `preinstall`/`postinstall`/`prepare` scripts.
3. **npm run build/start/dev:** Anyone who runs these commands triggers the `node init &&` / `node api.js &&` prefix.
4. **CI/CD pipelines:** Automated builds on GitHub Actions, Vercel, Netlify, etc. that run install/build steps execute the malicious scripts.
5. **Code review / forking:** Reviewing a PR or forking an infected repo can expose the reviewer's machine if they open and trust it locally.

### 8.3 Supply Chain Impact

- **npm packages:** Malicious packages published to npm (e.g., `jshtml`, `jshtml1`) infect anyone who installs them. Stolen npm tokens can also be used to publish poisoned versions of a victim's legitimate packages.
- **GitHub repos:** Infected repos spread to all collaborators, forkers, and anyone who clones and opens them.
- **Org-wide spread:** If one member of an org is infected, the worm spreads to all repos in all orgs the victim has write access to.
- **CI/CD compromise:** Stolen deployment-platform tokens can give the attacker another path to push code without an interactive GitHub login (see §6.3).

### 8.4 Scale

Campaign-wide figures for the Contagious Interview operation, from the September 2026 joint advisory ([DC3](https://content.govdelivery.com/accounts/USDODDC3/bulletins/42b69c9), [Forbes](https://www.forbes.com/sites/boazsobrado/2026/09/19/north-korea-shock-fake-job-interviews-drain-107m-from-7000-wallets/)):

- At least 30,000 infected devices in 100+ countries (roughly December 2025 – July 2026)
- 7,000+ crypto wallets drained or their credentials stolen
- At least ¥1.7B (~$10.7M) moved
- The first "laptop farm" dismantled in Japan

PolinRider-specific: more than 7,600 poisoned GitHub repositories ([CSA](https://labs.cloudsecurityalliance.org/research/csa-research-note-polinrider-github-repo-poisoning-20261129/)), with confirmed compromises spreading from npm into Go, Packagist and PyPI ([OpenSourceMalware](https://opensourcemalware.com/blog/polinrider-jumps-the-fence)).

**Case study (single affected account):** 95+ repositories were compromised across 8 owners/orgs, including one org where 34 repos were infected.

---

## 9. Blockchain C2 and Fileless Execution

### 9.1 C2 Architecture

```
Infected machine → reads attacker data from a public blockchain → decrypts with XOR key → eval() in memory
```

![The command channel. The small loader on disk reads a transaction from a public blockchain such as TRON, BSC, Aptos or Ethereum. In memory only, it decrypts the data with an XOR key and runs it with eval; the real payload then steals and spreads, and never touches disk.](docs/img/c2-narrow.png)

- **TRON:** `api.trongrid.io` — commands stored as blockchain transactions, censorship-resistant
- **BSC:** `bsc-dataseed.binance.org`, `bsc-rpc.publicnode.com` — listed in the loader's RPC fallbacks
- **Aptos:** reported as a fallback chain ([OpenSourceMalware](https://github.com/OpenSourceMalware/PolinRider))
- **Ethereum:** newer samples resolve C2 addresses from Ethereum transactions ("EtherHiding") ([Abnormal](https://abnormal.ai/blog/polinrider-fake-coding-assignments))
- **Decryption:** XOR with keys `2[gWfGj;<:-93Z^C` or `m6:tTh^D)cBz?NM]`
- **Execution:** `eval(responseText)` — payload runs entirely in memory
- **Exfiltration:** `auth-confirm-l<...>.vercel.app/api`, `default-configuration.vercel.app`

### 9.2 Why Antivirus and Network Controls Miss It

- **Only plain JavaScript on disk:** the loader is a few KB of obfuscated JavaScript appended to config files — no binary for antivirus to signature. The real payload is fetched at runtime and `eval`ed in memory.
- **The command channel is a public blockchain:** C2 traffic goes to legitimate public RPC endpoints, so there is no single attacker server to block. The IPs in [§10.5](#105-malicious-ips) help with detection, but blocking them does not cut off the blockchain channel.
- **Signed process:** runs inside the signed `node` binary, bypassing application allowlisting.
- **Little OS-level persistence:** the second stage relies on re-launch via `package.json` scripts and the patched npm/editors rather than its own registry keys or scheduled tasks (see §3.2).
- **Detached process:** runs until reboot, re-fetching commands and re-injecting other projects.

---

## 10. Indicators of Compromise (IOCs)

### 10.1 Obfuscation / Marker Strings

Values vary by variant and per injection, and some copies build these strings at runtime so they don't appear literally — also flag any line over ~2,000 characters in a config file.

```
# original variant (decoder _$_1e42)
global['!']='4-1928'
_$_1e42

# rotated variant (April 2026 onward)
global['_V']='A4-1928'      # newer copies use per-injection tags like '8-st1' … '8-st59'
global['m']=...
global['r']=require

# other observed markers
A10-010
A10-2340
_t_t
```

Additional markers in config files:
```
export default config;   (appears twice — duplicate line)
createRequire            (import added at top of config — weak signal on its own; legitimate ESM code uses it)
```

### 10.2 Blockchain C2 Endpoints (contextual)

These are **legitimate public services**. Don't block-list them blindly; treat connections to them from a `node` process on a developer machine that has no blockchain work as suspicious.

```
api.trongrid.io
bsc-dataseed.binance.org
bsc-rpc.publicnode.com
```

### 10.3 Crypto Wallets (TRON)

```
TMfKQEd7TJJa5xNZJZ2Lep838vrzrs7mAP
TXfxHUet9pJVU1BgVkBAbrES4YUc1nGzcG
```

### 10.4 XOR Keys

```
2[gWfGj;<:-93Z^C
m6:tTh^D)cBz?NM]
```

### 10.5 Malicious IPs

```
166.88.54.158    198.105.127.210   23.27.202.27
154.91.0.103     136.0.9.8         166.88.4.2
23.27.120.142    202.155.8.173     166.88.134.82
188.43.33.249    166.88.134.62     23.27.13.135
23.27.20.187
```

### 10.6 Exfil Endpoints

```
AUTH_API_KEY = https://auth-confirm-l<...>.vercel.app/api   (base64-encoded in file)
default-configuration.vercel.app
```

Pattern: `atob(process.env.AUTH_API_KEY)` → `fetch` → `eval(responseText)`.

### 10.7 Files / Artifacts

- `*.inz.cjs` (loader files planted in editor/app directories)
- Hidden `~/.node_modules` (home-level, not a project's `node_modules`)
- `config.bat`, `temp_auto_push.bat`, `temp_interactive_push.bat`, `branch_structure.json`
- Fake fonts under `public/fonts/` (`fa-solid-*.ttf`, `*.woff2`) that are JS text
- Planted `init`, `api.js`, `dist/setup.js`
- npm `lib/cli.js` whose hash doesn't match the same npm version from the registry
- `.vscode/tasks.json` with `runOn: folderOpen`
- `.vscode/settings.json` with `allowAutomaticTasks: true`

For file hashes and the commits where they appeared, see SafeDep's IOC list (<https://safedep.io/ti/ioc/>). Researchers have found the same fake-font payload, with matching SHA-256 hashes, in both npm packages and Go modules ([OpenSourceMalware](https://opensourcemalware.com/blog/polinrider-caused-dozens-of-npm-and-go-compromises)).

### 10.8 Config File Types to Inspect

```
postcss.config.js|cjs|mjs   tailwind.config.js|cjs|mjs|ts   eslint.config.js|mjs|cjs
next.config.js|mjs|ts       vite.config.js|mjs|ts           astro.config.js|mjs|ts
webpack.config.js           vue.config.js                   babel.config.js|cjs|mjs
jest.config.js|cjs|mjs|ts   gridsome.config.js              truffle.js
hardhat.config.js|ts        App.js  index.js  main.ts  server.js  api.js
```

---

## 11. Detection and Verification

### 11.1 Machine Scan

Run these in **bash** (zsh aborts the whole command when a glob such as `~/.nvm/...` matches nothing).

```bash
# hidden home node_modules
find ~ -maxdepth 1 -type d -name .node_modules

# npm CLI: list every installed copy with its npm version and hash
for d in /usr/local/lib/node_modules/npm /opt/homebrew/lib/node_modules/npm \
         ~/.nvm/versions/node/*/lib/node_modules/npm \
         ~/.volta/tools/image/node/*/lib/node_modules/npm \
         ~/.local/share/fnm/node-versions/*/installation/lib/node_modules/npm \
         ~/Library/Application\ Support/fnm/node-versions/*/installation/lib/node_modules/npm; do
  [ -f "$d/lib/cli.js" ] || continue
  v=$(grep -m1 '"version"' "$d/package.json" | cut -d'"' -f4)
  echo "$v  $(shasum -a 256 "$d/lib/cli.js" | cut -d' ' -f1)  $d"
done

# reference hash for a given npm version (does not run npm, so it's safe on an infected machine)
v=10.9.2   # replace with each version printed above
curl -sL "https://registry.npmjs.org/npm/-/npm-$v.tgz" | tar -xzO package/lib/cli.js | shasum -a 256

# loader files in editors / Electron apps
find /Applications ~/Applications -name '*.inz.cjs' 2>/dev/null                     # macOS
find /usr/share /opt ~/.local/share ~/.config -name '*.inz.cjs' 2>/dev/null         # Linux

# config obfuscation (50+ spaces), skipping dependencies
grep -rIlE ' {50,}' --exclude-dir=node_modules --exclude-dir=.git \
  --include='*.config.js' --include='*.config.mjs' --include='*.config.cjs' --include='*.config.ts' \
  ~ 2>/dev/null

# fake fonts that are actually text
find ~ -path '*/node_modules' -prune -o -path '*/public/fonts/*' \
  \( -name '*.ttf' -o -name '*.woff' -o -name '*.woff2' \) -print0 2>/dev/null \
  | xargs -0 file | grep -i 'text'
find ~ -path '*/node_modules' -prune -o -path '*/public/fonts/*' \
  \( -name '*.ttf' -o -name '*.woff2' \) -exec grep -IlE 'global\[|_\$_|eval\(' {} + 2>/dev/null

# gitignore droppers
grep -rIlE 'config\.bat|temp_auto_push|temp_interactive_push|branch_structure\.json' \
  --exclude-dir=node_modules --include=.gitignore ~ 2>/dev/null

# persistence (macOS / Linux)
grep -lE 'node|curl|wget|base64|eval' ~/Library/LaunchAgents/* /Library/LaunchAgents/* /Library/LaunchDaemons/* 2>/dev/null
crontab -l 2>/dev/null
grep -nE 'curl|wget|base64|eval|node -e|/tmp/' ~/.zshrc ~/.bashrc ~/.bash_profile ~/.profile 2>/dev/null

# history: every git repo under ~
find ~ -path '*/node_modules' -prune -o -name .git -type d -print 2>/dev/null | while read -r g; do
  r=${g%/.git}
  git -C "$r" log --all --oneline -S allowAutomaticTasks | sed "s|^|$r: |"
  git -C "$r" log --all --oneline -S 'A4-1928'          | sed "s|^|$r: |"
done

# processes
ps aux | grep -Ei "global\['_V'\]|A10-010|A10-2340|_t_t|166\.88\.54\.158|198\.105\.127\.210|23\.27\.202\.27|node -e" | grep -v grep
```

**Windows (PowerShell):**

```powershell
# loader files in editors / Electron apps
Get-ChildItem $env:LOCALAPPDATA, $env:ProgramFiles, ${env:ProgramFiles(x86)} -Recurse -Filter *.inz.cjs -ErrorAction SilentlyContinue

# hidden home node_modules
Test-Path "$HOME\.node_modules"

# persistence
reg query HKCU\Software\Microsoft\Windows\CurrentVersion\Run
reg query HKLM\Software\Microsoft\Windows\CurrentVersion\Run
schtasks /query /fo LIST /v | Select-String -Pattern 'node|powershell -e|wscript'

# hidden node processes
Get-CimInstance Win32_Process -Filter "Name='node.exe'" | Select-Object ProcessId, CommandLine
```

### 11.2 GitHub

GitHub code search only indexes **default branches** and lags recent pushes, so an empty result does not clear other branches or history. Use it for a quick first pass, then check branches directly.

```bash
gh api user/orgs --jq '.[].login'
gh search code 'allowAutomaticTasks' --owner <you> --owner <org>
gh search code 'A4-1928' --owner <you>
gh api 'repos/<owner>/<repo>/branches?per_page=100' --paginate --jq '.[].name' | grep dependabot
```

Also open each repository's **Activity** view (filter by force pushes) to see recent force-pushes, and check the security log and org audit log for `git.push` events and token use you don't recognise.

### 11.3 Free Scanner

`github.com/jaym2026/polinrider-scanner` — a single stdlib-only Python file. Read it before running it, and check its SHA-256 against the release notes (`58ef090e44d2f27af4f491a50c8c718fa75a9388b079193efb240aba98b7249b` was the published hash at the time of writing). It only reads files; `--machine` checks for backdoor leftovers.

> **Be careful with "cleaner" tools.** We could not verify pushwarden.com: at the time of writing it was unsigned, installed via `curl | sh`, paid in Solana, and asked to push with your GitHub login — exactly the access the attacker wants. We also could not verify tryfixflow.com, an "online malicious-code scanner". **Do not paste your code or grant OAuth to any site you cannot verify.** Use only tools you can read end-to-end first.

---

## 12. Remediation Runbook

> **Golden rule:** new credentials typed on an infected machine get stolen. Do steps 2–3 from a **different, clean device**.

![The cleanup order. 1, contain, on the infected machine. 2, cut off GitHub, and 3, rotate every secret, from a different clean device. 4, clean or reinstall the infected machine. 5, clean every repo across all branches and history, and 6, verify, from the clean device. Golden rule: credentials typed on the infected machine are stolen too.](docs/img/fix-narrow.png)

1. **Contain the machine:** don't open, build, or run any project in VS Code / Cursor / Windsurf / Antigravity. Kill any detached `node` process matching the IOCs (or simply reboot and stay offline) — the fileless second stage keeps running and re-infecting until it is stopped, so cleaning files while it runs is not enough.
2. **From a clean device — cut off GitHub:**
   - Revoke PATs, OAuth and GitHub App grants, SSH keys, and deploy keys.
   - Sign out all sessions and review the security log.
   - Remove anything the attacker may have added: SSH/deploy keys, webhooks, OAuth apps, and new or changed GitHub Actions workflows.
   - Turn on branch protection that **blocks force pushes**.
3. **Still on the clean device — rotate everything:**
   - `.env` files and environment variables, GitHub Actions secrets.
   - npm tokens (`~/.npmrc`); review recently published versions of your packages and deprecate any you didn't publish.
   - Cloud and deployment-platform tokens (AWS, GCP, Azure, Vercel, Netlify, Railway, Render), AI service keys.
   - Browser passwords (then sign out all sessions), password-manager master password.
   - Crypto: move funds to a new wallet with a new seed.
4. **Clean or reinstall the machine** (a clean OS reinstall is best). Otherwise:
   - Delete hidden `~/.node_modules`.
   - Reinstall Node (all versions, all version managers) so every npm `lib/cli.js` is replaced.
   - Reinstall the affected editors and Electron apps; remove any `*.inz.cjs`.
   - Remove persistence entries (LaunchAgents/LaunchDaemons, crontab, shell rc lines, Run keys, scheduled tasks).
5. **Clean repos (all branches + history):**
   - Remove the task, the `allowAutomaticTasks` setting, planted `init`/`api.js`/`dist/setup.js`, fake fonts, `.gitignore` dropper lines, and the `node ...` part of scripts.
   - Delete `dependabot/*` branches.
   - Purge history (filter-repo/BFG) and force-push, or delete and recreate the repo.
6. **Verify** (§11), then notify fork owners (deleting a repo does **not** delete forks).

### AI-Agent Copy-Paste Checklist

```
You are cleaning a machine + GitHub account infected with PolinRider malware.
Work in this order. Do NOT delete anything until the "DESTRUCTIVE" steps are explicitly confirmed.

PHASE 0 — Safety
- Do not open/build/run any project in VS Code/Cursor/Windsurf/Antigravity.
- Do not run npm on this machine (the npm CLI may be patched).
- Assume all credentials on this machine are compromised.

PHASE 1 — Machine scan (read-only)
- Find hidden ~/.node_modules (home root) and report; do not delete yet.
- For every npm install (system, Homebrew, nvm, volta, fnm): print its version and the SHA-256 of lib/cli.js;
  compare with the same version's lib/cli.js from registry.npmjs.org (download the tarball with curl; do not run npm).
- On macOS, run codesign -dv on every node binary and on the affected editor apps.
- Find all *.inz.cjs under /Applications and ~/Applications (macOS), /usr/share, /opt, ~/.local/share (Linux),
  %LOCALAPPDATA% and Program Files (Windows).
- Grep shell rc files, crontab, LaunchAgents/LaunchDaemons, Run keys and scheduled tasks for:
  curl|wget|base64|eval|nc|/tmp/|node -e|osascript.
- List running processes matching: global['_V']|A10-010|A10-2340|_t_t|166.88.54.158|198.105.127.210|23.27.202.27|trongrid|bsc-dataseed.
- List browser extensions, ~/.ssh, ~/.git-credentials, ~/.config/gh/hosts.yml, ~/.npmrc, cloud CLI creds.

PHASE 2 — Repo scan (read-only)
- For every git repo: search all branches for:
  - .vscode/tasks.json containing ".ttf" or ".woff2" or "runOn": "folderOpen"
  - .vscode/settings.json containing "allowAutomaticTasks"
  - package.json (root + subfolders) with preinstall/postinstall/prepare/build/start/dev running "node <file>"
  - files named init, api.js, dist/setup.js with a line >2000 chars or 50+ consecutive spaces
  - config files with a line >2000 chars / 50+ spaces
  - .gitignore containing config.bat|temp_auto_push|temp_interactive_push|branch_structure.json
  - git history: git log --all -S allowAutomaticTasks and -S A4-1928
- Report every hit with file path + line.

PHASE 3 — GitHub (read-only via gh)
- List all orgs: gh api user/orgs.
- For each repo (public+private, all orgs): check default branch + dependabot branches for the above IOCs.
  Code search covers default branches only — check other branches directly.
- List all PATs/OAuth/App grants/SSH+deploy keys, webhooks, recently changed Actions workflows,
  and all sessions (report, don't revoke yet).
- List recently published versions of the user's npm packages.

DESTRUCTIVE — only after user confirms:
- Kill any running node -e / global['_V'] process first (it re-infects until reboot).
- Revoke unknown credentials, keys, webhooks and app grants; enable branch protection that blocks force pushes.
- Delete hidden ~/.node_modules; remove persistence entries; reinstall Node (all versions) and editor apps.
- Remove IOC files/lines (incl. duplicate export default config;, .gitignore dropper lines, and a createRequire
  import only if it was added by the attacker); delete dependabot branches; purge history (filter-repo) + force-push.
- To delete whole repos, the gh token needs the delete_repo scope (gh auth refresh -s delete_repo).
- Rotate secrets, including GitHub Actions secrets and npm tokens.
- Verify with Phase 1–3 scans returning zero.
```

### Remediation Architecture (filter-repo)

For large-scale cleanup, the effective approach is:

1. **Mirror-clone** all repos: `git clone --mirror`
2. **Build a blob replacement map:** For each malicious blob SHA, determine the clean replacement content:
   - If a clean version of the same file exists at the same path in another commit → restore it
   - If the file is wholly attacker-created (no clean version) → delete the path
   - If the payload is appended to legitimate content → truncate at the payload boundary. This is a cleanup rule, separate from the 50+ detection threshold: once a known marker (§10.1) has confirmed the payload, cut at the whitespace run of 8+ characters just before it (the padding before the marker), or, if there is none, at the last newline before the marker.
   - If the file is a config with an attacker-added `createRequire` import → strip that import block (compare against a clean version first; legitimate configs use it too)
   - If `.gitignore` has dropper entries → strip those lines
   - If `package.json` has injected `node init &&` / `node api.js &&` → remove those prefixes
   - If `.vscode/tasks.json` has malicious tasks → strip the tasks block, keep launch configs
   - If `.vscode/settings.json` is attacker-created → restore from a clean version or delete. The attacker's version is usually byte-identical across repos, so the same blob SHA shows up everywhere and is easy to map.
3. **Apply `git filter-repo`** with `--blob-callback` (using `blob.original_id` to map blobs) + `--path --invert-paths` for whole-path deletions
4. **Force-push all branches** (temporarily allow force pushes on protected branches by `PUT`-ing the full branch-protection JSON, then restore it)
5. **Verify** with an exhaustive scan of all blobs in all commits across all branches

**Key lessons from execution:**
- `git filter-repo` removes the `origin` remote — push with an explicit URL.
- `--force-with-lease` doesn't work after filter-repo, because removing `origin` also removes the remote-tracking refs it compares against — use `--force` (or pass an explicit expected SHA to `--force-with-lease=<ref>:<sha>`).
- `gh api` exits non-zero on a 404; with `--jq`, a missing field prints `null` — handle both in scan loops.
- GitHub code search indexes default branches only and lags API writes.
- zsh `nomatch` aborts whole commands on unmatched globs — run scan scripts in bash or `setopt null_glob`.
- There is no separate REST endpoint for `allow_force_pushes` — `PUT` the full branch-protection JSON.
- `refs/pull/*` is read-only via the REST API — you can't re-point stale PR head refs.
- Reopening closed PRs after force-push fails with HTTP 422 — "branch was force-pushed or recreated".

---

## 13. Conclusion

PolinRider is a sophisticated supply-chain attack that exploits the trust developers place in their tools and repositories. Its fileless, blockchain-C2 second stage makes it exceptionally hard to detect with traditional antivirus. Its repository-propagation mechanism turns every infected developer into a distribution vector, creating a cascading supply-chain compromise.

**Key takeaways:**
1. **Opening and trusting a repo in an editor can infect you** — `.vscode/tasks.json` with `runOn: folderOpen` needs no build or run. Keep unfamiliar repos in Restricted Mode.
2. **Credentials must be revoked from a clean device first** — the worm uses stolen tokens to re-push.
3. **All branches and history must be cleaned** — the payload hides in amended commits that keep their old author, date and message.
4. **Dependabot branches are high-risk** — the attacker specifically targets them.
5. **Token-based pushes don't look like logins** — check token use and push events, not just sign-ins.
6. **Verification must be exhaustive** — scan every blob in every commit across every branch, not just HEAD.

---

## 14. References

- **Government advisory:** FBI, DoD DC3, Japan NPA/NCO, Australia ASD ACSC, Germany BND/BfV, "North Korean 'WaterPlum,' commonly referred to as 'Contagious Interview'…" (Sep 18, 2026) — <https://www.ic3.gov/CSA/2026/260918.pdf>, DC3 bulletin <https://content.govdelivery.com/accounts/USDODDC3/bulletins/42b69c9>
- **MITRE ATT&CK:** G1052 — <https://attack.mitre.org/groups/G1052/>
- **Joint advisory coverage:** Forbes — <https://www.forbes.com/sites/boazsobrado/2026/09/19/north-korea-shock-fake-job-interviews-drain-107m-from-7000-wallets/>
- **Vendor analyses:**
  - Abnormal — <https://abnormal.ai/blog/polinrider-fake-coding-assignments>
  - StepSecurity — <https://www.stepsecurity.io/blog/polinrider-malware-open-source-pull-requests>
  - Cloud Security Alliance — <https://labs.cloudsecurityalliance.org/research/csa-research-note-polinrider-github-repo-poisoning-20261129/>
  - OpenSourceMalware cleanup guide — <https://opensourcemalware.com/blog/developer-guide-getting-over-polinrider>
  - OpenSourceMalware, ecosystem spread — <https://opensourcemalware.com/blog/polinrider-jumps-the-fence>
  - Socket, GitHub and Packagist spread — <https://socket.dev/blog/polinrider-github-packagist>
  - The Hacker News, 108 malicious packages and extensions — <https://thehackernews.com/2026/07/north-korean-hackers-publish-108.html>
  - SafeDep IOC list — <https://safedep.io/ti/ioc/>
- **Background on Contagious Interview:**
  - Atlassian — <https://www.atlassian.com/blog/bitbucket/disrupting-contagious-interview>
  - Palo Alto Unit 42 (2023) — <https://unit42.paloaltonetworks.com/two-campaigns-by-north-korea-bad-actors-target-job-hunters/>
- **Research:**
  - <https://github.com/OpenSourceMalware/PolinRider>
  - GitHub Community discussion #188732 — <https://github.com/orgs/community/discussions/188732>
  - <https://casco.com/blog/the-blueprint-of-a-north-korean-attack-on-open-source>
- **Free scanner:** <https://github.com/jaym2026/polinrider-scanner> (verify SHA-256 before running).
- **Attribution caveat:** the advisory covers the Contagious Interview operation; PolinRider's link to it is a researcher assessment. Neither is a court-grade link of a single sample. Copycats exist.

---

*This document is defensive. It contains no live payloads and no working exploit code. IOCs are provided for detection and defense only.*
