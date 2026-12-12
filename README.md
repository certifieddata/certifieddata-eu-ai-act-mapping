# certifieddata-eu-ai-act-mapping

## Direction: agent acquisition and evidence

The public mapping helps humans and agents evaluate which evidence types may support specific obligations. Maintain dated citations, exact scope, versioned machine-readable mappings and limitations; no claim that a certificate or receipt establishes regulatory compliance. Encourage corrections and independent use.


A public, machine-readable mapping from **EU AI Act** articles to the **CertifiedData records** that can support parts of each obligation. You can use it in procurement reviews or audits, and anyone can suggest a correction.

> **Not legal advice.** CertifiedData engineers maintain this mapping and check it against the published Regulation text. For your own situation, read the Act and talk to counsel.

## Getting started

1. **Read the mapping:** [`mapping.md`](./mapping.md) for people, [`mapping.json`](./mapping.json) for tools.
2. **Certify an artifact in CI:** the [CertifiedData Certify GitHub Action](https://github.com/certifieddata/certifieddata-manifest-examples) notarizes a file or manifest and returns a certificate ID and a public verify URL. It is [available on GitHub Marketplace](https://github.com/marketplace/actions/certifieddata-certify).

   ```yaml
   - uses: certifieddata/certifieddata-manifest-examples@v1
     id: certify
     with:
       file: manifest.json
   ```
3. **Verify independently:** use the [public verifier](https://certifieddata.io/verify), or verify offline with the [`@certifieddata/verify`](https://github.com/certifieddata/certifieddata-public) toolkit. No account is needed to verify.
Pricing: [certifieddata.io/pricing](https://certifieddata.io/pricing)

## Background reading

Synthetic Data News has plain-language guides to the Act:

* [EU AI Act guide](https://syntheticdatanews.com/ai-governance/eu-ai-act)
* [Article 50 transparency guide](https://syntheticdatanews.com/eu-ai-act/article-50): chatbots, synthetic content, deepfakes, marking and labelling, with checked dates and official sources
* [Article 10](https://syntheticdatanews.com/ai-governance/standards/eu-ai-act-article-10-data-governance), [Article 12](https://syntheticdatanews.com/ai-governance/standards/eu-ai-act-article-12-record-keeping) and [Article 13](https://syntheticdatanews.com/ai-governance/standards/eu-ai-act-article-13-transparency)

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

| Article | Topic | Related CertifiedData records |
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

Point to `mapping.json` directly. It is versioned and keyed by article number, so review tools can read it.

### In a due-diligence review

Each `articles/article-*.md` file lists:

* The obligation (in plain language with a pointer to the Act)
* The CertifiedData records that can support it
* What remains your responsibility
* Links to live demonstration surfaces on certifieddata.io

### In your own AI inventory

You can use the `primitives` keys from `mapping.json` as tags in your own list of AI components. CertifiedData artifacts carry the same keys in their metadata.

## Corrections & contributions

1. Fork the repo
2. Edit the relevant `articles/article-*.md` file
3. Run `node scripts/generate-mapping-json.mjs` to regenerate `mapping.json`
4. Open a PR with citations to the Act text where relevant

## License

MIT. See [LICENSE](./LICENSE).
