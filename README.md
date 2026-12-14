# Cortex hackathon results — unattended experiment runs

Evidence from the live #180 experiment batches run on 14 December 2026 against
the Cortex iRODS dataset host, with Kimi K3.1 Pro agents in OpenShell sandboxes
behind Captain Shield.

## What is here

`run180/` is a copy of the operator's run directory, one folder per batch.

| Folder | Contents |
|---|---|
| `batch` … `batch-7` | One folder per stage: `outputs/` (the published evidence, manifest and envelope), `transcript.jsonl` (everything the agent did), `shield-audit.jsonl` (every model request, its route and cost), `effective-policy.json`, `cleanup.json`, and `result.json` listing every file with its SHA-256 |
| `shield-registry*` | The batch Shield's own ledger per batch: per-stage audits, admissions, the reply-cap log |
| `plan*.json` | The frozen plan each batch ran, with its approval reference, pins and deadline |
| `runtime.json`, `agent.json` | The operator's runtime configuration. No key or token value is stored in either |
| `qualification/` | The RUN-00 runtime qualification receipt, produced without a model call |

The `wheels/` directory (48 MB of hash-pinned third-party Python wheels for the
discovery image) is deliberately excluded.

## Results

Batch 6 produced **nine verified stage bundles**; batch 7 reran the full plan
after a sort-order bug in the adapter was fixed. See
[`run180/batch-6/report.html`](run180/batch-6/report.html) and
`findings.html` in each batch.

Scientifically the runs reproduced Lee 2026's own mechanism claim rather than
discovering anything new, and they produced one clean negative:

- Two independent proposers converged on **H-151, a STING inhibitor**, one from
  the target and action, the other from the measured phenotypes. The chemistry
  proposer **abstained**, because the paper identifies H-151 only by vendor
  catalogue number, with no structure or selectivity data.
- Blinded reviewers split as designed: biology accepted a qualified,
  pathway-level match; chemistry abstained on identity.
- **None of the 171 Informer compounds** hits cGAS, STING, TBK1, IRF3 or MEF2 by
  name or gene field. The nearest, MRT67307, trebles phagocytosis but collapses
  cell counts to 17.6%, which reads as toxicity rather than a hit.

Every stage is marked `bundle_verified`, and the authoritative copies of the
published artifacts live on the dataset host, sealed by each run's envelope.

## Provenance and limits

- Model: `moonshotai/kimi-k3.1-pro` via OpenRouter to Fireworks with zero data
  retention, enforced per request by Shield.
- Each agent ran in an OpenShell 0.1.12 sandbox with bash plus four MCP tools;
  its token was scoped to the approved collections and revoked at cleanup.
- Stage limits: 120 requests, 30 minutes, USD 15 each; see each plan.
- `committed_usd` in a result is a reservation-based upper bound, not an
  invoice. A reply lost upstream keeps its full reservation.
- Claims in `evidence.json` are the agents' own, pending human review.

## Licence

Lemma Ventures AG's own content is licensed under [CC BY 4.0](LICENSE). Excerpts from Lee et al. 2026 (*Nature*) remain under CC BY-NC-ND 4.0, and excerpts from the AD Informer Set paper (Potjewyd et al. 2022) remain under CC BY 4.0. See [`NOTICE.md`](NOTICE.md) for the full attributions.
