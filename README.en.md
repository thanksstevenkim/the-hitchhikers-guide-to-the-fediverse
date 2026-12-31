# The Hitchhiker's Guide to the Fediverse

[한국어 README](./README.md)

A static, bilingual directory of verified Fediverse instances. The project collects public NodeInfo and platform metadata, validates it, and publishes searchable instance data through GitHub Pages.

The repository also publishes a machine-readable software taxonomy and registry for consumers that need normalized Fediverse software identifiers.

## Public site

<https://thanksstevenkim.github.io/the-hitchhikers-guide-to-the-fediverse/>

## Public data URLs

The Pages URLs below are updated by the scheduled or manually dispatched deployment workflow. Immediately after a repository merge, they may continue serving the previous deployment until that workflow finishes.

| Dataset | Public URL | Purpose |
| --- | --- | --- |
| Healthy instance statistics | <https://thanksstevenkim.github.io/the-hitchhikers-guide-to-the-fediverse/data/stats.ok.json> | Verified instances currently displayed by the site |
| Software taxonomy | <https://thanksstevenkim.github.io/the-hitchhikers-guide-to-the-fediverse/data/software_taxonomy.json> | Maintained family and functional classifications |
| Software registry | <https://thanksstevenkim.github.io/the-hitchhikers-guide-to-the-fediverse/data/software_registry.json> | Generated software-level observations joined to the taxonomy |
| Discovery seeds | <https://thanksstevenkim.github.io/the-hitchhikers-guide-to-the-fediverse/data/instances.json> | Manually maintained peer-discovery starting points and ecosystem coverage anchors |

These files are static JSON resources. Consumers should check `schema_version` before processing them and tolerate additive fields within the same schema version.

The same tracked files are also available directly from the default branch under `https://raw.githubusercontent.com/thanksstevenkim/the-hitchhikers-guide-to-the-fediverse/main/data/`.

## Language detection provenance

`languages_detected` remains the final language list consumed by the site. Additive fields separate the evidence used to produce it:

| Field | Meaning |
| --- | --- |
| `languages_declared` | Languages declared by NodeInfo or a platform API |
| `languages_inferred` | High-confidence languages inferred from the cleaned instance description |
| `languages_document` | Document hints such as HTML `lang`; used in the final list only when stronger evidence is unavailable |
| `languages_overridden` | Languages explicitly set in the operator-only manual overrides file |
| `language_detection_version` | Version of the inference rules used for the stored result |
| `language_detection_status` | `current`, `reclassified`, `legacy_fallback`, or `manual_override` |

When the inference rules change, the collector reclassifies saved `nodeinfo_description` text once without requiring another successful request to the instance. An old label that cannot be reconstructed confidently is retained with `legacy_fallback` status.

The detector evaluates Chinese evidence independently when Chinese and Japanese or Korean appear together. It also prioritizes distinctive Armenian, Greek, Georgian, and Thai scripts, and requires extra lexical evidence before accepting noisy minority Latin-language guesses from short text. Complete detection of multilingual text written in the same script remains limited.

The reproducible review queue contains only declared/inferred conflicts and ambiguous Han-only descriptions by default:

```bash
python scripts/build_language_review_queue.py
```

Pass `--include-legacy` for a broader diagnostic queue containing every preserved legacy label. The generated `data/language_review_queue.json` file is local diagnostic output and is not published.

## Software registry

`software_registry.json` is generated from the current healthy-instance snapshot and `software_taxonomy.json`. It contains taxonomy entries even when they have no currently healthy instance, along with newly observed software that has not yet been classified.

```json
{
  "schema_version": 1,
  "taxonomy_schema_version": 1,
  "dataset_fetched_at": "2026-09-17T23:24:33Z",
  "software_count": 475,
  "software": [
    {
      "software_id": "hometown",
      "group_id": "mastodon",
      "group_type": "family",
      "deployment_kind": "federated_service",
      "classification_status": "classified",
      "healthy_instance_count": 94,
      "observed_names": ["hometown"],
      "last_observed_at": "2026-09-17T23:24:33Z"
    }
  ]
}
```

