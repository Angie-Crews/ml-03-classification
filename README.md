# ml-03-classification

[![Workflow Guide](https://img.shields.io/badge/Pro--Guide-pro--analytics--02-green)](https://denisecase.github.io/pro-analytics-02/workflow-b-apply-example-project/)
[![Python 3.14](https://img.shields.io/badge/python-3.14%2B-blue?logo=python)](./pyproject.toml)
[![MIT](https://img.shields.io/badge/license-see%20LICENSE-yellow.svg)](./LICENSE)

> Professional Python project by Angie Crews: building and evaluating classification models.

Project links:

- Repository: https://github.com/Angie-Crews/ml-03-classification
- Documentation site: https://angie-crews.github.io/ml-03-classification/

## Project Description

This project focuses on building and evaluating binary classification models
using the diabetes dataset in a full Module 3 workflow.

Completed work includes:

- training and evaluating Decision Tree, SVM, and Neural Network models
- comparing feature-set cases with train and test metrics
- interpreting confusion matrices and classification reports
- exploring threshold changes (base, raise, lower) for precision/recall tradeoffs
- saving discussion-ready images and submission content

## Assignment Notebooks

Main notebooks used for this assignment:

- [notebooks/ml_03_case.ipynb](notebooks/ml_03_case.ipynb)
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

Use this section as the submitted record for Phase 1. Replace bracketed placeholders
with your personal details and screenshot file names as needed.

### Phase 1.1: Getting Started

1. Your name:
	[Angie Crews]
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

## Command Reference

<details>
<summary>Show command reference</summary>

### In a machine terminal (open in your `Repos` folder)

After you get a copy of this repo in your own GitHub account,
open a machine terminal in your `Repos` folder:

```shell
# Replace username with YOUR GitHub username.
git clone https://github.com/username/ml-03-classification

cd ml-03-classification
code .
```

### In a VS Code terminal

These are listed for convenience.
For best results, follow the detailed instructions in
[pro-analytics-02 guide](https://denisecase.github.io/pro-analytics-02/).

```shell
uv self update
uv python pin 3.14
uv lock --upgrade
uv sync --extra dev --extra docs --upgrade

uvx pre-commit install
uvx pre-commit autoupdate

git add -A
uvx pre-commit run --all-files
# repeat if changes were made
uvx pre-commit run --all-files

# run the example module to verify the environment (.venv/)
uv run python -m mlstudio.app_case

# run common chores
uv run ruff format .
uv run ruff check . --fix
uv run python -m pyright
uv run python -m pytest
uv run python -m zensical build

# save progress
git add -A
git commit -m "update"
git push -u origin main
```

</details>

## Notes

- Use the **UP ARROW** and **DOWN ARROW** in the terminal to scroll through past commands.
- Use `CTRL+f` to find (and replace) text within a file.
- You do not need to add to or modify `tests/`. They are provided for example only.
- Many files are silent helpers. Explore as you like, but nothing is required.
- You do NOT need to understand everything; understanding builds naturally over time.

## Troubleshooting >>>

If you see something like this in your terminal: `>>>` or `...`
You accidentally started Python interactive mode.
It happens.
Press `Ctrl+c` (both keys together) or `Ctrl+Z` then `Enter` on Windows.

## Example Output (Can Remove this Section after You Verify)

```shell
| INFO | ML | Summarize workflow........
| INFO | ML | ========================
| INFO | ML | SUMMARY
| INFO | ML | ========================
| INFO | ML | Dataset: hours_scores_case
| INFO | ML | Original rows: 10
| INFO | ML | Clean rows: 10
| INFO | ML | Features: ['hours_studied', 'practice_quizzes', 'attendance_pct', 'sleep_hours', 'prior_score']
| INFO | ML | Target: score
| INFO | ML | ----- in a script, call plt.show() once at the end to display all charts -----
| INFO | ML | ----- in a script, CLOSE the chart windows with the close button to CONTINUE -----
| INFO | ML | Workflow complete
| INFO | ML | IMPORTANT: This script creates chart windows.
| INFO | ML | Close chart windows and terminate this process with CTRL+c as needed.
| INFO | ML | ========================
| INFO | ML | Executed successfully!
| INFO | ML | ========================
```

## Findings and Visuals

Take screenshots of your charts and provide them here with a discussion.
In Markdown, display a figure by using:
an exclamation mark immediately followed by square brackets containing a useful caption
immediately followed by parentheses containing the relative path to your figure.
Note: When you start typing the path with a dot (.) for "here, in this directory",
the IDE may help complete the path.

In your custom project, follow this example, but

- your figures and narrative should reflect your work,
- this `README.md` should include your commands, process, and visuals, and
- `docs/index.md` should include your narrative.

Remove unnecessary instructional comments in your custom files.

Update figures to present interesting results from your custom project:

![Provide a Useful Caption](./docs/images/Figure_1.png)

![Provide a Useful Caption](./docs/images/Figure_2.png)

## Project Documentation

Additional project instructions, terms, and notes:

[docs/index.md](docs/index.md)

## Citation

[CITATION.cff](./CITATION.cff)

## License

[MIT](./LICENSE)


[def]: https://github.com/Angie-Crews/ml-03-classification
