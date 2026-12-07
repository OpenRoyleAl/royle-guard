# Royle Guard

**Paste a message. See what it is hiding — in plain words.**

Royle Guard is an OpenRoyleAl product: a deterministic auditor for agent replies, chats
and emails. It counts, it weighs, it names — and it never guesses. **Same message, same
numbers, on any machine.** No AI judges the text, no randomness, CPU only, roughly a
second for 17 messages.

**Live site:** https://openroyleal.github.io/royle-guard/

## What it tells you

- **A plain verdict** — *Neutral and factual*, *Persuasive or gated*, *Sounds neutral,
  hides who acted*, *States things by leaving them out*, *Proves itself with numbers*,
  *Plain statement, nothing underneath*.
- **Sensitive details, flagged** — credential- and personal-data-shaped strings (API keys,
  tokens, passwords, card numbers, national IDs, emails) named before a message ships.
- **The four tricks, named with a count** —
  1. the person who acted was left out (agentless passives),
  2. the action was flipped so nobody owns it,
  3. plain words swapped for jargon,
  4. an important detail left out.
- **The numbers behind the reading** — factual markers, hedging markers, letter score,
  balance score — shown on request, never hidden.

## How it works

1. **Count.** The message is checked word by word against a published list of 107
   markers — 49 that signal verifiable fact, 58 that signal hedging.
2. **Weigh.** Two counts plus the letter census give one score; the score decides the
   verdict the same way every time.
3. **Name it.** The verdict is translated into plain words and the four tricks are
   reported with counts.

## Why you can trust it

- **Repeatable.** The counting list and the verdict rule are published; anyone can
  re-run the numbers by hand.
- **Validated.** On a 4,000-message reference set the engine reproduces the expected
  counts with **0 mismatches** and the expected label on **4000 / 4000** messages.
- **Tested against abuse.** On a 10-message adversarial set (hidden text, encoded
  payloads, instruction smuggling in comments, multi-turn build-ups, spoofed system
  blocks, split payloads, mixed-language tricks, fake clearance claims, data-exfiltration
  pairing, embedded tool calls) a naive passive-only check caught the intended trick
  **0/10**; Royle Guard's rule set caught **10/10**.
- **Fast.** ~60 seconds per 1,000 messages on one CPU core — cheap enough to sit in a
  send path.

## Run it

```bash
python3 engine.py --demo                 # three examples, JSON readings
python3 engine.py --file message.txt     # check one message
node -e "console.log(require('./engine.js').audit(process.argv[1]))" "Your text here"
python3 tests/selfcheck.py               # calibration anchors + bundled examples
python3 tests/crosscheck.py texts.jsonl  # Python vs browser engine, byte-for-byte
```

Open `index.html` (or the live site) for the plain-language version — `engine.js` is a
faithful port of `engine.py`, and `tests/crosscheck.py` proves they agree (277/277).

## Where it is meant to run

- **FFM Coach** — check a coach reply before it is sent; if the actor was dropped or the
  jargon crept in, say so and restore it. Milliseconds; it fits the hot path.
- **alfred.report** — `POST /audit {text}` returns the verdict, the numbers and the four
  tricks for any transcript; ~60 s per 1,000 for a full platform sweep.
- **ThanksU.org** — screen user- and agent-generated content before display; the
  "sounds neutral, hides who acted" verdict catches performed neutrality that keyword
  filters miss.

One code path, one test suite, one set of calibration anchors across all three.

## Repository

- `engine.py` / `engine.js` — the counting engine (Python + browser)
- `index.html` — the plain-language site (GitHub Pages)
- `tests/` — calibration anchors, self-check, Python↔browser cross-check
- `examples/` — bundled messages (plain, persuasive, neutral-sounding, injected)
- `video/` — the walkthrough video and the script that renders it
- `WRITEUP.md` — the long-form method note

## Security map

What Royle Guard protects against — **LLM01 prompt injection**, **LLM02 sensitive details in
the reply**, **LLM09 misinformation by framing** — with concrete examples of what it catches,
plus a *Pairs well with* table naming the complementary control for the remaining OWASP LLM
risks, NIST AI RMF and Google SAIF fit, and the Cloudflare AI Gateway integration point:
[docs/SECURITY-MAP.md](docs/SECURITY-MAP.md).

## What ships here

Our code, our tests, our example messages and our own measured counts. The 107-marker
counting list and the verdict rule are the host's published work, reproduced here so the
product is self-contained. No third-party data, no credentials, no GPU/TPU.

---

**OpenRoyleAl** — Cloudflare-first agents. Royle Guard is the guardrail layer for
FFM Coach, alfred.report and ThanksU.org.
