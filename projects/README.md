# Security Projects

Three projects, two disciplines — each written as a **build log**, not a feature list. The point isn't what they do now; it's how they got there, and what each rewrite taught me. Full source and architecture diagrams live on [my GitHub](https://github.com/Abdelrahman-El-Maghraby).

<table data-view="cards">
  <thead>
    <tr><th>Project</th><th>The journey</th><th></th></tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Hybrid Ransomware Detection System</strong><br>Python · my graduation project</td>
      <td>Rewrites: hash + VirusTotal → + cloud LLM → + OCR → a 7-layer hybrid → Aegis Sentinel 4.8, a 20-layer scanner with a <em>local-first</em> AI layer. Each layer exists because an earlier version let a real threat through.</td>
      <td><a href="ransomware-detector.md">Read the journey →</a></td>
    </tr>
    <tr>
      <td><strong>Linux System Maintenance &#x26; Audit Tool</strong><br>Bash · open source</td>
      <td>3 rewrites: an 86-line apt wrapper that rebooted my machine blindly → a 600-line environment-aware maintainer → a safe-by-default tool with a built-in security audit.</td>
      <td><a href="linux-maintain.md">Read the journey →</a></td>
    </tr>
    <tr>
      <td><strong>Thndr Security CTF — EKS Pentest</strong><br>Cloud-native offensive</td>
      <td>A live Amazon EKS compromise told as 5 attack phases — web SQLi → root RCE → RBAC abuse → lateral movement → privesc — <em>with the dead-ends included.</em></td>
      <td><a href="../ctf/thndr-eks.md">Read the writeup →</a></td>
    </tr>
  </tbody>
</table>

## Why told this way

The polished result is on GitHub already. What a CV and a repo README *can't* show is the reasoning — the moment a signature detector let a known-malicious file through, or the hour I spent reading a Kubernetes `403` as an RBAC denial when it was a ResourceQuota. **That reasoning is the part that's hard to fake and the part that matters in an interview.** So that's what these pages foreground.

Across all three you'll see the same instinct from [whoami](../whoami.md): build it, watch it fail, rewrite it — and assume the input is hostile.