### Top-level fields

| Field | Type | Meaning |
| --- | --- | --- |
| `schema_version` | integer | Registry schema version |
| `taxonomy_schema_version` | integer | Schema version of the taxonomy used to generate the registry |
| `dataset_fetched_at` | string or `null` | Latest observation timestamp in the healthy-instance snapshot |
| `software_count` | integer | Number of objects in `software` |
| `software` | array | Deterministically ordered software entries |

### Software entry fields

| Field | Type | Meaning |
| --- | --- | --- |
| `software_id` | string | Lowercase, hyphen-normalized software identifier |
| `group_id` | string | Taxonomy group assigned to the software |
| `group_type` | string | `family`, `software`, `category`, or `fallback` |
| `deployment_kind` | string | Operational role: `federated_service`, `activitypub_enabled_site`, `federation_infrastructure`, or `unknown` |
| `classification_status` | string | `classified`, `explicit_unknown`, or `unclassified` |
| `healthy_instance_count` | integer | Unique healthy hosts currently reporting this software ID |
| `observed_names` | array of strings | Reported names ordered by frequency, then case-insensitively |
| `last_observed_at` | string or `null` | Most recent healthy observation for this software ID |

`classified` means the ID maps to a maintained non-fallback taxonomy group. `explicit_unknown` means it is retained in the taxonomy's `unknown` group for later review. `unclassified` means it was observed in healthy statistics but is not present in the maintained taxonomy.

The registry excludes observations without a software name. It also excludes `ap-tombstone`, which is an instance-retirement marker rather than a software implementation.

## Software taxonomy

`software_taxonomy.json` separates maintained classification decisions from UI code. Its top-level structure is:

```json
{
  "schema_version": 1,
  "group_order": ["mastodon", "misskey", "pleroma", "unknown"],
  "groups": {
    "mastodon": {
      "type": "family",
      "deployment_kind": "federated_service",
      "members": ["hometown"]
    },
    "unknown": {
      "type": "fallback",
      "deployment_kind": "unknown",
      "members": []
    }
  }
}
```

Group types have the following meanings:

- `family`: a software lineage such as Mastodon, Misskey, or Pleroma
- `software`: a standalone implementation displayed as its own group
- `category`: a functional grouping such as blogs, forums, video, bridges, or relays
- `fallback`: the single `unknown` review group

`deployment_kind` answers a different question from software lineage or function:

- `federated_service`: software deployed primarily as a federated service
- `activitypub_enabled_site`: general publishing software participating through ActivityPub, currently WordPress and Ghost
- `federation_infrastructure`: bridges, relays, and supporting infrastructure
- `unknown`: software whose operational role has not been classified

This distinction does not rank one participant as more "proper" than another. It allows consumers to include all verified ActivityPub hosts or report publishing/CMS deployments separately.

When a repository explicitly identifies itself as a fork of Mastodon, Misskey, Pleroma, or another maintained lineage, that family takes precedence over a functional category. API compatibility or multi-protocol support alone does not establish lineage.

## Data lifecycle

`instances.json` contains discovery seeds, while `monitored_instances.json` is the persistent canonical-host registry. The size of the monitored registry is a count of collection targets, not a count of currently healthy hosts. The collector checks that registry, writes verified records to `stats.ok.json`, and retains failures locally in `stats.bad.json` for diagnosis and recovery checks.

Optional peer discovery applies exact-host and confirmed domain-zone blocklist rules, domain-pattern heuristics, and statistical anomaly checks before manual review. A TLD alone never causes a candidate to be rejected. Individual abusive servers belong in `exact_hosts`; a domain known to generate abusive hosts for the same purpose belongs in `domain_suffixes`. Suffix matching respects DNS label boundaries.

