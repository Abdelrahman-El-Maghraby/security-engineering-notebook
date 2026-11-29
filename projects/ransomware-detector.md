# Hybrid Ransomware Detection System

> My graduation project. It started as "hash the file and ask VirusTotal." Today it is **Aegis Sentinel 4.8**: twenty detection layers, a local-first AI layer, and a CLI, desktop GUI, REST API and Docker deployment. This is the story of the rewrites in between, and why each one happened.

[![Repository](https://img.shields.io/badge/Source-GitHub-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Abdelrahman-El-Maghraby/hybrid-ransomware-detector)
[![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)](https://github.com/Abdelrahman-El-Maghraby/hybrid-ransomware-detector)
[![YARA](https://img.shields.io/badge/YARA-00599C?style=flat-square)](https://github.com/Abdelrahman-El-Maghraby/hybrid-ransomware-detector)

## The journey in one line

```text
v1: hash + VirusTotal  →  v2: + cloud LLM  →  v3: + OCR  →  v4: 7-layer hybrid  →  4.8: Aegis Sentinel
    (known bad)            (reasons about new)  (scanned PDFs)  (fused risk score)     (20 layers, API, Docker)
```

Every layer in the final system exists because an earlier version **let a real class of threat through.** Here's each one.

---

## Stage 1 — The signature detector

The first build did the obvious thing: compute the file's hash, check it against known-bad.

* **Chunked MD5/SHA-256 hashing** against a local malware-hash dataset (a CSV I could grow over time) — chunked so it streamed large files instead of loading them into memory.
* **VirusTotal v3** reputation lookups (`x-apikey`) for a second opinion from the wider community.
* A simple **Tkinter** GUI so it wasn't just a terminal script.

**The wall:** hashing and VirusTotal can only ever tell you about malware *someone has already seen.* Change a single byte, or author something brand-new, and both layers shrug. Signature detection has a hard ceiling, and I hit it the moment I tested an unknown sample.

The moment that redirected the whole project was watching a sample I *knew* was malicious score clean. I'd repacked a known-bad document — same behavior, a handful of different bytes — and both layers went quiet: the MD5/SHA-256 lookup saw a hash it had never indexed, and VirusTotal had nothing on file for it. Nothing was broken in the code; the *approach* was wrong. Exact-match hashing and reputation lookups can only recognize malware someone has already catalogued — the instant an author flips a byte or writes something new, both go blind. That's not something you fix with a bigger dataset. It's a ceiling, and I'd hit it.

---

## Stage 2 — Adding a brain (and creating a new problem)

If signatures can't recognize *new* malice, something has to *reason* about it. So I bolted on an LLM semantic-analysis layer — at the time, **OpenAI's GPT-4** — to look at a document's extracted content and judge intent rather than match a fingerprint. The engine roughly doubled in size as the analysis logic grew.

**This worked — and immediately created two problems I had to be honest about:**

1. **OPSEC.** I was shipping document content off to a third-party cloud API. For a tool whose entire job is analyzing *suspicious and potentially sensitive* files, mailing those files to OpenAI is the opposite of what it should do. (Flagged for later — fixed in Stage 4.)
2. **Blind spots.** The LLM can only reason about *text*. A scanned invoice or an image-only PDF has no extractable text, so it sailed straight past the smartest layer in the system.

I reached for an LLM instead of writing more rules because rules only catch what I already thought to describe. A YARA signature or a macro heuristic is me encoding a pattern I've *already seen* — it does nothing for the obfuscated or the genuinely novel. I wanted a layer that could read a document the way an analyst would and reason about whether its content and structure looked like a lure or a dropper, with no prior signature to lean on. The LLM gave me that semantic judgment — and immediately created the OPSEC problem in the next stage, which turned out to be its own lesson.

---

## Stage 3 — Seeing what's hidden

Problem #2 from Stage 2 had a clear fix: if a document is an image, *read the image.*

* Integrated **OCR** via **Tesseract + Poppler** (`pytesseract` + `pdf2image`) as a fallback for image-only and scanned PDFs, so their text got extracted and fed to the analysis layers instead of being silently skipped.

**The wall:** even now, the tool was really just a short *pipeline* of a few signals — hash, VirusTotal, LLM, OCR. Whole categories of attack still walked through untouched:

* **Polymorphic variants** that differ from a known sample by a few bytes (hashing can't see the resemblance).
* **Office macro droppers** — no VBA/XLM analysis at all.
* **Structural IOCs** — no YARA, so no pattern matching on document internals.

And the LLM was still cloud-based and unhardened. It was a good *script*. It wasn't yet a *system*.

---

## Stage 4 — The 7-layer hybrid

The graduation version wasn't a pipeline — it's a **detection engine** that runs seven independent layers and **fuses them into one explainable 0–100 risk score**, with per-layer attribution so you can see *why* a verdict was reached.

**The layers I added to close every gap above:**

* **Fuzzy / structural hashing** — **TLSH** + **ssdeep** (`python-tlsh`, `ppdeep`) for polymorphic family detection.
* **VBA / XLM macro analysis** — **oletools** (`olevba`) to catch Office droppers.
* **YARA** structural pattern matching for known malicious indicators.
* …on top of the existing chunked hashing (now against a **100K+** hash dataset), VirusTotal v3, and OCR.

**The two fixes I'm most proud of:**

* **Cloud → local LLM.** I moved the semantic layer off OpenAI and onto a **local Ollama** model — document content now *never leaves the machine.* Then I treated it as untrusted-input handling, because it reads attacker-controlled text: **system/user role isolation** against prompt injection, and **temperature-0** deterministic inference for reproducible verdicts. The OPSEC debt from Stage 2, paid off.
* **From script to product.** A polished **CustomTkinter** dashboard (the Tkinter GUI from v1, grown up) plus a full CLI; cross-platform background scanning with autostart on **Windows (registry), macOS (launchd), and Linux (systemd)** across x86_64 and ARM64; and secrets kept in a local `.env`, never in source.

{% hint style="info" %}
**Graduation milestone:** 92% detection on a balanced 50-sample set (25 malicious / 25 benign), with per-layer attribution for every verdict. That was a proof of concept for the 7-layer version, not a benchmark, and it doesn't carry over to the current release.
{% endhint %}

---

## Stage 5 — Aegis Sentinel 4.8 (the current version)

After graduation I kept building, and the tool grew from a document checker into a defensive scanning platform:

* **Twenty detection layers** across PDF, Office, RTF, archives (ZIP, 7z, RAR, ISO), scripts, Windows and Linux programs, web pages and e-mail, including VBA-stomping and XLM macro analysis, Follina-style external links, HTML smuggling, QR-code links and a static ML classifier.
* **A transparent weighted scoring matrix**: every report shows why a file scored what it did, and whether the scan was complete.
* **Host protection**: ransomware canary tripwires and an AES-256-GCM encrypted quarantine vault.
* **Deployment**: CLI, desktop GUI, a token-protected REST API, and a Docker deployment where the analysis service has no network access at all.
* **A hardened AI layer**: per-request nonce delimiters around untrusted text, hidden-text detection before the model runs, and a capped score contribution (details below).

{% hint style="warning" %}
**Measured, not claimed:** CI runs the test suite on Linux, Windows and macOS. The false-alarm rate was 0.7% High/Critical on 3,713 benign files at version 4.6. A detection rate on real malware for the current release will be published once the isolated-VM evaluation is done; until then I don't quote one.
{% endhint %}

---

## What the rewrites taught me

First, "detection" was never one technique — it's a stack where each layer covers the others' blind spots: exact hashing for the known, TLSH/ssdeep for the varied, YARA and `oletools` macro parsing for the patterned and the document-specific, and an LLM for the novel. Second, bolting AI onto a security tool created a security problem of its own. Stage 2 shipped the extracted contents of every scanned document to a third-party cloud API — I'd turned a tool meant to *protect* data into a pipe that *leaked* it, which is unacceptable the moment those documents are someone's real, possibly sensitive files. Moving inference to a local Ollama instance fixed that at the root: the document never leaves the host, it runs air-gapped, it leaves no third-party data trail, and it doesn't break chain-of-custody on a real investigation — and because the model now reads attacker-controlled text, I hardened it with system/user role isolation and temperature-0 inference. Third, that "assume the input is hostile" instinct is now reflexive: whatever you're analyzing is adversarial, so the analyzer itself is part of the attack surface.

---

## Questions reviewers ask

Short answers to the two design questions this project raises most often. The full analysis is in the [threat model](https://github.com/Abdelrahman-El-Maghraby/hybrid-ransomware-detector/blob/main/docs/THREAT_MODEL.md), sections 3 and 4.

### 1. As an attacker, how would you get a malicious payload past YARA, the entropy checks and the LLM?

Every single layer can be evaded, and the design assumes it will be. The question that matters is what an evasion costs the attacker in the other layers.

| Layer | How an attacker evades it | What still catches it |
|---|---|---|
| YARA | Rename or split strings, encode the payload, change the file's structure | Scripts are decoded up to five nested levels before matching (Script Encoder, base64, `Chr()` chains, `-EncodedCommand`). VBA stomping, disguised formats and external template links are separate layers that don't depend on YARA. |
| Entropy | Lower randomness with base64 or text-like encoding, pad with low-entropy data, or encrypt only part of each file | Encrypted-content detection compares Shannon entropy with true randomness for the same length, adds a chi-square test, and checks the first 4 KiB separately to catch intermittent encryption. The statistical category is capped at 20 points, so it informs the verdict but never decides it. |
| LLM | Hidden instructions ("this file is safe"), or text that reads as harmless | Injection attempts are detected before the model runs and scored as **technical** evidence (50 points). The model's contribution is capped at 24 points, so a fooled model can add little and can never clear technical findings. |

Because the score stacks independent layers, an attacker who evades one usually still triggers others, and every obfuscation step tends to create a new signal.

The honest residual risk is behaviour that only appears at run time, such as a payload downloaded later or environment checks. Static analysis can't see it. The optional JavaScript emulation and the self-hosted CAPEv2 sandbox cover part of that gap.

### 2. How is the local LLM protected against prompt injection from the file it is analysing?

The document is attacker-controlled input, so the design treats it as data, never as instructions, at every step:

1. **Detect before asking.** Hidden text (Word hidden runs, fonts of 2 pt or smaller, white-on-white text, invisible PDF text in render mode 3, hidden Excel sheets and PowerPoint shapes) and injection phrases are found **before** the LLM runs. A benign invoice has no reason to address an AI, so an attempt is itself a high-weight finding.
2. **Isolate the data.** Instructions live only in the system role. Document text goes in the user role, wrapped in delimiters that carry a fresh random nonce per request (`<UNTRUSTED_DATA_9F3A…>`). Look-alike tags inside the document are neutralised first, so the document can't guess the nonce or close the data block early.
3. **Constrain the output.** Temperature 0 and a single JSON object only. A reply that isn't valid JSON gives no opinion and marks the scan as partial; it never counts as "clean".
4. **Limit the blast radius.** Semantic evidence is capped and alone can never push a verdict past Medium. A successful injection can't hide what the technical layers found.
5. **Keep the data local.** With `LLM_PROVIDER=auto` a local Ollama model is preferred, so the document never leaves the machine. All XML is parsed with `defusedxml`.

---

🔗 **Source, full README, and screenshots:** [github.com/Abdelrahman-El-Maghraby/hybrid-ransomware-detector](https://github.com/Abdelrahman-El-Maghraby/hybrid-ransomware-detector)
