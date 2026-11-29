---
description: >-
  Not a résumé. A build log. How I work the full attack chain — web → RCE →
  Kubernetes — and how the tooling (and the engineer) got there.
---

# Abdelrahman El-Maghraby

### Junior Penetration Tester · Cloud & Kubernetes Security · Offensive Security

📍 Cairo, Egypt &nbsp;·&nbsp; 🎓 B.Sc. Computer Science — Networking & Cybersecurity &nbsp;·&nbsp; 🪪 CEH · NDE · CCNA

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/abdelrahman-el-maghraby/)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Abdelrahman-El-Maghraby)
[![Hack The Box](https://img.shields.io/badge/Hack_The_Box-9FEF00?style=flat-square&logo=hackthebox&logoColor=black)](https://profile.hackthebox.com/profile/019e1eae-dc09-7174-9efb-4309ba61f873)
[![TryHackMe](https://img.shields.io/badge/TryHackMe-212C42?style=flat-square&logo=tryhackme&logoColor=white)](https://tryhackme.com/p/maghraby6271)

---

I work the **full attack chain** — web exploitation → remote code execution → container foothold → **Kubernetes RBAC abuse, lateral movement, and privilege escalation** — and I build the defensive tooling to match.

**This isn't a résumé.** A résumé gives you the polished result — the final bullet point. This space gives you the *process*: how each tool started naive and got rewritten when it failed me in a specific way, how an attack actually unfolded including the wrong turns, and what each stage taught me.

I build that way on purpose. I'm a complete engineer: I build systems, and that's exactly why I understand how to break them.

{% hint style="info" %}
**Want the short version?** Start with [whoami](whoami.md). **Want to see how I actually think?** Read the two flagship walkthroughs below — they're written as journeys, dead-ends included.
{% endhint %}

## The work — and how it got there

Each of these is told as an evolution, not a feature list:

| | What it is | The journey |
| --- | --- | --- |
| ⚔️ **[Thndr EKS Pentest](ctf/thndr-eks.md)** | A live Amazon EKS compromise, web → root → cluster. **4/5 flags.** | 5 attack phases — *with the dead ends and how each was diagnosed* |
| 🛡️ **[Ransomware Detector](projects/ransomware-detector.md)** | Aegis Sentinel 4.8: a 20-layer defensive scanner with a local-first AI layer, REST API and Docker deployment. | Rewrites: hash → +LLM → +OCR → 7-layer hybrid → 4.8 platform |
| 🐧 **[Linux Maintenance & Audit Tool](projects/linux-maintain.md)** | A safe-by-default system & security-audit tool. | 3 rewrites: 86-line apt wrapper → 600-line maintainer → security auditor |

## What you'll find here

* **[whoami](whoami.md)** — who I am, how I think, where I'm heading
* **[Security Projects](projects/README.md)** — the tools, as build logs
* **[Thndr EKS Pentest](ctf/thndr-eks.md)** — the offensive flagship
* **[Experience](experience.md)** · **[Certifications](certifications.md)** · **[Contact](contact.md)**

---

<div align="center"><em>Built systems. Broke systems. Documented both — process and all.</em></div>
