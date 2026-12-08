# certifieddata-eu-ai-act-mapping

A public, machine-readable mapping from **EU AI Act** articles to the **CertifiedData primitives** that satisfy — in whole or in part — the corresponding obligations. Intended as procurement evidence, auditor reference, and a living document the community can correct.

> **Not legal advice.** This mapping is maintained by CertifiedData engineers and reviewed against the published Regulation text. Read the Act, consult counsel, and verify fit for your specific use case.

## Developer on-ramp

Turn the mapping into evidence you can produce today:

1. **Read the mapping:** [`mapping.md`](./mapping.md) for people, [`mapping.json`](./mapping.json) for tools.
2. **Certify an artifact in CI:** the [CertifiedData Certify GitHub Action](https://github.com/certifieddata/certifieddata-manifest-examples) notarizes a file or manifest and returns a certificate ID and a public verify URL. It is [available on GitHub Marketplace](https://github.com/marketplace/actions/certifieddata-certify).

   ```yaml
   - uses: certifieddata/certifieddata-manifest-examples@v1
     id: certify
     with:
       file: manifest.json
   ```
3. **Verify independently:** use the [public verifier](https://certifieddata.io/verify), or verify offline with the [`@certifieddata/verify`](https://github.com/certifieddata/certifieddata-public) toolkit. No account is needed to verify.
4. **Try it free:** the first dataset certificate, public verification, 3 notarizations and the Evidence Gap Check cost nothing ([pricing](https://certifieddata.io/pricing)). After that: $99 per certificate, $5 per notarization (5 for $15).
5. **Need it done for one workflow?** The [Evidence Pack](https://certifieddata.io/evidence-pack) is a $2,500 fixed-fee engagement delivered in 10 business days. It supports evidence for your own compliance work; it is not legal advice or an audit.

Background reading: Synthetic Data News covers the Act in its [EU AI Act guide](https://syntheticdatanews.com/ai-governance/eu-ai-act), including the [Article 50 transparency guide](https://syntheticdatanews.com/eu-ai-act/article-50) (chatbots, synthetic content, deepfakes, marking and labelling, with verified dates and official sources), including [Article 10](https://syntheticdatanews.com/ai-governance/standards/eu-ai-act-article-10-data-governance), [Article 12](https://syntheticdatanews.com/ai-governance/standards/eu-ai-act-article-12-record-keeping) and [Article 13](https://syntheticdatanews.com/ai-governance/standards/eu-ai-act-article-13-transparency).

## What's here

```
.
├── mapping.md                             # Human-readable overview
├── mapping.json                           # Machine-readable mapping (stable schema)
├── articles/                              # One file per covered article
│   ├── article-9-risk-management.md
│   ├── article-10-data-governance.md
│   ├── article-12-record-keeping.md
│   ├── article-13-transparency.md
│   ├── article-15-accuracy-robustness.md
│   ├── article-19-documentation.md
│   └── article-50-transparency.md
└── scripts/
    └── generate-mapping-json.mjs           # Regenerate mapping.json from the markdown files
```

## Covered articles (high-risk system obligations + transparency)

| Article | Topic | Primary CertifiedData primitive |
|---|---|---|
| 9 | Risk management system | Decision Ledger · Artifact registry · Transparency center |
| 10 | Data and data governance | Certified dataset lineage · Manifest submission · Dataset fingerprints |
| 12 | Record-keeping | Decision Ledger (signed decisions) · Signed certificates |
| 13 | Transparency and information to deployers | Public verification URLs · `/.well-known/signing-keys.json` · OpenAPI spec |
| 15 | Accuracy, robustness and cybersecurity | Ed25519 signatures · RFC 8785 canonicalization · Independently verifiable evidence |
| 19 | Automatically generated logs | Decision Ledger (tamper-evident append-only signed records) |
| 50 | Transparency for certain AI systems | Manifest-based certification for generated content · Signed receipts for agent-commerce outputs |

See [`mapping.md`](./mapping.md) for the full text and [`mapping.json`](./mapping.json) for the machine-readable form.

## Using the mapping

### In a procurement response

Reference `mapping.json` directly — it's stable, versioned, and keyed by article number so procurement-review tools can parse it.

### In a due-diligence review

Each `articles/article-*.md` file lists:

* The obligation (in plain language with a pointer to the Act)
* The CertifiedData primitives that satisfy it
* What remains your responsibility
* Links to live demonstration surfaces on certifieddata.io

### In your own SBOM-like AI BoM

Use the `primitives` keys from `mapping.json` as tags in your AI Bill of Materials. Every CertifiedData artifact carries these same primitives in its metadata.

## Corrections & contributions

1. Fork the repo
2. Edit the relevant `articles/article-*.md` file
3. Run `node scripts/generate-mapping-json.mjs` to regenerate `mapping.json`
4. Open a PR with citations to the Act text where relevant

## License

MIT — see [LICENSE](./LICENSE).
