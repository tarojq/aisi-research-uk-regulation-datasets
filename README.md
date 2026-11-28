# UK AI Safety Crosswalk: AISI Recommendations to UK Regulatory Obligations

Datasets accompanying the MSc AI Ethics dissertation *The UK AI Safety Ecosystem's Evidence Dilemma* (Northeastern University London, 2026).

The project maps verification recommendations from UK AI Security Institute (AISI) research onto the obligations UK regulators place on AI systems, following the NIST IR 8477 approach to conceptual mapping. The two corpora are linked through a shared set of 17 **evidence artefacts**: a recommendation names or evaluates an artefact, and an obligation needs that artefact as evidence of compliance.

```
recommendation --(evidence_artefact)--> evidence artefact <--(property)-- obligation
```

| File | Rows | What it holds |
|---|---|---|
| `data/full_tagged_output.csv` | 841 | Recommendations from 39 AISI papers, with labels from a three-LLM panel |
| `data/uk-obligations.csv` | 98 | Obligations from five UK regulators and the Seoul Frontier AI Safety Commitments |
| `data/evidence_artefact.csv` | 841 | Recommendation → evidence artefact |
| `data/relationship-properties-obligation.csv` | 360 | Evidence artefact → obligation, with its IR 8477 relationship property |
| `data/fit_check_pairs.csv` | 82,418 | LLM fit score for every recommendation–obligation pair |

All files are UTF-8 CSV. Multi-valued fields are separated by `, ` in the recommendation files and by `; ` in `uk-obligations.csv` and `fit_check_pairs.csv`.

## Recommendations (`full_tagged_output.csv`)

Key: `recommendation_id`. Also `source` (the AISI paper) and `recommendation_text`.

Each recommendation was labelled independently by Claude Sonnet 5, Gemini 3 Flash and DeepSeek v4.1 Flash. Every labelled field `<field>` has six columns:

| Column | Meaning |
|---|---|
| `<field>__claude`, `<field>__gemini`, `<field>__deepseek` | Each rater's label |
| `<field>__consensus` | The panel label (majority vote); **use this column for analysis** |
| `<field>__confidence` | Agreement behind the consensus: `firm`, `tentative` or `low_confidence` |
| `<field>__flagged` | Set when the item was flagged for review (almost always empty) |

Labelled fields:

- `deployment_stage`: the stage of development and deployment the recommendation checks (International AI Safety Report 2026 stages).
- `harm_taxonomy`: the risk the recommendation ultimately serves (International AI Safety Report 2026), or `harm_agnostic`.
- `model_base_type`: the type of AI system the method is tied to, or agnostic.
- `domain`: economic sector (UK SIC 2026 sections), or `general_purpose_domain_agnostic`.
- `logs_required`, `cot_access_required`, `eval_methodology`: yes/no.
- `required_model_access`: the deepest model access needed (after Casper et al., 2024): `no_access`, `black_box` or `white_box`.

The final column, `evidence_artefact`, is the crosswalk label (see below). It was drafted with LLM assistance and reviewed by the author, not voted on by the panel.

## Obligations (`uk-obligations.csv`)

Key: `ID`, a regulator prefix and number (e.g. `ICO-01`).

| Column | Meaning |
|---|---|
| `Regulator` | ICO (27), Ofcom (17), FCA (15), MHRA (14), CMA (14), Seoul FSC (11) |
| `Obligation_Name` | Short title |
| `Operational_Obligation` | The obligation phrased as a single action the regulated party must take |
| `Primary_Source` | The instrument or guidance it comes from, to article or section level |
| `evidence_artefact` | The evidence artefacts needed to show compliance |
| `legal_force` | `binding` (74), `statutory_code` (4), `soft` (9), `voluntary` (11) |
| `deployment_stage` | `pre_deployment`, `post_deployment` or `both` |

Regulator sources were selected from those signposted in the regulators' 2024 AI strategic updates requested by DSIT. Each obligation was checked against its cited source passage by an LLM judge and corrected where the source did not support it.

## Crosswalk

