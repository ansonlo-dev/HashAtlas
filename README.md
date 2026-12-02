# HashAtlas: Can a Small Bitcoin Miner Still Win?

**Lingnan University · CDS3004 Data Mining · Group D · 2026/27 Term 1 · CRN 234**

[![HashAtlas project banner showing the study scope: 975,494 Bitcoin blocks, 17 years and 27 economies](web/public/og.png)](https://cds3004.ansonlo.dev/)

**[Open the live dashboard](https://cds3004.ansonlo.dev/)** · [Research figures](#research-figures) · [Sample slides](#sample-slides) · [Reproduce the analysis](#reproduce)

HashAtlas uses 975,494 Bitcoin blocks from 3 January 2009 to 11 November 2026 to study how miners build blocks, how mining changed across hardware eras, and how electricity prices affect the choice to mine solo, join a pool, or switch off. The model evaluation uses a 31 October 2026 cutoff, with November blocks reserved for the post-freeze demonstration. [Analysis configuration](configs/config.yaml)

<details>
<summary>Play the animated project preview</summary>

![Animated SVG cycling through the project themes: fingerprint Bitcoin blocks, trace the mining eras, and compare mining scenarios](https://readme-typing-svg.demolab.com/?size=21&duration=2500&pause=750&color=F6C779&background=1F1A15&center=true&vCenter=true&width=580&height=50&lines=Fingerprint+Bitcoin+blocks;Trace+the+mining+eras;Compare+mining+scenarios)

</details>

## Dashboard demo

<a href="https://cds3004.ansonlo.dev/#/overview"><img src="images/web-1440-overview.png" width="600" alt="Deployed HashAtlas Overview showing Bitcoin hash rate, mining eras, pool market share and solo-mining odds"></a>

Open the live Cloudflare Workers dashboard to [see the Overview](https://cds3004.ansonlo.dev/#/overview), [inspect post-freeze blocks](https://cds3004.ansonlo.dev/#/radar), [change a block's fingerprint](https://cds3004.ansonlo.dev/#/simulator), [compare mining costs across 27 economies](https://cds3004.ansonlo.dev/#/advisor), or [explore scenarios for the 2028 halving](https://cds3004.ansonlo.dev/#/future). [Deployment configuration](web/wrangler.jsonc)

[Mobile Overview screenshot](images/web-390-overview.png)

## Research figures

[![Model comparison on the sealed test set, with the decision tree leading on macro-F1](images/f07_model_comparison.png)](images/f07_model_comparison.png)

[![Timeline comparing the era assignments from Ward linkage, K-means and DBSCAN with documented hardware eras](images/f13_eras_timeline.png)](images/f13_eras_timeline.png)

[Pool similarity dendrogram](images/f14_pool_dendrogram.png) · [Apriori rules](images/f15_rules.png) · [Solo-mining odds](images/f03_solo_odds.png) · [Miner Advisor results](images/f16_advisor.png) · [Future Lab scenarios](images/f17_future.png)

<!-- KEY RESULTS START -->
## Key results

|  | Result |
| :--- | :--- |
| Data | 975,494 blocks (heights 0-975,493), 0 missing and 0 duplicate heights. The audit agreed with mempool.space 99.95% of the time when it found a coinbase tag. |
| Fingerprint classifier (sealed test 2025-04 → 2026-10) | Decision tree: macro-F1 0.244 (95% CI 0.238-0.249), accuracy 42%, top-3 69%, template-family accuracy 46%; baselines ≤ 0.081 |
| Blocks mined after the freeze | 36.1% correct on 1,446 labelled blocks (1,451 blocks scored) |
| Eras (unsupervised) | K-means K=3 ARI 0.71; Ward ARI 0.89 vs documented hardware eras |
| Association rules | 837 frequent itemsets from 120,538 blocks; 103 rules; brute-force check passed |
| Hong Kong miner advice | Antminer S21: 7.26 USD/day loss at 0.175 USD/kWh (Hong Kong business tariff), with break-even at 0.089 USD/kWh. A 1.2 TH/s miner has a 1 in 16,362 annual chance of a solo block. |
| Future Lab | Median scenario date for the halving is 2028-04-07. The nominal 80% interval covered 75% of backtest outcomes. |
| Verification | 17/17 independent checks passed |
<!-- KEY RESULTS END -->

The Miner Advisor uses 30-day network averages through 31 October 2026. The Overview headline shows the solo-mining estimate for the week starting 2 November 2026. [Miner Advisor results](artifacts/decisions.json) · [Overview timeline](web/public/data/timeline.json)

## Sample slides

| Slide | What it shows |
|---|---|
| [09 · How well does the tree identify a pool?][slide-09] | Sealed-test model comparison and top-three accuracy |
| [12 · Weekly block patterns reveal three mining eras][slide-12] | How Ward, K-means and DBSCAN compare with documented hardware eras |
| [15 · Should you mine in Hong Kong?][slide-15] | Break-even electricity prices and results for four mining devices |

[slide-09]: https://cdn.jsdelivr.net/gh/ansonlo-dev/HashAtlas@main/presentation/HashAtlas.pdf#page=9
[slide-12]: https://cdn.jsdelivr.net/gh/ansonlo-dev/HashAtlas@main/presentation/HashAtlas.pdf#page=12
[slide-15]: https://cdn.jsdelivr.net/gh/ansonlo-dev/HashAtlas@main/presentation/HashAtlas.pdf#page=15

[Full slide deck (PDF)](presentation/HashAtlas.pdf) · [PowerPoint](presentation/HashAtlas.pptx) · [Speaker script](presentation/slide_by_slide_script.md) · [90-second introduction video](presentation/video/hashatlas_intro.mp4)

## Project materials

| Material | Where |
|---|---|
| Public GitHub repository | [ansonlo-dev/HashAtlas](https://github.com/ansonlo-dev/HashAtlas) |
| Team membership and roles | [Team HashAtlas (five members)](configs/team.json) |

## Declaration of Use of AI-agent

We, LO Chi Kong, LO Ka Hung, POON Tsz Chun, SUBEDI Anukaran and YE Xiaochen, declare that
generative artificial intelligence (GAI) tools were used to prepare the submitted work for CDS3004 Data
Mining at Lingnan University (2026/27 Term 1), Group D’s HashAtlas group project.

Various tooling and resources have been used during the development of this project. In
particular, Anthropic’s Claude Code was used to brainstorm and prototype solutions across the
data collection/processing, analysis and assessment (including some of the Dashboard and Presentation).
As a consequence, the repository contains AI authored and AI-modified content as part of this project.
OpenAI’s Codex has been similarly used to edit the README, Presentation. A narrated Intro (Slide 2) has
been created using Microsoft Edge neural text-to-speech via the `edge-tts` module to generate audio
from the text of the Intro using the `en-US-SteffanNeural` voice. See section 18 for tooling used.

Some prompts to Claude Code were to research the topic of solo mining of Bitcoin, compare electricity
costs in various countries, discuss the role of GPUs and ASICs in mining, and decide how much future
analysis to include. For Codex we required it to revise the presentation.

**Review and responsibility.** On the topic of Bitcoin, the team will take responsibility for the questions
asked, methods employed, citation of sources and conclusions drawn. They will need to review AI
generated content retained in their work to ensure correctness, identify any bias and confirm licencing.

### Verification of agent outputs

Below is a summary of the changes required following the identification of shortcomings when working
with agents.

- One iteration calculated the macro-F1 score across every pool, even those no longer active. This was
  amended by the Reviewers to restrict to active pools within the study window (i.e. you still incur an
  error if you predict a pool that has disappeared).
- A trial of association mining found no associations (confidence threshold 50%), given the low base
  rates of 1-30%. So the threshold was derived from the base rates and we introduced the concept of
  contrast mining within each pool.
- Previous iteration of the Future Lab over-predicted the rate of increase in hashrate in its own backtest.
  The length of the resampling period is determined via the backtest and the shortfall quantified.
- Once we hit our free data quota mid-download, the agent would continue retrying silently and receive
  HTTP 402 responses. We moved to mempool.space for blocks post-2019 and checked that we hadn’t
  missed any blocks.

An independent check using hashatlas verify (`uv run hashatlas verify`) has also been carried out,
recomputing key results through separate code paths, giving **17/17 successful tests**.

| Check | Result |
|---|---|
| test macro-F1 from saved predictions | pass |
| test accuracy from saved predictions | pass |
| confusion matrix sums to test blocks | pass |
| no label-source / time features in model | pass |
| train < validation < test < new (no overlap) | pass |
| model choice frozen before test evaluation | pass |
| root split Gini reduction | pass |
| exported tree (web simulator) == fitted tree | pass |
| transactions count | pass |
| Apriori brute-force check (stage) passed | pass |
| top rule confidence | pass |
| hash price (USD/TH/day) on freeze day | pass |
| subsidy follows 50 BTC / 2^(height // 210000) | pass |
| solo P(block in a year), Bitaxe | pass |
| tag labeller precision >= 99% when a tag is found | pass |
| no missing or duplicate heights | pass |
| web models.json matches test metrics | pass |

Unit tests are carried out using `uv run pytest`. Tests cover bit decomposition, excluding leakages,
generating relative-to-day variables and comparing Apriori to a full brute force search. There are also
tests of impurity functions, miner’s return and the bootstrap. Tests of the dashboard and a webtest are
included.

## Requirements

- [uv](https://docs.astral.sh/uv/) with Python 3.12 and the project dependencies in `uv.lock`.
- For the dashboard: [Bun](https://bun.sh). The browser checks use Node.js and Chrome. Set `CHROME_PATH` if Chrome is outside `/opt/google/chrome/chrome`.
- For the presentation build: Bun, Node.js, Python with `pikepdf`, and Poppler (`pdftoppm` and `pdfinfo`). Point `PPTX_SKILL` to the PPTX helper directory containing `scripts/apply_theme.js` and `scripts/office/validate.py`. Set `SOFFICE` to the LibreOffice executable or use the script's LibreOffice Flatpak default. [Presentation build script](presentation/build/make.sh)
- For data acquisition: access to the hosts listed in [the analysis configuration](configs/config.yaml), including the Blockchair dumps, mempool.space, GitHub raw pool definitions, blockchain.com charts, and GlobalPetrolPrices.

## Reproduce

```bash
uv sync                          # create the environment from uv.lock
uv run pytest -q                 # unit tests
uv run hashatlas acquire         # download (resumable; SHA-256 provenance in artifacts/source_manifest.json)
(
  set -e
  for stage in clean features train evaluate explain clusters rules decide future figures webdata verify notebook; do
    uv run hashatlas "$stage"
  done
)
(cd web && bun install --frozen-lockfile && bun test src && bun run validate-data && bun run build)
(cd web && bun run e2e)          # check the built dashboard
(cd presentation/build && bun install --frozen-lockfile && ./make.sh)
```

To check the deployed dashboard, run `(cd web && E2E_BASE_URL=https://cds3004.ansonlo.dev/ bun run e2e)` from the repository root.

| Stage | What it does | Main outputs |
|---|---|---|
| `acquire` | Blockchair daily dumps (2009-2018), mempool.space per-pool block lists (2019+) and gap fill, pool definitions, solo-service lists, network charts, electricity prices | `data/raw/`, `artifacts/source_manifest.json` |
| `clean` | Typed loading of ~975k blocks, source merge, labels (mempool.space attribution / coinbase tags / address guess), label audit, data-quality checks, data dictionary | `data/interim/blocks.parquet`, `artifacts/quality_report.json`, `artifacts/data_dictionary.csv` |
| `features` | Fingerprint features (bit decomposition, ratios, day-relative policy), weekly/day economics, hardware frontier, break-even prices | `data/processed/` |
| `train` | Feature selection (variance, MI vs noise probes, Spearman, group ablation), tree/KNN/SVM search with month-grouped CV, nested CV, template families, frozen model choice | `artifacts/feature_selection.json`, `model_search.json`, `model_selection.json`, `models/` |
| `evaluate` | Sealed-test metrics, confusion, ROC/PR, day-block bootstrap, drift, newcomer pools | `artifacts/test_metrics.json` |
| `explain` | Tree export, hand-checked Gini split, complexity curve, permutation importance, KNN neighbours, SVM coefficients | `artifacts/explanations.json` |
| `clusters` | Era discovery (K-means, 4 linkages, DBSCAN), pool families, anomalous blocks | `artifacts/clusters.json` |
| `rules` | From-scratch Apriori with brute-force check, rules, later-window confirmation, pool signatures, solo contrast | `artifacts/rules.json` |
| `decide` | Unknown-block attribution and concentration, post-freeze blocks, miner advisor | `artifacts/decisions.json` |
| `future` | Hash-rate scenario paths, halving timing, device break-even, backtest of two resampling windows | `artifacts/future.json` |
| `figures`, `webdata`, `verify`, `notebook` | Slide figures, dashboard data, independent checks, executed notebook | `web/public/data/`, `artifacts/verification.json`, `notebooks/` |

**New examples:** `uv run hashatlas predict --heights 975400 975401` fingerprints blocks (prediction first, the
revealed label separately); `uv run hashatlas predict --ths 200 --watts 3500 --country "Hong Kong"` gives miner advice.

`data/` is regenerated and not committed; `artifacts/`, `models/` and `web/public/data/` are committed so
the evidence can be reviewed without rerunning.

## Repository layout

```
configs/            config.yaml (pipeline settings), team.json (members and contributions)
src/hashatlas/      acquire, clean, features, train, evaluate, explain, clusters, rules, decide, future,
                    figures, webdata, verify, notebook, predict, cli
tests/              unit tests (bit decomposition, leakage, Apriori vs brute force, economics, bootstrap)
artifacts/          evidence files (JSON/CSV)        models/   fitted pipelines (joblib)
notebooks/          executed walkthrough notebook     web/      React + TypeScript + ECharts dashboard
presentation/       HashAtlas.pptx/.pdf, script, timing, build/
```

## Data sources and terms

Blockchair daily dumps (free tier; cite Blockchair), mempool.space REST API and the open-source
[`mempool/mining-pools`](https://github.com/mempool/mining-pools) definitions, blockchain.com charts API,
GlobalPetrolPrices electricity price table (dated snapshot). Blocks are public, pseudonymous records; no personal data
is used. Outputs are historical analysis and scenarios, **not financial advice**.

## Version control

The history includes centrally reconstructed source checkpoints labelled with the stage owners in
`configs/team.json`. Their commit messages identify the original source versions and explain the date provenance.
The original development history is preserved in the local history package. Individual participation needs each
member's actual edits, reviews and exported agent sessions; the reconstructed checkpoints record assigned responsibility.

The [14 October–14 November timeline](docs/project_timeline_plan.md) distinguishes the team's recalled milestones
from the illustrative work plan. Reconstructed AuthorDate values refer to those milestones, with midnight as a
placeholder for unknown times; CommitDate records the actual reconstruction. Source snapshot dates remain in
the commit messages. These dates do not establish when a snapshot's individual files were written. Editorial
changes with known creation dates retain those AuthorDate values.
