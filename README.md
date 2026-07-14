# ml-03-classification

[![Workflow Guide](https://img.shields.io/badge/Pro--Guide-pro--analytics--02-green)](https://denisecase.github.io/pro-analytics-02/workflow-b-apply-example-project/)
[![Python 3.14](https://img.shields.io/badge/python-3.14%2B-blue?logo=python)](./pyproject.toml)
[![MIT](https://img.shields.io/badge/license-see%20LICENSE-yellow.svg)](./LICENSE)

> Professional Python project by Angie Crews: building and evaluating classification models.

Project links:

- Repository: https://github.com/Angie-Crews/ml-03-classification
- Documentation site: https://angie-crews.github.io/ml-03-classification/

## Project Description

This project documents Module 3 classification work across two tracks:

- diabetes-based model comparison and threshold analysis
- penguins-based custom Phase 5 target-change experiment (`species` -> `sex`)

Completed work includes:

- training and evaluating Decision Tree, SVM, and Neural Network models
- comparing feature-set cases with train and test metrics
- interpreting confusion matrices and classification reports
- exploring threshold changes (base, raise, lower) for precision/recall tradeoffs
- applying a Phase 5 custom target change (`species` -> `sex`) in the custom notebook
- saving discussion-ready images and submission content

## Assignment Notebooks

Main notebooks used for this assignment:

- [notebooks/ml_03_case.ipynb](notebooks/ml_03_case.ipynb)
- [notebooks/ml_03_crews.ipynb](notebooks/ml_03_crews.ipynb)
- [notebooks/ml_03_discussion.ipynb](notebooks/ml_03_discussion.ipynb)

## Module 3 Assignment Outputs

Saved visuals for lab and discussion prompts:

- [docs/images/decision_tree_diabetes_bmi_age.png](docs/images/decision_tree_diabetes_bmi_age.png)
- [docs/images/svc_support_vectors_diabetes_bmi_age.png](docs/images/svc_support_vectors_diabetes_bmi_age.png)
- [docs/images/confusion_matrix_best_model_diabetes.png](docs/images/confusion_matrix_best_model_diabetes.png)
- [docs/images/d3_base_histogram.png](docs/images/d3_base_histogram.png)
- [docs/images/d3_base_metrics_table.png](docs/images/d3_base_metrics_table.png)
- [docs/images/d3_base_confusion_matrix.png](docs/images/d3_base_confusion_matrix.png)
- [docs/images/d3_raise_histogram.png](docs/images/d3_raise_histogram.png)
- [docs/images/d3_raise_metrics_table.png](docs/images/d3_raise_metrics_table.png)
- [docs/images/d3_raise_confusion_matrix.png](docs/images/d3_raise_confusion_matrix.png)
- [docs/images/d3_lower_histogram.png](docs/images/d3_lower_histogram.png)
- [docs/images/d3_lower_metrics_table.png](docs/images/d3_lower_metrics_table.png)
- [docs/images/d3_lower_confusion_matrix.png](docs/images/d3_lower_confusion_matrix.png)

Threshold exploration summary:

- Base threshold (0.50): balanced precision/recall
- Raised threshold (0.70): higher specificity and precision, lower recall
- Lowered threshold (0.30): higher recall (sensitivity), lower specificity


## Working Files

You'll work with these areas:

- **data/raw** - raw data for exploration (only if you add a dataset)
- **docs/** - project narrative and documentation
- **src/mlstudio/** - the app is an example; run only (no need to modify)
- **notebooks/** - interactive analysis
- **pyproject.toml** - update authorship & links
- **zensical.toml** - update authorship & links

## Instructions (pro-analytics-02)

Follow the
[step-by-step workflow guide](https://denisecase.github.io/pro-analytics-02/workflow-b-apply-example-project/)
to complete:

1. Phase 1. **Start & Run**
2. Phase 2. **Change Authorship**
3. Phase 3. **Read & Understand**
4. Phase 4. **Modify**
5. Phase 5. **Apply**

## Challenges

Challenges are expected.
Sometimes instructions may not quite match your operating system.
When issues occur, share screenshots, error messages, and details about what you tried.
Working through issues is part of implementing professional projects.

## Success

After completing Phase 1. **Start & Run**, you'll have your own GitHub project,
with the example notebook executed and committed,
and running the example module will print out:

```shell
========================
Executed successfully!
========================
```

A new file `project.log` will appear in the root project folder.

## Phase 1 Activity Record (1.1 - 1.7)

Use this section as the submitted record for Phase 1.
Update personal details and screenshot file names as needed.

### Phase 1.1: Getting Started

1. Your name:
	Angie Crews
2. Clickable link to your new GitHub repo:
	https://github.com/Angie-Crews/ml-03-classification
3. Name of the project repository started with:
	`ml-03-classification`
4. Focus of the project (based on README):
	Building and evaluating classification models, including confusion matrix,
	classification report, and metrics (accuracy, precision, recall, F1).
5. Screenshot of GitHub repo Settings / Pages after enabling GitHub Actions:
	`docs/images/phase_1_1_pages_settings.png`

### Phase 1.2: Machine Terminal to Clone and Open in Code

1. Full git clone command used:
	`git clone https://github.com/Angie-Crews/ml-03-classification`
2. Screenshot after cloning from `Repos/`:
	`docs/images/phase_1_2_clone_terminal.png`
3. New folder created in `Repos/`:
	`ml-03-classification`
4. Command used to change into the new folder:
	`cd ml-03-classification`
5. Screenshot after opening in VS Code with `code .`:
	`docs/images/phase_1_2_code_dot.png`

### Phase 1.3: Set Up the Environment

1. Commands used to set up environment:

```shell
uv self update
uv python pin 3.14
uv lock --upgrade
uv sync --extra dev --extra docs --upgrade
uvx pre-commit install
uvx pre-commit autoupdate
uvx pre-commit run --all-files
```

2. Screenshot verifying `.venv` exists in project root:
	`docs/images/phase_1_3_venv_created.png`
3. Screenshot after setting up pre-commit hooks:
	`docs/images/phase_1_3_precommit_setup.png`
4. How to ensure VS Code uses local `.venv` via Command Palette:
	Open Command Palette (`Ctrl+Shift+P`) -> run `Python: Select Interpreter` ->
	choose the interpreter in `.venv/Scripts/python.exe` for this project.

### Phase 1.4: Explore the Project Shape

1. One thing different about this project:
	It emphasizes classification workflows and evaluation metrics
	(precision, recall, F1, confusion matrix), not only basic EDA.
2. Python version expected:
	Python `3.14+`.
3. How this was verified:
	`pyproject.toml` includes `requires-python = ">=3.14"` and
	`pythonVersion = "3.14"`; `.python-version` is `3.14`.
4. Does the project have `pyproject.toml`:
	Yes.
5. Something interesting about this file:
	It centralizes package metadata plus tool settings for Ruff, Pyright, pytest,
	and build configuration.
6. Where most analysis work takes place:
	`notebooks/` and `docs/` (with supporting example app code in `src/mlstudio/`).
7. How this was figured out:
	Reviewed `README.md` working-file guidance and confirmed against folder/file
	structure in the repository.

### Phase 1.5: Run the Examples (App + Notebook)

1. How examples were run (specific):

```shell
uv run python -m mlstudio.app_case
uv run python -m nbconvert --to notebook --execute --inplace notebooks/ml_03_case.ipynb
```

2. Did examples run the first time:
	Yes.
3. If not, what happened and resolution:
	Not applicable.
4. Results obtained:
	App output included MAE `0.48`, R-squared `1.00`, predicted score `83.4`, and
	`Executed successfully!`. Notebook execution completed and wrote outputs in-place.
5. Screenshot showing results:
	`docs/images/phase_1_5_results_terminal.png`
6. Did examples complete successfully:
	Yes.
7. If not, what happened:
	Not applicable.
8. Challenges encountered:
	Non-fatal notebook warnings on Windows (event loop and unencrypted kernel warning).
9. How challenges were solved:
	Confirmed success by exit code `0` and successful notebook write output.

### Phase 1.6: Reviewing the Log

1. Did a new `project.log` file appear in root:
	Yes.
2. If not, what happened:
	Not applicable.
3. Interesting portion of `project.log`:

```text
2026-07-12 19:07:14 | INFO | M03 | Fitting DecisionTreeClassifier(max_depth=3)
2026-07-12 19:07:14 | INFO | M03 | Test accuracy: 0.986
2026-07-12 19:07:14 | INFO | M03 | Per-class precision / recall / F1:
2026-07-12 19:07:14 | INFO | M03 | SUMMARY
2026-07-12 19:07:14 | INFO | M03 | Target:    species  (classification)
2026-07-12 19:07:14 | INFO | M03 | Model:     DecisionTreeClassifier(max_depth=3)
```

4. What it shows and why chosen:
	This section shows the model training configuration, evaluation quality, and summary
	context in one compact block, making it a strong proof of successful classifier run.

### Phase 1.7: After Success

1. Were add/commit/push successful the first time:
	Yes.
2. If not, what happened and resolution:
	Not applicable.
3. What part verifies successful example run:
	`project.log` summary and success lines, plus executed notebook outputs.
4. Describe the example results:
	The app and notebook both executed successfully; classifier workflow produced strong
	accuracy and class-level precision/recall/F1 output.
5. Screenshot of GitHub repo showing results:
	`docs/images/phase_1_7_github_repo_results.png`
6. Hardest part so far:
	The hardest part was making sure the notebook used the correct project
	environment and that all executed results were saved before pushing to GitHub.
7. What this example does:
	Demonstrates an end-to-end classification workflow from dataset loading through model
	training, evaluation, and documented outputs.
8. How these tools/techniques could apply elsewhere:
	I can reuse this exact process on a new dataset by changing features and target,
	training a classifier, evaluating with confusion matrix and F1 metrics, and
	documenting reproducible results in the notebook and project log.

## Phase 2 Narrative (Change Authorship)

In Phase 2, I updated project ownership details and links so the repository,
documentation, and metadata reflect my custom project work.

Key outcomes:

- repository and docs point to my GitHub account and Pages site
- authorship references were reviewed and aligned to my project identity
- project files are now ready for personal narrative and custom results

## Phase 3 Narrative (Read and Understand)

In Phase 3, I worked through the example workflow to understand each section:
imports, data loading, train/test split, fitting a classifier, evaluation,
and parameter sweep behavior.

Key outcomes:

- verified how metric choice affects interpretation
- connected confusion-matrix patterns to model quality decisions
- identified where to make a focused technical change in Phase 4

## Phase 4 Narrative (Modify)

In Phase 4, I made a small technical modification by training a second tree
with `class_weight="balanced"` and comparing it to baseline at the same depth.

Observed comparison:

- baseline: accuracy `0.9855`, macro F1 `0.9822`
- balanced: accuracy `0.9565`, macro F1 `0.9475`

Conclusion:

- class weighting did not improve results for this split
- baseline remained the better choice for this notebook version

## Phase 5 Narrative (Apply)

In Phase 5, I applied the workflow to a new target by changing from
`species` (3-class) to `sex` (2-class) while keeping the same feature set for
a fair, controlled comparison.

Observed comparison:

- species baseline: accuracy `0.9855`, macro F1 `0.9822`
- sex apply run: accuracy `0.8358`, macro F1 `0.8334`

Conclusion:

- the `sex` target is harder for this feature set than `species`
- added visuals (boxplots, heatmap, normalized confusion matrix, PR curve)
  improved readability of class overlap and tradeoffs

## Commands Used

```shell
uv self update
uv python pin 3.14
uv lock --upgrade
uv sync --extra dev --extra docs --upgrade

uvx pre-commit install
uvx pre-commit run --all-files

uv run python -m mlstudio.app_case
uv run python -m nbconvert --to notebook --execute --inplace notebooks/ml_03_case.ipynb

uv run ruff format .
uv run ruff check . --fix
uv run python -m pyright
uv run python -m pytest
```

## Project Documentation

Additional project instructions, terms, and notes:

[docs/index.md](docs/index.md)

## Citation

[CITATION.cff](./CITATION.cff)

## License

[MIT](./LICENSE)
