# Article 50 — Transparency obligations for certain AI systems

## Dates (checked 8 December 2026)

Article 50 applies from 2 August 2026. Regulation (EU) 2026/1744 (the Digital Omnibus on AI) added Article 111(4), which gave providers of generative AI systems placed on the market before 2 August 2026 until 2 December 2026 to comply with the machine-readable marking duty in Article 50(2). That transition has ended. Sources: [Regulation (EU) 2024/1689](https://eur-lex.europa.eu/eli/reg/2024/1689/oj/eng), [Regulation (EU) 2026/1744](https://eur-lex.europa.eu/eli/reg/2026/1744/oj/eng), [Commission Article 50 guidelines (C/2026/6005)](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=OJ%3AC_202606005), [Code of Practice on Transparency of AI-generated Content](https://digital-strategy.ec.europa.eu/en/policies/code-practice-ai-generated-content).

## Obligation (paraphrased)

Providers and deployers of certain AI systems — including interactive systems, emotion-recognition, biometric categorization, and generative AI producing synthetic audio / image / video / text — must meet specified transparency obligations. For generative systems, outputs must be marked as artificially generated or manipulated in a machine-readable format, where technically feasible.

## CertifiedData primitives that contribute

### `manifest-certification`
A manifest can certify an `output` or `published-page` artifact, producing a signed certificate that binds the content hash to:
* The model and prompt that produced it
* Retrieval sources (for RAG pipelines)
* Policy context (what policy ID authorized publication)
* Lineage back to upstream datasets

This is a concrete **machine-readable marker**: the verify URL plus signature prove the content is AI-generated and traceable to its production pipeline.

### `signed-receipt`
For agent-commerce flows that authorize generation or publication, the signed receipt records **which agent, acting under which policy, produced what**. Useful for the accountability chain behind a piece of generated content.

### `public-registry`
Durable, queryable public record. An end user, journalist, or regulator can look up any certified artifact and see its AI-generated provenance.

## What remains the deployer's responsibility

* **User-facing labeling** — visible marks like "AI-generated" on media surfaces. CertifiedData produces the machine-readable layer; the visible layer is your product.
* **Consent flows** where applicable (emotion recognition, biometric categorization).
* **Media watermarking** — CertifiedData signs *about* content; it does not embed watermarks *inside* media bitstreams. Use a media-watermarking tool alongside for full coverage.
* **Disclosure timing** — ensuring notification happens at first interaction.

## Where to see it live

* [syntheticdatanews.com/eu-ai-act/article-50](https://syntheticdatanews.com/eu-ai-act/article-50): editorial guide to Article 50 with ten content-type pages
* [certifieddata.io/eu-ai-act/article-50](https://certifieddata.io/eu-ai-act/article-50): which records can support an Article 50 evidence file
* [certifieddata.io/manifest](https://certifieddata.io/manifest) — manifest-based certification
* [certifieddata.io/certified-publishing](https://certifieddata.io/certified-publishing) — publishing flow
* [certifieddata.io/agent-commerce](https://certifieddata.io/agent-commerce) — signed receipts
