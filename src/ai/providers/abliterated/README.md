# Abliterated <img style="margin: 6px 13px 0px 0px" align="left" src="../../../data/images/logo_36x36.png" />

A survey of hosted API providers that serve abliterated or uncensored LLMs. It compares them on
KYC requirements, cost, reputation and how far their privacy claims can be trusted.

### Quick links
- [.. up dir](..)
- [Overview](#overview)
  - [Abliterated vs uncensored](#abliterated-vs-uncensored)
  - [Caveats](#caveats)
- [Main Providers](#main-providers)
  - [Comparison](#comparison)
  - [Venice](#venice)
  - [Featherless](#featherless)
  - [NanoGPT](#nanogpt)
  - [abliteration.ai](#abliterationai)
  - [OpenRouter](#openrouter)
  - [ArliAI and Infermatic](#arliai-and-infermatic)
- [Providers to Avoid for Privacy](#providers-to-avoid-for-privacy)
- [Long Tail](#long-tail)
- [Privacy](#privacy)
  - [Routers vs first-party hosts](#routers-vs-first-party-hosts)
  - [Confidential computing](#confidential-computing)
  - [Self-hosting](#self-hosting)
- [Recommendations](#recommendations)

## Overview

### Abliterated vs uncensored
***Abliteration*** is a technique that finds the "refusal direction" in a model's internal
activations and removes it from the weights. The result is the same base model with its refusal
behavior largely stripped out, without retraining. Abliterated weights are typically published on
Hugging Face by community authors such as `huihui-ai` and `mlabonne`.

***Uncensored*** is a looser marketing term. It may mean an abliterated model, a fine-tune trained
to comply (e.g. Dolphin), or just a relaxed system prompt. Several providers don't say which
method they used, so "uncensored" does not always mean abliterated.

### Caveats
* Most comparison data comes from provider docs and comparison blogs. Several of those blogs are
  written by competing vendors, and none of the privacy claims below has been independently
  audited.
* Prices and model catalogs change month to month. The figures here are a snapshot from late 2026;
  check each provider's pricing page before committing.
* Even abliterated models on reputable hosts still block clearly illegal content, and most terms
  of service restrict use to legal purposes.

## Main Providers

### Comparison
Prices are US$ per 1M tokens, `input / output`.

| Provider                                   | KYC / signup                                          | Payment                                      | Example cost                       | Privacy claim                                           |
| ------------------------------------------ | ----------------------------------------------------- | -------------------------------------------- | ---------------------------------- | ------------------------------------------------------- |
| [Venice](https://venice.ai)                | No ID check; email, or no account via wallet / `x402` | Card, crypto, USDC per request, staked `VVV` | `0.20 / 0.90` (Uncensored 1.2)     | No prompt storage on *Private* models                   |
| [Featherless](https://featherless.ai)      | Email account                                         | Card subscription                            | `$10`–`$75+`/mo flat               | Never logs API prompts or completions                   |
| [NanoGPT](https://nano-gpt.com)            | None; no account or email needed                      | Card from `$1`, crypto from `$0.10`, Monero  | `1.25 / 2.25` (GLM 5.3 Uncensored) | Logging off by default; optional zero-retention routing |
| [abliteration.ai](https://abliteration.ai) | Email account                                         | Prepaid from `$5`, plans from `$10`/mo       | `3.00 / 5.00` (Large v2)           | In memory only, no training                             |
| [OpenRouter](https://openrouter.ai)        | Email account                                         | Card (Stripe), crypto (Coinbase)             | `0.20 / 0.90` (Venice Uncensored)  | Zero-retention option, depends on upstream              |
| [ArliAI](https://arliai.com) / Infermatic  | Email account                                         | Subscription                                 | `$9`–`$160`/mo flat                | No logs claimed                                         |

### Venice
The best-known privacy-focused uncensored provider. Its API is OpenAI-compatible.

* **KYC** — no identity verification. Besides a normal email account, there are two low-identity
  routes: sign in with an Ethereum wallet, or pay per request in USDC on Base with the `x402`
  protocol, which needs no Venice account at all
* **Cost** — Venice Uncensored 1.2 at `0.20 / 0.90`, Abliterated Large V2 at `3.00 / 5.00`, GLM 5.3
  Flash Uncensored at about `0.165 / 0.55`. Pro chat plan is `$18`/mo. Staking the `VVV` token mints
  `DIEM`, where each `DIEM` gives `$1`/day of API credit
* **Privacy** — chat history is stored in the browser, not on Venice servers. Models labelled
  ***Private*** are not retained. Models labelled ***Anonymized*** are proxied to an upstream
  provider that may keep prompts under its own policy
* **Reputation** — widely cited and well established, but closely tied to its own crypto token.
  Some users report it has become more restrictive over time, and some say it costs more than
  competitors

### Featherless
A subscription host with the largest catalog of community abliterated models, served directly
from Hugging Face weights.

* **KYC** — none beyond an email account
* **Cost** — flat monthly plans priced by concurrency rather than tokens, roughly `$10` (Basic),
  `$25` (Premium) and `$75+` (Scale). Its own pages disagree on exact plan prices
* **Privacy** — official docs state API prompts and completions are not logged and are processed
  in real time only
* **Reputation** — around 1,400 models tagged abliterated. Context is typically limited to about
  32K tokens, and quality varies widely because most models are third-party community uploads

### NanoGPT
A pay-per-prompt router across hundreds of models, with a small uncensored subset.

* **KYC** — the lowest-identity option: no account or email required, balance is tied to the
  session
* **Cost** — pay per token with no minimum subscription (optional `$12`/mo plan). GLM 5.3
  Uncensored at `1.25 / 2.25`, GLM 5.3 Flash Uncensored at `0.20 / 0.80`. Deposits from `$1` by
  card or `$0.10` in crypto; Monero is a popular payment method
* **Privacy** — conversations are stored locally and API logging is off by default. A
  zero-retention routing option exists. Because it is a router, the upstream host's terms still
  apply, and some routes allow training
* **Reputation** — well regarded in privacy communities. Only about 52 of its 608 text models are
  uncensored, and it often doesn't say how a model's refusals were removed

### abliteration.ai
A first-party host that runs its own abliterated models. Venice resells some of them.

* **KYC** — email account, free tier with no card
* **Cost** — Large v2 at `3.00 / 5.00`, Large Flash at `1.00 / 2.00`. Prepaid credit from `$5`,
  plans from `$10`–`$20`/mo
* **Privacy** — requests are processed in memory and not stored or used for training. US hosting
  by default, with an EU residency option
* **Reputation** — aimed at security and red-team work, with a policy gateway and audit logs.
  Terms limit security testing to authorized engagements

### OpenRouter
The large, well-funded router covered on the [Providers](../README.md) page.

* **KYC** — email account
* **Cost** — credits bought by card via Stripe or crypto via Coinbase, with a fee on purchases.
  Crypto payments are never refundable
* **Privacy** — prompts are not stored unless you opt in, and a zero-data-retention mode is
  available. Retention ultimately depends on the upstream provider, and all traffic is screened for
  CSAM
* **Reputation** — highly reputable, but offers essentially no abliterated models. Its main
  uncensored option is Venice Uncensored (a Dolphin Mistral fine-tune), which also has a free,
  rate-limited variant

### ArliAI and Infermatic
Subscription hosts popular in the roleplay and creative-writing community.

* **KYC** — email account
* **Cost** — flat subscriptions priced by concurrent requests; roughly `$15`–`$160`/mo for ArliAI and
  `$9`–`$49`/mo for Infermatic. ArliAI also has a free tier
* **Privacy** — both claim zero logging. ArliAI's public statement on this dates from 2024
* **Reputation** — Infermatic has drawn criticism for declining model quality and moderation

## Providers to Avoid for Privacy
These providers serve abliterated models but log or inspect prompts by default:

* **Experiential Labs** — captures prompts by default; turning that off needs the `$20`/mo Pro plan
* **Morph** — keeps requests up to 30 days, and requests to abliterated models may be reviewed by a
  person. Access also requires a manual review and a business email
* **UncensoredLLM.ai / PentestLLM** — every message is classified by a third-party moderation API,
  and the flags are kept

## Long Tail
There are dozens of small resellers, many only months old, including Refuseless, OpenUncensored,
Dagon Inference, MartLLM, UncensoredLabs, Silk Compute and Lutheos. Several advertise no KYC,
crypto (including Monero) and zero retention, and some are the cheapest options available.

Treat them with caution:
* Most resell models running on someone else's GPUs, so their "zero retention" promise does not
  cover the actual host. UncensoredLabs states this explicitly in its own FAQ
* Little or no independent track record exists for most of them
* Some comparison lists that rank them highly use affiliate links

## Privacy
No provider here can *guarantee* privacy. Every claim in the tables above is a policy statement
you have to take on trust.

### Routers vs first-party hosts
A ***router*** (NanoGPT, OpenRouter, Venice's Anonymized models, most long-tail resellers) forwards
your request to another company's GPUs. Its "no logs" promise only covers its own servers, not the
host that actually runs the model. A ***first-party host*** (Featherless, abliteration.ai, Venice's
Private models) runs the model itself, so there is one less party to trust.

### Confidential computing
Providers that run models inside GPU ***trusted execution environments*** (TEEs) return a signed
attestation showing what code processed the request. This is the only kind of privacy claim a
customer can verify rather than trust. Examples include Phala, RedPill, NEAR AI Cloud and Lebrel.
Their abliterated catalogs are smaller than the mainstream hosts.

### Self-hosting
The only real guarantee is to download abliterated weights from Hugging Face and run them on your
own hardware, or on a rented GPU you control. See [Models](../../models/README.md) for the base
models most abliterated variants are built from.

## Recommendations
* **Least identity exposure** — NanoGPT paid with Monero, or Venice through `x402`
* **Widest model selection** — Featherless
* **Strongest privacy policy from a first-party host** — abliteration.ai or Venice *Private* models
* **Verifiable privacy** — a TEE provider, or self-hosting

**References**
* [Abliterated LLM API price comparison](https://github.com/shakeebshams/abliterated-llm-apis)
* [Uncensored LLM API directory](https://llmmodels.org/api-providers/uncensored/)
* [Featherless privacy and logging](https://featherless.ai/docs/privacy-and-logging)
* [Featherless abliterated models](https://featherless.ai/models?training=abliterated)
* [Venice VVV and DIEM](https://docs.venice.ai/overview/vvv-diem)
* [Venice x402 API access](https://docs.venice.ai/guides/integrations/x402-venice-api.md)
* [Watchman Privacy on NanoGPT](https://watchmanprivacy.substack.com/p/nanogpt-overlord-intermediary)
* [OpenRouter CSAM screening](https://openrouter.ai/blog/announcements/csam-screening/)
* [OpenRouter terms](https://openrouter.ai/terms)
* [Model host primer](https://rentry.org/modelhostprimers)