The tracked rules live in `data/spam_domain_blocklist.json`. `--blocklist <file>` replaces that default for a local run. A historical `spam_filtered.log.json` can be passed directly as input to re-evaluate candidates after a rule change. Use separate output paths; the script rejects attempts to overwrite its input.

```bash
python scripts/filter_spam.py \
  --input data/spam_filtered.log.json \
  --output /tmp/recheck_candidates.json \
  --log /tmp/recheck_filtered.log.json

# Review both files, then collect only the candidates that passed.
python scripts/fetch_stats.py --input /tmp/recheck_candidates.json
```

### Coverage limits and seed diversity

This dataset is not a complete census of the Fediverse. It is a sample of servers that could be discovered from manually maintained seeds through public peer relationships and public APIs, and whose responses could be verified. Servers that do not publish peer lists, are not connected to the current seeds, are temporarily unavailable, or restrict access may be absent. Observed software shares and server-size distributions therefore must not be interpreted as global Fediverse market share or as the proportion of personal servers.

The site labels the broad count as **verified ActivityPub hosts**. It separately reports hosts classified as `activitypub_enabled_site`, so WordPress and Ghost publishing sites are not silently presented as conventional dedicated Fediverse services. A host with `users_total = 1` is described only as a **host reporting exactly one user**. User totals are software-reported, are not available or comparable for every implementation, and do not prove that a host is a personal server.

Seeds have two roles. A `discovery` seed is a starting point for a peer path supported by the collector. A `coverage` seed ensures that a software lineage or use case is checked directly even when it does not expose a usable peer list. The table below tracks priority coverage rather than every entry in the taxonomy. Selecting a server as a seed is not an endorsement or guarantee of its moderation or operating policies.

| Use case | Software or lineage | Representative seed | Role | Status |
| --- | --- | --- | --- | --- |
| Microblogging | Mastodon family | `mastodon.social` and 7 others | discovery | Existing |
| Microblogging | Misskey family | `misskey.io`, `aoharu.place` | discovery | Existing |
| Microblogging | Pleroma family (Akkoma) | `fe.disroot.org` | coverage | Added in this phase |
| Lightweight microblogging | GoToSocial | — | coverage | Gap |
| Forums and discussion | Lemmy | `lemmy.ml` | coverage | Existing |
| Photos | Pixelfed | `pixelfed.social` | coverage | Added in this phase |
| Video | PeerTube | `framatube.org` | coverage | Added in this phase |
| Reading and reviews | BookWyrm | `bookwyrm.it` | coverage | Added in this phase |
| Events and groups | Mobilizon | `mobilizon.fr` | coverage | Added in this phase |
| General social networking | Friendica | `friendica.world` | coverage | Added in this phase |
| Hubs and publishing | Hubzilla | `hub.netzgemeinde.eu` | coverage | Added in this phase |
| Long-form blogging | WriteFreely | `noblogo.org` | coverage | Replaced (2026-12-31) |
| Audio and music | Funkwhale | — | coverage | Gap |
| Software forges | Forgejo | — | coverage | Gap |

2026-12-31: The representative WriteFreely seed was changed from `write.as` to `noblogo.org` following repeated collection failures. `write.as` remains in the persistent monitored registry for recovery checks.

The scheduled workflow runs daily at 21:00 UTC. It collects into an isolated staging directory, builds `software_registry.json`, validates the complete dataset, promotes validated outputs, commits changed tracked data, and deploys the public Pages artifact.

## Local setup

Python 3.12 is used by CI.

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements-dev.txt
```

Refresh and validate the data:

```bash
python scripts/fetch_stats.py
python scripts/build_software_registry.py
python scripts/validate_data.py
python scripts/build_software_review_queue.py
```

To reproduce a network failure or a local security-tool block without scanning the full registry, select a zero-based slice after canonical sorting and deduplication. `--trace-hosts` logs `TRACE START` and `TRACE END` around each target; use one worker when the final started host must be unambiguous.

```bash
python -u scripts/fetch_stats.py \
  --discover-peers \
  --start-index 1000 \
  --limit 50 \
  --workers 1 \
  --trace-hosts \
  2>&1 | tee fetch-trace.log
