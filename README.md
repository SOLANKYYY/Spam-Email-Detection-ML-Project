# InboxLens — Message Classification Lab

InboxLens classifies short SMS messages in the browser. Type a message, inspect the words that influence its spam score, and compare the result with the model’s measured precision and recall.

**By Solanki Om Narendra · [SOLANKYYY](https://github.com/SOLANKYYY)**

**[Open InboxLens and classify an SMS](https://inboxlens-message-lab.vercel.app/)** · [Dataset notes](DATASET.md) · [Validation](VALIDATION.md) · [Source history](research/SOURCE.md)

## Try the experiment

1. Try a sample SMS, then change one word and compare the scores.
2. Inspect which tokens supply evidence for each class.
3. Review how removing duplicate messages affected the training and test split.

## Run locally

Open `OPEN-InboxLens.html` for a self-contained version. To browse the full site, run the following command from the repository root and open [the local website](http://localhost:8000/docs/).

```sh
python -m http.server 8000
```

## Evidence and evaluation

5,574 raw rows; 5,159 normalized unique messages; 415 removed; 4,127 train / 1,032 test. Accuracy 96.32%, spam precision 100.00%, spam recall 70.31%. Exact normalized duplicate messages cannot cross the split; near-duplicates may remain.

The [saved evaluation](research/evaluation.json) records the scikit-learn run used for these results.

## Tools and architecture

Python, pandas, scikit-learn TfidfVectorizer and MultinomialNB.

Website: semantic HTML, responsive CSS, vanilla JavaScript and inline SVG. Inference and calculations run inside the browser. User inputs are not stored or uploaded by this code. The hosting provider may retain ordinary access logs.

## Reproduce

```powershell
python -m venv .venv
.\.venv\Scripts\python -m pip install -r requirements-showcase.txt
.\.venv\Scripts\python scripts/export_model.py
python scripts/build_standalone.py
```

Optional verification (Node.js required):

```powershell
node tests/test.cjs .
```

After editing HTML, CSS, JavaScript or model data, regenerate the one-file preview with `python scripts/build_standalone.py`.

## Project structure

| Path | Purpose |
| --- | --- |
| `docs/` | Deployable website |
| `docs/logic.js` | Pure calculation functions |
| `docs/data.js` | Vocabulary, feature weights and class priors for browser inference |
| `scripts/` | Reproduction and standalone-page builder |
| `research/original/` | Original code/data snapshots |
| `research/` | Provenance and evaluation notes |
| `tests/` | Numeric parity and interaction checks |
| `OPEN-InboxLens.html` | Self-contained main-page preview |

The original SMS dataset and Python experiment are available in [the research archive](research/original/). The [export script](scripts/export_model.py) builds the model used by the browser.

## Interpretation and limitations

### Is this trained on email?

The file contains labelled SMS messages. The original repository name says email, but email-specific performance has not been evaluated.

### Does “not flagged” mean a message is safe?

No. A classifier can miss spam and cannot verify links, senders or attachments. Unknown vocabulary is explicitly identified instead of presented as a reliable verdict.

### How was leakage reduced?

Messages are lowercased and trimmed for duplicate detection before a stratified 80/20 split. Near-duplicates may remain. Evaluation covers this dataset, not modern or multilingual messaging.

## Hosting

The hosted site serves the static files in [docs](docs/). The [deployment guide](DEPLOYMENT.md) explains how to publish your own copy.

## Attribution and licensing

Original project: SOLANKYYY. Existing code and dataset licenses, where present, continue to apply. This kit does not assign a new license to third-party data or imply that undocumented data is unrestricted. Review upstream provenance before redistributing data independently.
