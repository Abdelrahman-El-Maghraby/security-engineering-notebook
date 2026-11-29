# whoami

```text
$ whoami
Abdelrahman El-Maghraby — offensive security engineer in training
$ cat ~/.focus
web exploitation → RCE → container foothold → kubernetes RBAC abuse → lateral movement → privesc
```

## The short version

I'm a cybersecurity professional transitioning into **offensive security**, pairing hands-on penetration testing with a strong network and systems foundation. I hold a B.Sc. in Computer Science (Networking & Cybersecurity) — a dual degree from the **Arab Open University** and **The Open University (UK)** — and I'm **CEH** certified.

Most recently I chained web, container, and Kubernetes flaws to reach a live Amazon EKS cluster's data plane, and I've built an AI-assisted ransomware detector and a safe-by-default Linux audit tool to keep my defensive engineering as sharp as my offensive work.

## How I think

> I build systems, and that's precisely why I understand how to break them.

I don't treat offense and defense as separate disciplines, and I don't treat the *finished* version of anything as the whole story. The way I work shows up in three habits:

* **I rewrite when something fails me.** My Linux tool went through three rewrites and my ransomware detector through four before it grew into a full platform — each one because the previous version let a real problem through. The [project pages](projects/README.md) are written as those journeys, not as feature lists, because the *why behind each rewrite* is the actual skill.
* **I exploit by hand to understand the primitive.** In the [EKS engagement](ctf/thndr-eks.md) I chained the SQLi and command injection manually in Burp rather than reaching for SQLmap — and the most valuable parts of that writeup are the moments I was *wrong* and had to debug out of it.
* **I assume the input is hostile.** When I added an LLM to a security tool, I treated it as an attack surface (prompt-injection hardening, local-only inference), because in that tool the input literally *is* hostile.

## What I focus on

* **Offensive Security & Penetration Testing** — web application pentesting, the OWASP Top 10, SQL injection, OS command injection / RCE, privilege escalation, lateral movement, vulnerability assessment, and clear report writing.
* **Cloud & Kubernetes Security** — Amazon EKS, Kubernetes RBAC, service accounts & tokens, the pod `exec` API over SPDY/WebSocket, Secrets & ConfigMaps, NetworkPolicies, admission control, and container security.
* **OSINT & Reconnaissance** — footprinting with Sherlock, Shodan, and FOCA; I've delivered a recorded training session on the full workflow.
* **Defensive Tooling** — Python and Bash automation for detection, hardening, and system audit.

## Where I'm heading

My goal is to become an elite, internationally credible security engineer — not a quick bug-bounty hunter, but an engineer with real depth. The path I'm on: hands-on labs (Hack The Box, TryHackMe), OSCP-level certification, and deep specialization in **cloud-native offensive security**, where my Kubernetes and Linux background gives me an edge most web pentesters don't have.

A concrete commitment I've made to myself: **reproduce every technique from the EKS engagement, by hand, in my own lab** — turning "I did this once" into "I own this."

{% hint style="success" %}
**TL;DR** — I attack the full chain from the browser to the cluster, I build the tooling that would have caught me, and I document the messy middle of both. Treat me as a security engineer in training, not a beginner.
{% endhint %}
