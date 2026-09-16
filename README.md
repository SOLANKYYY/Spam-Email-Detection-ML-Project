# InboxLens — Message Classification Lab

A browser-based SMS spam-classification lab using TF-IDF and Naive Bayes, with token explanations and evaluation after message deduplication.

**By Solanki Om Narendra · [SOLANKYYY](https://github.com/SOLANKYYY)**

[Original repository](https://github.com/SOLANKYYY/Spam-Email-Detection-ML-Project) · [Dataset notes](DATASET.md) · [Deployment](DEPLOYMENT.md) · [Repository settings](REPOSITORY-DETAILS.md)

## Explore the website

Open `OPEN-InboxLens.html` for the self-contained main page, or serve the complete website:

```powershell
python -m http.server 8000
```

Visit http://localhost:8000/docs/ . The exported model is bundled; Python training is not needed to view the site. No npm installation, API key, database or backend is required.

## What you can do

- Try an example or type a short message. Text is processed locally and is not sent to a server.
- Inspect dataset facts, evidence and limitations.
- Follow the method from input to output.
- Read the source snapshots and reproduce supported experiments.

## Evidence and evaluation

5,574 raw rows; 5,159 normalized unique messages; 415 removed; 4,127 train / 1,032 test. Accuracy 96.32%, spam precision 100.00%, spam recall 70.31%. Exact normalized duplicate messages cannot cross the split; near-duplicates may remain.

New evaluations use scikit-learn 1.8.0. Full metrics and model conditions, where applicable, are recorded in `research/evaluation.json`. New runs are distinct from historical notebook outputs.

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
| `docs/data.js` | Exported model/data or empty configuration |
| `scripts/` | Reproduction and standalone-page builder |
| `research/original/` | Original code/data snapshots |
| `research/` | Provenance and evaluation notes |
| `tests/` | Numeric parity and interaction checks |
| `OPEN-InboxLens.html` | Self-contained main-page preview |

Original root-level code in your GitHub repository is preserved when this kit is copied over it. The supplied source snapshots are in `research/original/`. Run historical code only with its original dependencies; the showcase requirements cover the new exporters.

## Interpretation and limitations

### Is this trained on email?

The file contains labelled SMS messages. The original repository name says email, but email-specific performance has not been evaluated.

### Does “not flagged” mean a message is safe?

No. A classifier can miss spam and cannot verify links, senders or attachments. Unknown vocabulary is explicitly identified instead of presented as a reliable verdict.

### How was leakage reduced?

Messages are lowercased and trimmed for duplicate detection before a stratified 80/20 split. Near-duplicates may remain. Evaluation covers this dataset, not modern or multilingual messaging.

## Deploy and present

Deploy `docs` as a static site. Follow [DEPLOYMENT.md](DEPLOYMENT.md), then place the actual deployed URL in the GitHub About panel. Suggested repository name: `inboxlens-message-lab`. The name is a suggestion, not a completed rename.

## Attribution and licensing

Original project: SOLANKYYY. Existing code and dataset licenses, where present, continue to apply. This kit does not assign a new license to third-party data or imply that undocumented data is unrestricted. Review upstream provenance before redistributing data independently.
