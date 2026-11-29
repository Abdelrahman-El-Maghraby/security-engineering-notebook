# Thndr Security CTF — Anatomy of a Cluster Compromise

> A solo penetration test against a live Amazon EKS cluster, from a public login page to the Kubernetes data plane. **4 of 5 flags.**
>
> Most writeups show you the clean path. This one shows the **wrong turns too** — because that's where the actual work was.

[![Full Report](https://img.shields.io/badge/Formal_Report-GitHub-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Abdelrahman-El-Maghraby/Thndr-Security-CTF-Writeup)
[![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)](https://github.com/Abdelrahman-El-Maghraby/Thndr-Security-CTF-Writeup)
[![AWS](https://img.shields.io/badge/AWS_EKS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)](https://github.com/Abdelrahman-El-Maghraby/Thndr-Security-CTF-Writeup)

{% hint style="info" %}
This page is the **story**. The full **formal report** — every payload, MITRE ATT&CK mapping, CWE/CVSS scoring, and remediation — lives in the [Thndr-Security-CTF-Writeup repo](https://github.com/Abdelrahman-El-Maghraby/Thndr-Security-CTF-Writeup). Captured flag tokens are redacted here on purpose.
{% endhint %}

## The chain

```text
[ login page ]                    a Flask "Operator Console" on play.thndr-ctf.app
      │  F1 · SQL injection (auth bypass)
      ▼
[ admin session ]
      │  F2 · OS command injection → RCE as ROOT
      ▼
[ shell in pod-a ] ───────────────────────────── now I'm inside the cluster
      │  F3 · steal SA token → abuse RBAC → read a K8s Secret
      ▼
[ control plane read ]
      │  F4 · pods/exec over WebSocket → lateral move to pod-b
      ▼
[ data plane / pod-b ]
      │  F5 · craft a PodSpec under a privileged SA → leak its token via pod logs
      ▼
[ flag-keeper identity ]  ←  got the token, hit a wall before the final flag
```

Five phases. Each one below is: **what I was trying to do → what I tried that failed → what finally worked.**

---

## Phase 1 · F1 — SQL injection (the front door)

The `/login` form built its SQLite query by string-concatenating my input — no parameterization. (I confirmed the source later, once F2 gave me a shell: a raw f-string `SELECT ... WHERE username = '{u}' AND password = '{p}'`.)

**The wrong turns:**
- The pre-filled hint `' OR '1'='1` *authenticated* me — but as the first row returned, not `admin`.
- `admin' OR '1'='1'--` felt right but broke the SQL: the dangling quote corrupted the syntax.
- `admin'--` was the clean answer — comment out the password check entirely, return the `admin` row.

**Result:** a valid admin operator session, F1 in the dashboard banner.

---

## Phase 2 · F2 — OS command injection → RCE as root

The post-login `/diag?host=` endpoint fed my input straight into `subprocess.run(..., shell=True)` — running as **root**. `127.0.0.1; cat /app/flag2.jwt` was the whole game.

**The wrong turns:**
- I reached for backticks and `$(...)` first — but `ping` then tried to *resolve the file contents as a hostname*, burying the output in DNS errors. A plain `;` separator was far cleaner.
- I over-engineered the URL encoding (`%3B`, `%20`…) before realizing the raw characters worked fine in the form field.
- For deeper enumeration, injecting multi-line Python directly threw `IndentationError` (the shell mangled it). So I pivoted: base64-encode a full script locally, then `echo <b64> | base64 -d > /tmp/b.py; python3 /tmp/b.py`. Clean execution every time.

**Result:** arbitrary code execution as root inside the pod — and, more importantly, a foothold *inside the cluster*.

---

## Phase 3 · F3 — stealing the cluster's keys (RBAC abuse)

The first thing I did with a root shell wasn't on the box — it was reading `/var/run/secrets/kubernetes.io/serviceaccount/token`, the auto-mounted `pod-a-sa` identity. A Flask front-end had a Kubernetes API token sitting in it for the taking.

**The wrong turns:**
- I tried `list secrets` first, expecting to dump everything — the metadata came back but every `data` field was redacted for secrets I didn't have `get` on.
- I started *guessing* secret names (`flag1`, `flag5`, `admin`, `default-token`)… then stopped and asked the cluster directly: a `SelfSubjectRulesReview` POST told me exactly what I could touch — `get secrets resourceNames=[flag3]`.
- `kubectl` wasn't installed in the pod, so I dropped to raw `urllib` with a `Bearer` header.

**The breakthrough** wasn't a payload — it was the mindset shift from *guessing* to *letting RBAC enumerate itself*. `GET .../secrets/flag3`, base64-decode, F3.

The shift here was small and it mattered: I stopped *guessing* and started *asking*. I'd burned time enumerating secret names by hand — `flag1`, `admin`, `default-token` — getting redacted `data` back because I didn't hold `get` on any of them. Then it landed that the cluster will just tell you what you can do if you ask it correctly. One `SelfSubjectRulesReview` and RBAC handed me my exact permission set: `get secrets resourceNames=[flag3]`. After that I wasn't probing in the dark — I was reading the precise edges of what this token allowed and walking straight to them.

---

## Phase 4 · F4 — lateral movement via `pods/exec`

`pod-a-sa` had one more dangerous grant: `create, get pods/exec` on `pod-b` — a separate BusyBox `httpd` workload with the `flag4` ConfigMap mounted at `/flag4.jwt`.

**The wrong turns (this one taught me the most):**
- I scanned pod-b's HTTP service first (`/flag4.jwt`, `/healthz`, path traversal), assuming the flag was served over HTTP. Only `/healthz` existed — the docroot was `/www`, not `/`.
- I `POST`ed to the exec endpoint with `urllib` and got `400 Bad Request`. I assumed an RBAC problem and re-verified my rules — wrong diagnosis. The real issue was the **protocol**: `pods/exec` doesn't speak plain HTTPS, it speaks **SPDY/WebSocket streaming**.
- I `pip install`ed `websockets` into the running pod and connected with subprotocol `v4.channel.k8s.io` — and got *garbled* output. The reason: the **first byte of every frame is a channel ID** (1=stdout, 2=stderr), not data. Strip it, and the stdout frames came through clean.

**Result:** `cat /flag4.jwt` executed remotely in another pod — true cross-pod lateral movement. F4.

---

## Phase 5 · F5 — privilege escalation to `flag-keeper` (partial)

The token I pulled from pod-b (`pod-b-sa`) was the most powerful yet: `create, delete pods` and `get pods/log`. Listing service accounts revealed a dormant identity — **`flag-keeper`** — with no bound pods. The intended escalation was elegant: *create a pod that runs as `flag-keeper`, have it print its own mounted token, then read that pod's logs* (which `pod-b-sa` was allowed to do).

**The wrong turns (and the most honest part of this whole engagement):**
- `TokenRequest` against `flag-keeper` from both tokens → `403`.
- Creating a pod with `serviceAccountName: flag-keeper` → `403`. **I read that as an RBAC denial for *hours*.** It wasn't — it was the `candidate-quota` **ResourceQuota** rejecting a spec with no `resources.limits`. The moment I added `limits: {cpu: 100m, memory: 64Mi}`, the pod was admitted. *The error message was lying to me, and I believed it too long.*
- A mistyped `cat $(cat .../token)` blew up with `File name too long` — and **that error ironically dumped the full `pod-b-sa` JWT into stderr**, handing me a fresh token for free.
- The `/diag` endpoint enforced a strict **4-second** `subprocess` timeout, so I had to break the whole chain into separate short HTTP requests with state staged in `/tmp/`.

**Where the wall was:** I *did* prove the escalation primitive — I got a pod admitted under `flag-keeper` and recovered its SA token from the logs. But that identity's permissions didn't surface in a namespace-scoped `SelfSubjectRulesReview`, listing namespaces returned `403`, and every variant I tried for the final F5 resource came back `403`. A "Settlement: degraded" hint in the banner pointed at a service I never located via DNS inside the time budget.

**Honest result:** primitive proven, final flag not captured. 4 of 5.

---

## What I'd actually own in an interview

If someone asks me to walk through this CTF, I don't lead with the clean chain — I lead with the two times I was confidently wrong, because debugging out of them is the part that proves I understand what's underneath.

**The 400 that wasn't a permissions problem.** Going for lateral movement via `pods/exec`, my first instinct was a plain `POST` to the exec subresource with `urllib`. It came back `400 Bad Request`, and I did what most people do — assumed RBAC and went back to re-verify my rules with `SelfSubjectRulesReview`. The rules were fine. The status code had nothing to do with permissions: `pods/exec` isn't a request/response REST call, it's a *streaming* subresource that the API server expects to upgrade into SPDY/WebSocket. A plain POST never completes that protocol upgrade, so the server rejects it outright. Once that clicked, I `pip install`ed `websockets` into the pod and connected with the `v4.channel.k8s.io` subprotocol — and got garbage back. That was the second half of the same lesson: exec multiplexes stdin/stdout/stderr over one connection, and the *first byte of every frame is a channel ID*, not data — `0x01` for stdout, `0x02` for stderr. Strip that prefix byte and the output came through clean. The whole detour was a reminder that a `400` can mean "you're speaking the wrong protocol," not "you're not allowed" — and that you can't black-box a streaming, multiplexed channel; you have to know how it's framed.

**The 403 that wasn't RBAC either.** For the `flag-keeper` escalation, I first tried `TokenRequest` against that service account — a real `403`, a genuine permission boundary — so I pivoted to the intended path: create a pod that *runs as* `flag-keeper` and read its mounted token back out of the pod's logs. Creating that pod returned `403` too, and this one cost me hours, because I read "Forbidden" as RBAC and kept auditing permissions that were actually fine. The catch is that Kubernetes runs admission *after* authn and authz: my request had already passed RBAC and was being rejected by the `ResourceQuota` admission controller — purely because the PodSpec carried no `resources.requests`/`limits` and the namespace's `candidate-quota` won't admit an unbounded pod. The moment I added `limits: {cpu: 100m, memory: 64Mi}`, it scheduled. The lesson that stuck: a `403` from the API server isn't one thing. Identity-based denials and policy-based admission rejections wear the same status code, and if you pattern-match on the number instead of reading the request lifecycle — authn → authz → admission — you'll spend an afternoon hardening a door that was never locked.

Both of those are the same skill in two places: don't trust the obvious reading of an error, and don't treat the system you're attacking as a black box — get down to the layer that's actually talking to you. (And the honest next step, per my own plan, is to rebuild F1–F4 from scratch in my own lab — repeating a thing once is not the same as owning it.)

---

## Questions reviewers ask

Short answers to the technical questions this engagement usually raises. Each one is tied to evidence in the phases above and in the formal report.

### 1. How did SQL injection lead to RCE, and how did you confirm you were in a container rather than on the host?

**The SQL injection did not execute code by itself, and the report doesn't claim it did.** F1 was an authentication bypass. It gave me an operator session, and that session exposed `/diag`, an admin-only feature that passed input to a shell (F2). This is the most common real-world path from SQLi to RCE: the injection unlocks a privileged feature, and that feature is the weaker link.

A direct SQLi-to-RCE path depends on the database engine and its privileges:

| Engine | Direct route to code execution | Precondition |
|---|---|---|
| Microsoft SQL Server | `xp_cmdshell` through stacked queries | `sysadmin`, or the procedure already enabled |
| MySQL / MariaDB | `SELECT ... INTO OUTFILE` writes a web shell | `FILE` privilege, writable web root, `secure_file_priv` unset |
| PostgreSQL | `COPY ... FROM PROGRAM` | Superuser or `pg_execute_server_program` |
| SQLite (this target) | `ATTACH DATABASE` creates a file in a web-served path | Stacked queries |

The direct route was closed on this target. Python's `sqlite3` `execute()` runs only one statement per call, so stacked queries fail, and the auth bypass was the useful primitive. Recognising that early kept the effort on the path that could actually work.

**Container, not host.** The strongest proof in this engagement was a file I used anyway: the service-account token at `/var/run/secrets/kubernetes.io/serviceaccount/token`. The kubelet mounts it only into Kubernetes pods. The standard checks that confirm it:

- `KUBERNETES_SERVICE_HOST` in the environment, and a hostname that matches the pod name.
- PID 1 is the application process, not `systemd` or `init`, and `ps` shows only a handful of processes.
- The root filesystem is an `overlay` mount, and `/proc/self/status` shows a reduced `CapEff` set.
- `/proc/1/cgroup` paths contain `kubepods` on cgroup v1. On cgroup v2 they often show only `0::/`, so this check alone isn't conclusive.
- `/.dockerenv` is a Docker artefact. EKS runs containerd, so its absence proves nothing here. Relying on it alone gives a false "host" answer on modern clusters.

Root inside the container is not root on the node. Reaching the node would take a privileged pod, a `hostPath` mount, or a host namespace. None of those were in scope, so the report treats the impact as **pod-level root plus cluster API access**.

### 2. With root in a pod, how did you abuse RBAC to move to other pods and read secrets, and how should the developers close it?

The chain used three permissions, each one more powerful than the last:

1. **Enumerate before acting.** `kubectl` wasn't in the pod, so I called the API with raw `urllib` and the auto-mounted token. I posted a `SelfSubjectRulesReview`, the API behind `kubectl auth can-i --list`. The cluster returned the exact rule set for `pod-a-sa`, so I didn't need to guess names (F3).
2. **Read the secret it was scoped to.** `get secrets resourceNames=[flag3]` is narrow, but it still discloses that one secret in full (F3).
3. **Move laterally with `pods/exec`.** `create pods/exec` on `pod-b` is remote command execution in another workload. Exec is a streaming subresource: the API server expects a WebSocket upgrade with the `v4.channel.k8s.io` subprotocol, and the first byte of every frame is the channel ID (1 = stdout, 2 = stderr). Handling that framing correctly turned the permission into a working shell in pod-b (F4).
4. **Escalate with `create pods`.** Permission to create pods in a namespace implicitly grants the permissions of every service account in that namespace. Any of them can be named in `serviceAccountName`. I proved this by getting a pod admitted under `flag-keeper` and recovering its token from `pods/log` (F5, partial).

How to close it, in priority order:

- `automountServiceAccountToken: false` on every workload that never calls the API. A Flask front-end never does.
- Least privilege for workload service accounts: no `secrets`, `pods/exec`, `pods/log` or `create pods`. Replace on-demand pod creation with a controller or Job that uses a fixed PodSpec.
- A NetworkPolicy that blocks application pods from reaching the API server. On its own, this stops F3 to F5.
- A `ValidatingAdmissionPolicy` that restricts which `serviceAccountName` values a principal may use, and Pod Security Admission at the `restricted` level.
- Audit logging for `secrets`, `pods/exec`, `pods/log` and `TokenRequest`, with alerts on any non-controller caller.

### 3. How did you use AI during the assessment?

I used Claude throughout the engagement, from reconnaissance to the final escalation attempt, as a pair-working assistant. My workflow:

- **I drove; the model assisted.** I chose the next objective and supplied the context: the target's responses, error bodies and RBAC output. Claude proposed hypotheses and drafted commands and scripts.
- **The target was the source of truth.** Every command ran against the live system, and the response, not the model's prediction, decided the next step. Nothing went into this report without evidence from the target.
- **Diagnosis stayed with me.** The decisive moments were reading errors correctly. A `400` from `pods/exec` meant the wrong protocol, not missing permission. A `403` on pod creation came from the `candidate-quota` ResourceQuota at admission, after RBAC had already allowed the request. Both required understanding the Kubernetes request lifecycle (authentication, then authorization, then admission), which no suggestion can stand in for.
- **Ownership.** I own every step in this report: I can explain why each one worked and what control would have stopped it. AI made the iteration faster. It did not replace the understanding.

This is how I expect to work professionally: use AI tools openly to speed up the work, and verify everything they produce against the system in front of me.

---

🔗 **Full formal report (MITRE ATT&CK, CVSS, remediations):** [github.com/Abdelrahman-El-Maghraby/Thndr-Security-CTF-Writeup](https://github.com/Abdelrahman-El-Maghraby/Thndr-Security-CTF-Writeup)