```

Range and trace runs write ordinary collection results and checkpoints. Use `--data-dir` with an isolated copy when the tracked data must remain unchanged. With `--input`, range selection happens after known hosts are excluded and the remaining canonical hosts are sorted and deduplicated.

Generate the registry from another data directory or print it to standard output:

```bash
python scripts/build_software_registry.py --data-dir /path/to/data
python scripts/build_software_registry.py --output -
```

Run the test suite:

```bash
python -m pytest
```

## Weekly peer discovery (GitHub Actions)

`.github/workflows/discover-peers.yml` runs separately **every Sunday at 21:23 JST/KST (12:23 UTC)**. It also runs when that workflow file is added or changed on `main` and supports manual `workflow_dispatch` runs.

- The workflow scans existing monitored hosts in an isolated temporary data directory with `--discover-peers`, then applies `filter_spam.py` and the tracked domain blocklist to new candidates.
- It uploads `peer_suggestions.json`, `filtered_peers.json`, `spam_filtered.log.json`, and `discovery_summary.md` as a `peer-discovery-<run_id>` Actions artifact retained for **30 days**.
- Candidates are **not individually verified or automatically added** to `monitored_instances.json` or `stats.ok.json`. Review candidates, use `fetch_stats.py --input` for ingestion, and run `validate_data.py` before accepting updates. Passing heuristic filtering is not a safety guarantee.
- This independent workflow does not commit data or deploy Pages. Scheduled runs can start late or time out during a large scan.

### Ongoing dataset refresh (from 2027)

The goal is to keep the Fediverse observations current and representative, not simply to keep the service online or increase the host count. Continue daily statistics updates, weekly discovery, and fortnightly operational checks; review candidate verification and possible ingestion once per month.

- Compare published hosts (GOOD+WARN), total monitored hosts, additions, recoveries, failures, run duration, and retry usage.
- Review discovery artifacts retained for 30 days, check spam, duplicates, and aliases, and select a small candidate batch. The proposed first pilot range is 100–300 candidates, not a target number of additions. Adjust subsequent batch sizes based on success rate and collection cost.
- Verify candidates with `fetch_stats.py --input` in an isolated data directory, rebuild the registry with `build_software_registry.py`, and run `validate_data.py`. Review the difference from the existing data and propose only successfully collected and validated new hosts in a separate pull request.
- Require passing CI and merge approval, then check the result in the next scheduled collection. If no candidates qualify or collection stability is at risk, defer ingestion and record the reason. Bulk ingestion and automatic admission are outside this policy.

## Main scripts
## Automatic software classification review

The daily `.github/workflows/update.yml` run builds `software_review_queue.json` after collecting and validating statistics. It publishes unclassified and explicitly-unknown software counts in the GitHub Actions job summary and uploads the queue plus `software_review_summary.md` as a `software-review-<run_id>` artifact retained for 30 days.

Known software IDs are classified by the curated taxonomy. New, unrecognized software stays in the public registry's `unknown` group and is added to the review queue; its presence alone does not fail CI. The workflow **does not automatically change `software_taxonomy.json`**, because a software name alone does not reliably establish its family or purpose.


| Script | Purpose |
| --- | --- |
| `scripts/fetch_stats.py` | Collect and normalize public Fediverse instance metadata |
| `scripts/build_software_registry.py` | Generate the public software registry |
| `scripts/build_software_review_queue.py` | Prioritize unknown and unclassified software for manual review |
| `scripts/filter_spam.py` | Filter peer candidates using exact-host and domain-suffix rules, domain heuristics, and anomaly checks |
| `scripts/validate_data.py` | Validate tracked and generated data invariants |

## Privacy and license

The project collects public server metadata and does not intentionally collect personal information. It is licensed under the [MIT License](./LICENSE).
