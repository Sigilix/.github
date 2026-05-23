# Sigilix

> *The mark of merge-ready code.*

**[Sigilix](https://sigilix.ai)** is a multi-agent AI code review GitHub App. Four domain specialists (logic, security, performance, tests) review every pull request in parallel; a synthesizer dedupes their verdicts and posts one authoritative review with inline anchored findings. It's the ensemble architecture other AI review tools don't run.

- **Marketing:** [sigilix.ai](https://sigilix.ai)
- **Docs:** [docs.sigilix.ai](https://docs.sigilix.ai)
- **App:** [app.sigilix.ai](https://app.sigilix.ai)
- **Public repos:** [`sigilix-marketing`](https://github.com/Sigilix/sigilix-marketing) · [`sigilix-docs`](https://github.com/Sigilix/sigilix-docs)

## Engineering principles

- **Specialized over general.** A single generalist model can write any review; only an ensemble of specialists writes the right one.
- **Honest scoreboards.** No 97%-accuracy banners with asterisks. We publish methodology before numbers, and audits before claims.
- **Small surface, deep correctness.** We'd rather ship one feature with a formal specification than five with hand-waved guarantees.
- **Customer code never trains a model.** Zero-retention inference, scoped permissions, no embedding stores. Read the [Sigilix security architecture](https://sigilix.ai/security) for the full picture.

## Contact

- **Support:** [support@sigilix.ai](mailto:support@sigilix.ai)
- **Security disclosures:** [security@sigilix.ai](mailto:security@sigilix.ai)
- **Sales / Enterprise:** [sales@sigilix.ai](mailto:sales@sigilix.ai)
