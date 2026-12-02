# ScriptSync

**Verified drug-label agents for clinicians.** A proof of concept built at **VTHacks 14** (Virginia Tech, Sept 2026) by a team of 4, for the GoDaddy Agent Name Service (ANS) and Impiricus HCP engagement tracks.

A doctor asks a drug question in chat. Each drug has its own small agent that answers **only with verbatim quotes from that drug's FDA label**, and signs every answer. The doctor's assistant finds those agents, **checks each agent's identity before trusting it**, and blocks impostors before anything they say reaches the screen.

## The problem

Clinicians get drug information from many sources and can't easily tell which ones are genuine. As AI agents start talking to other agents, that gets worse: a lookalike agent could feed a doctor wrong information. ScriptSync asks one question before anything else: **is this agent really who it claims to be?**

## What the demo does

- **Interaction check.** Ask "Can simvastatin be taken with clarithromycin?" Both agents answer independently from their own labels, and both flag the other drug as a contraindication (simvastatin §4, clarithromycin §4.5). The assistant shows the passages side by side, with a *possible overlap* note for clinician review.
- **Impostor blocking.** Lookalike domains, expired identities, replayed messages and revoked versions are blocked before their text is shown, with a plain-English reason.
- **Honest gaps.** If no verified agent has a passage on a topic, the answer says *Not covered*. It never makes something up.
- **No patient data.** Text that looks like a patient identifier (names, dates of birth, MRNs, phone numbers) is refused before it's sent to any agent. Questions are never stored, only their length and a short fingerprint for the audit log.
- **Doctor controls.** Allowed sources, verified-only mode, and an exportable audit log.

## How identity verification works

Each agent has an **Ed25519 key pair**. Its public key is published in DNS on a domain we control (`_agentid.<drug>.scriptsync.health`). Before trusting an agent, the assistant:

1. **Looks up the agent's key in DNS** (live).
2. **Challenges the agent to sign a fresh random value.** The signature is checked against the key from DNS, never against a key the agent provides itself (live). This proves the assistant is talking to the real agent, not something replaying or impersonating it.
3. Checks a registration log and revocation status (*simulated in this prototype*, and labelled that way in the UI).

The agents are also registered in **GoDaddy's Agent Name Service**, a public registry for agent identity, at `agent.scriptsync.health` and `agentb.scriptsync.health`.

## How answers are produced

The agents never write medical text. A selector (Claude when an API key is set, otherwise deterministic keyword matching) **only picks which label sections are relevant**. The server then returns those sections **word for word** from the FDA label data. The tests check that every returned passage appears exactly in the label file.

## Architecture

```
web UI ──► doctor's assistant (FastAPI) ──► simvastatin label agent ──► labels/simvastatin.json
              │  verify identity                clarithromycin label agent ─► labels/clarithromycin.json
              │  merge, overlaps, gaps          (FDA label text from DailyMed / openFDA)
              └─► impostor agents (demo mode only), blocked at verification
```

**Stack:** Python (FastAPI), Ed25519 signatures, DNS-over-HTTPS lookups, GoDaddy ANS, Claude (optional), TypeScript/Node, plain HTML/CSS/JS, GitHub Actions CI, Railway.

## My role

I built the **brand agents and the identity layer** in Python (`brand_agent/`, `common/`): the per-drug label agents, Ed25519 agent identity, DNS key publishing, and the signed-challenge check that proves the assistant is talking to the real agent. I also registered the agents with **GoDaddy's Agent Name Service**. Kyle built the doctor's assistant and web UI. Miles built the Node ANS verification service.

## What's real vs. simulated

This was a hackathon proof of concept, so here is exactly what is real:

- **Live:** DNS key lookup, signed-challenge identity check, verbatim FDA label passages, patient-data guard.
- **Simulated:** the registration-log and revocation checks; answer signing uses a shared demo key.
- **Scope:** two drugs (simvastatin and clarithromycin), with answers drawn from the contraindications, interactions, dosing, indications and geriatric-use sections.
- **Not medical advice.** The tool never recommends a drug, dose or treatment. Overlap notes are cross-references for a clinician to review.

## Where this could go

In production, each manufacturer or pharmacy would run its own verified agent under its own domain. A doctor's assistant could then consult pharmacy agents about a specific case (using non-identifying clinical details only, behind strict patient-data guardrails) and prepare an order that **only a clinician can confirm**. The identity layer in this project is the part that has to exist first: before agents act on medical information, each side has to know who it's talking to.

## Run it locally

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
python scripts/serve.py          # agents + assistant + web UI on http://127.0.0.1:8080
```

Tests: `python -m unittest discover -s tests -t . -p "test_*.py"` (run in CI on every pull request).
