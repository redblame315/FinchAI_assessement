# Disclosure reconciliation dataset

This dataset accompanies the Finch Data Science Architect take-home exercise. Read the exercise brief first; this file only describes the data.

All researchers are fictional. Organization names may be real, but the findings are synthetic and say nothing about any real institution. `entities_of_concern.csv` is a watch list made for this exercise. It is not an official list. The dataset is confidential; please don't publish it.

## Splits

`researchers.jsonl` gives each researcher's `split`:

- **dev** (10 researchers): expected findings are in `labels_dev.jsonl`.
- **test** (20 researchers): labels are withheld. Submit your predictions for these researchers.

The labels cover clear-cut cases only.

## Files

### `researchers.jsonl`
One researcher per line: `researcher_id`, `name`, `home_institution`, `field`, `split`.

### `disclosures/<researcher_id>.json`
What the researcher reported to their funder for `reporting_period`:

- `appointments`: `organization`, `role`, `start`, `end` (`null` means ongoing)
- `current_and_pending_support`: `funder`, `grant_id`, `title`, `start`, `end`, `status`
- `notes`: free text

### `documents/<doc_id>.txt`
The raw text of the source documents. The first line gives the document type: `paper`, `preprint`, `cv` or `bio`. Character offsets in `entities.jsonl` refer to these files.

### `entities.jsonl`
Output of an automated extraction pipeline, one entity per line:

| Field | Meaning |
| --- | --- |
| `entity_id` | Unique ID |
| `researcher_id` | The researcher whose document set the entity came from |
| `doc_id` | Source document |
| `type` | `organization`, `funder`, `grant_id`, `person` or `publication_date` |
| `text` | Surface text as it appears in the document |
| `span` | `[start, end)` character offsets into the document |
| `attributed_to` | The person (as named in the document) that the extractor associated with the entity, or `null` |
| `start_date`, `end_date` | Dates the extractor associated with the entity, if any |
| `confidence` | The extractor's confidence, from 0 to 1 |

### `org_aliases.csv`
A partial organization reference table: `org_id`, `canonical_name`, `country`, `parent_org_id`, `aliases` (pipe-separated) and `grant_id_pattern` (a regular expression for the funder's grant numbers, where known). Not every organization in the documents is in this table.

### `entities_of_concern.csv`
The exercise watch list: `org_id`, `name`.

### `labels_dev.jsonl`
Expected findings for the dev researchers, in the same format as predictions (without `confidence` and `rationale`).

### `predictions_template.jsonl`
One example line showing the prediction format. Submit one line per finding:

| Field | Meaning |
| --- | --- |
| `researcher_id` | Researcher |
| `finding_type` | `undisclosed_affiliation` or `undisclosed_funding` |
| `org_id` | From `org_aliases.csv`, or `null` if the organization isn't in it |
| `org_name` | The organization's name, as best you can resolve it |
| `period` | `{"start": "YYYY-MM", "end": "YYYY-MM"}` covered by the evidence |
| `evidence` | List of `{"doc_id", "span"}` |
| `confidence` | 0 to 1 |
| `rationale` | One or two sentences a compliance analyst could check |
| `on_watch_list` | `true` or `false` |

Report each finding once per researcher and organization, citing every supporting document.
