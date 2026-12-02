# AI usage log

**Tool:** Claude (Anthropic), via the claude.ai chat interface.

## Summary

I used Claude to help refine the project idea, script, as well as to revise my proposal and report drafts for revision and suggestions. I also had Claude run the analysis to ensure that everything ran smoothly and accurately after completion of the Colab notebook. AI was not used to write any text or to generate or simulate data; all data are the real UCI sequences. Prompts and outputs are logged in this file.

### 1. Scoping the project
- **Date:** Exported 2026-12-01
- **Prompt (summary):** Is classifying splice junctions with the UCI splice-junction dataset a reasonable semester scope, and what questions can I realistically answer?
- **Output used:** The framing around why the models work, not just accuracy: whether position matters or only composition (one-hot vs 3-mer), whether the models recover the canonical GT/AG signals, per-class precision/recall with macro-F1 because N is about half the data, and whether nonlinearity helps (random forest vs logistic regression).

### 2. Making the model comparison fair
- **Date:** Exported 2026-12-01
- **Prompt (summary):** What makes comparing logistic regression with a random forest fair, and what would make it misleading?
- **Output used:** Stratified 5-fold cross-validation with a fixed seed; comparing models only within the same feature set; removing exact duplicates before splitting; reporting macro-F1 and per-class metrics with fold SDs.

### 3. Dataset limitations
- **Date:** Exported 2026-12-01
- **Prompt (summary):** What are the known limitations of the UCI splice-junction dataset that I should acknowledge?
- **Output used:** A list of limitations (pre-aligned 60-nt windows, class balance unlike real genomes, how negatives were chosen, GenBank 64.1 primate-only source, possible redundancy between folds, short context, ambiguity codes).

### 4. Revising the proposal and report drafts
- **Date:** Exported 2026-12-01
- **Prompt (summary):** Revise the course report template using my proposal, with the instructor's comment about position-specific features vs 3-mer counts and treating performance and motif expectations as hypotheses.
- **Output used:** Suggestions and revisions to the draft report, which was then edited.

### 5. Providing the dataset for Claude to run
- **Date:** 2026-11-19
- **Prompt (summary):** Claude could not download the UCI data from its workspace (the UCI, PMLB and GitHub mirrors were unreachable), so I uploaded the real dataset myself as a zip file (`molecular_biology_splice_junction_gene_sequences.zip`, containing `splice.data` and `splice.names`) for Claude to run the analysis on.
- **Output used:** Claude used only the files in my zip. No data were generated, simulated or substituted.

### 6. Claude running the analysis on my zip file
- **Date:** 2026-11-19
- **Prompt (summary):** Run everything on the uploaded data: class counts and post-deduplication counts, package versions, the Table 1 cross-validation comparison, the held-out test results, and the position-importance analysis.
- **Output used:** Claude ran the analysis in its own workspace and returned the results (removal of 185 exact duplicates leaving 3,005 sequences; stratified 80/20 split; 5-fold CV macro-F1 for logistic regression and random forest on one-hot and 3-mer features; held-out test accuracy 0.963 and macro-F1 0.958 for random forest on one-hot features; confusion matrix; importance by position), plus the figures and `results.json`. These were used to fill in the results sections of the report and presentation.
- **Verification:** Numbers in the report were cross-checked against `results.json` and the table CSV, and a second run of the notebook gave identical results apart from package versions.