**`evidence_artefact.csv`**: `recommendation_id`, `evidence_artefact`. The same label as the last column of the recommendations file, kept on its own for joining.

**`relationship-properties-obligation.csv`**: one row per obligation–artefact link (key `ID`, `artefact`), repeating the obligation's metadata. `property` is the IR 8477 relationship property:

- `integral_to` (142): the obligation cannot be met without this artefact.
- `example_of` (136): one of several artefacts that can each show compliance.
- `precedes` (82): a precondition that does not count as evidence on its own.

`property_note` records how the property was set: panel majority (2/3 or 3/3), or an author tie-break where the panel split.

An obligation is **reached** when every one of its `integral_to` artefacts has at least one recommendation; an obligation with no `integral_to` link is reached when at least one of its `example_of` artefacts does. `precedes` never counts on its own. Under this rule 81 of 98 obligations are reached. The 17 that are not all need `user_redress` or `fairness_subgroup_test`, which no recommendation covers.

**`fit_check_pairs.csv`**: every recommendation × obligation pair (key `rec`, `obligation`), scored by DeepSeek v4.1 Flash for how well the recommendation fits the obligation.

| Column | Meaning |
|---|---|
| `regulator` | The obligation's regulator |
| `score` | Fit, 0 (unrelated) to 3 (directly supports) |
| `fit` | 1 if `score` ≥ 2 |
| `returned` | 1 if the crosswalk links the pair through an evidence artefact |
| `edges` | The linking artefacts, as `rec_artefact->obligation_artefact` |
| `reason` | The model's one-line reason |

A sample was also scored by Claude, Gemini and a human rater (Krippendorff's α = 0.748).

## Evidence artefacts

| Label | Evidence it names |
|---|---|
| `capability_propensity_eval` | What the model could do or tends to do beyond its intended job: dangerous capabilities, propensities, situational awareness |
| `safeguard_adversarial_test` | Red-teaming or stress-testing whether a protection holds against attack |
| `oversight_validation` | Tests of an oversight mechanism itself, such as keyword flags, chain-of-thought monitors, human reviewers |
| `safety_case` | A structured argument that the system is acceptably safe |
| `safety_framework_thresholds` | The developer's general rules set in advance: risk thresholds, intolerable outcomes, safeguard requirements |
| `interpretability_analysis` | An explanation or probe of model internals |
| `training_data_process` | Training data and pipeline: filtering, unlearning, fine-tuning |
| `safeguard_implementation` | A mitigation itself, as something built or deployed, such as privacy controls |
| `deployment_monitoring` | Ongoing monitoring of a deployed system and its records, such as logs or capability drift |
| `incident_response` | Processes for when something goes wrong: incident plans, bug bounties, vulnerability disclosure, whistleblowing |
| `risk_impact_assessment` | A documented assessment of a specific system's risks or impacts, such as a DPIA |
| `performance_validation` | How well the system does its intended job for its intended users: accuracy, reliability, clinical validation |
| `fairness_subgroup_test` | Whether performance or outcomes differ across demographic groups |
| `documentation_disclosure` | Documents describing the system to users, affected people, regulators or the public |
| `policy_procedure` | Internal governance: policies, roles, quality management systems, responsibility allocation |
| `user_redress` | Routes for individuals to complain, exercise rights, contest decisions or opt out |
| `legal_regulatory_record` | Legal determinations and regulatory paperwork |

## Method and limitations

The full methodology, reliability results and limitations are in the dissertation. In brief: labels come from an LLM panel validated against a human rater, not from expert legal review; the obligation corpus covers selected AI-relevant guidance rather than every duty a regulator imposes; and fit scores are a single model's judgement. Treat the crosswalk as a starting point for audit planning, not a compliance determination.

The code that produced these files (extraction, LLM rater panel, crosswalk and dashboard) was submitted with the dissertation.

## Licence

The datasets are released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Obligation text and source references are derived from UK public-sector publications under the [Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/). Recommendations are paraphrased from the cited AISI papers; refer to each paper for its own terms.
