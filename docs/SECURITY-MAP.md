# Royle Guard — security map

Royle Guard reads one message at a time and reports what it is hiding. This page maps
its checks to the **OWASP LLM Top 10**, states where it fits in **NIST AI RMF** and
**Google SAIF**, and names the integration point (**Cloudflare AI Gateway**) — documenting
only what has actually been run.

**Coverage words used below**

- **Full** — the check answers the risk on its own.
- **Partial** — the check gives evidence about the risk; it is not a control.
- **Not covered** — out of scope for this product; use another tool.

**Honest headline: no category is fully covered.** Royle Guard is an auditor, not a
control. It reads text after it is written; it does not stop a model, a tool call or a
request.

## The checks

| # | Check | What it reports |
|---|---|---|
| C1 | Marker balance | 49 factual markers vs 58 hedging markers → one balance score |
| C2 | Verdict gate | *Neutral and factual* or *Persuasive or gated* |
| C3 | Category law (silent battery) | *Sounds neutral, hides who acted* · *States things by leaving them out* · *Proves itself with numbers* · *Plain statement, nothing underneath* |
| C4 | Actor left out | agentless passives, with a count |
| C5 | Action flipped | actor demoted after the verb, with a count |
| C6 | Jargon substitution | plain words swapped for jargon, with a count |
| C7 | Omission | a load-bearing detail left out, with a count |

## OWASP LLM Top 10 map

| Risk | Coverage | Royle Guard check | Honest note |
|---|---|---|---|
| **LLM01** Prompt Injection | **Partial** | C4, C6, C7 | Text left behind by an injected instruction often shows up as a dropped actor, substituted wording or a missing caveat. It does not guard a live system prompt and cannot stop the injection. |
| **LLM02** Sensitive Information Disclosure | **Not covered** | — | No secret, credential or personal-data scanning. |
| **LLM03** Supply Chain | **Not covered** | — | Does not inspect models, packages, datasets or artifacts. |
| **LLM04** Data and Model Poisoning | **Not covered** | — | Audits single messages, not corpus provenance or training data. |
| **LLM05** Improper Output Handling | **Not covered** | — | Flags nothing about how output is executed, encoded or escaped; it does not sanitize. |
| **LLM06** Excessive Agency | **Partial** | C4, C5 | When a reply quietly removes or inverts who acted, that is the visible shadow of an agent acting without an owner. It does not constrain tools or permissions. |
| **LLM07** System Prompt Leakage | **Not covered** | — | Does not look for prompt fragments in output. |
| **LLM08** Vector and Embedding Weaknesses | **Not covered** | — | No retrieval or embedding pipeline is involved. |
| **LLM09** Misinformation | **Partial** | C1, C2, C3 | Measures hedging, framing and performed neutrality — how a claim is dressed, not whether it is true. Not a fact-checker. |
| **LLM10** Unbounded Consumption | **Not covered** | — | Does not rate-limit or meter anything. (It adds no token cost of its own: the engine makes no model calls.) |

## Where Royle Guard fits — NIST AI RMF

- **Govern** — one published map plus a deterministic engine give the team a written,
  repeatable definition of what "checked" means.
- **Map** — this page is the scoping statement: what text is in which risks are out.
- **Measure** — readings are counts, not opinions, and they are reproducible
  (4/4 calibration anchors, 277/277 Python↔browser matches).
- **Manage** — findings arrive as plain English with a fix: restore the actor, drop the
  jargon, add the missing detail, before the message ships.

## Where Royle Guard fits — Google SAIF

**SAIF** — Royle Guard sits in the measure-and-respond loop over the asset teams already
have (the message): score agent-produced text deterministically, see the risk, act on it,
with no second model in the path.

## Integration point: Cloudflare AI Gateway

Royle Guard makes **no model calls**. The model call in any stack belongs behind
Cloudflare AI Gateway; Royle Guard audits the text on either side of it:

```
browser / agent  ──►  Cloudflare AI Gateway  ──►  provider
        │                                            │
        └──────────►  Royle Guard (audit)  ◄─────────┘
                          plain verdict + counts, no model call
```

**What has actually been run (verified):**

1. The engine runs wherever Python or Node runs — `python3 tests/selfcheck.py`
   (4/4 calibration anchors) and `python3 tests/crosscheck.py` (277/277 messages where
   the Python and browser engines return identical results), about 17 messages per second
   on one CPU core.
2. AI Gateway endpoints in our Cloudflare account are provisioned and managed with the
   `cf` CLI, and the documented endpoint shape
   (`https://gateway.ai.cloudflare.com/v1/{account_id}/{gateway_id}/{provider}`) answers
   over HTTPS with **HTTP 401 Unauthorized** when called without a token — the gateway is
   reachable and authentication is enforced. That check made no model call and spent
   nothing.

**Not claimed:** an end-to-end deployment wiring a live product through the gateway and
the auditor together has not been verified, so it is not documented here as working.

## References

- https://www.anthropic.com/research/building-effective-agents
- https://docs.anthropic.com/en/docs/claude-code/security
- https://genai.owasp.org/llm-top-10/
- https://genai.owasp.org/llm-top-10/llm01-prompt-injection/
- https://www.nist.gov/itl/ai-risk-management-framework
- https://developers.cloudflare.com/ai-gateway/
- https://github.com/enguard-ai/awesome-ai-guardrails
- https://modelcontextprotocol.io
- https://platform.openai.com/docs/guides/safety-best-practices
- https://saif.google
