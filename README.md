# DataRounds

**Live site: [cag-lab.github.io/datarounds](https://cag-lab.github.io/datarounds/)**

![DataRounds answering "Did the drug lower HbA1c more than placebo?" on the synthetic diabetes trial dataset, showing the tutor's plan and commented Python code](docs/screenshot.png)

Ask questions of a dataset and get a plan, well-commented Python that runs in your browser, the results, and a walkthrough of what they mean. Built as a teaching tool for medical students learning biostatistics and Python.

> **Not for clinical use.** AI-written analyses can be wrong even when the code runs. Check the method, its assumptions and the interpretation before relying on any result.

## What it does

1. **Load data:** drop in a CSV or Excel file, or practise on one of two synthetic datasets (a diabetes drug trial and a sepsis cohort).
2. **Ask a question** in plain language, e.g. *"Did the drug lower HbA1c more than placebo?"*
3. **Get a plan and commented code.** The tutor names the outcome, exposure and method, then writes a script split into numbered, explained sections.
4. **Run it in the browser.** Python (pandas, SciPy, statsmodels, matplotlib) runs locally through [Pyodide](https://pyodide.org). Output and plots appear inline.
5. **Independent review.** Before the output is shown, a second AI call checks it. That reviewer never sees the tutor's conversation, only the question, dataset summary, code and output. It looks at whether the method fits, whether the numbers are internally consistent (counts add up, CIs contain their estimates, p-values agree with CIs) and whether there are red flags such as analysing an ID column. Its verdict (looks reasonable, read with caution, or likely wrong) appears above the output. If it judges a fresh answer likely wrong, the tutor revises the analysis once automatically. You can point the reviewer at a different model in Settings for a more independent second opinion, or turn it off.
6. **Read the results.** The tutor interprets effect sizes, 95% CIs, p-values and assumption checks, then asks two "check yourself" questions.
7. **Experiment.** Edit the code and re-run it, ask the tutor to fix errors, or export the session as a Jupyter notebook for Colab.

## Use it

Open the GitHub Pages site, then click the provider button in the top right:

| Provider | What you need |
| --- | --- |
| Demo | Nothing. Replays one prepared answer on the Diabetes trial dataset (the code really runs). |
| Anthropic Claude | An API key from console.anthropic.com |
| OpenAI | An API key from platform.openai.com |
| Azure OpenAI | Endpoint, deployment name, API version and key. Your resource must allow CORS requests from the Pages address. |

Your key is kept in `sessionStorage`, so it is cleared when the tab closes, and it goes directly from your browser to the provider. There is no DataRounds server.

## Privacy

- Your data file is parsed and analysed **in your browser**. It is not uploaded anywhere.
- By default the AI sees only **column names, types and summary statistics** (mean, SD, min, median, max, missing counts, category counts).
- Values in columns that look like **free text or identifiers** are never sent.
- Users can opt in to share up to 20 sample rows, with identifier-like columns removed.
- Questions and code outputs are sent to the AI provider you configure. The reviewer receives the same information as the tutor.
- The reviewer is another AI, not a statistician: it catches many errors but can miss some, and it can't see figures.

Do not upload identifiable patient data unless your institution has approved both this setup and the AI provider.

## Host it on GitHub Pages

1. Go to **Settings → Pages** in this repository.
2. Under **Build and deployment**, choose **Deploy from a branch**, pick `main` and `/ (root)`, then **Save**.
3. After a minute the site is live at `https://cag-lab.github.io/datarounds/`.

The whole app is one file, `index.html`, with no build step. `.nojekyll` tells Pages to serve files as they are.

## Download and run it on your own computer

You don't need to install anything to use the [live site](https://cag-lab.github.io/datarounds/). Run it locally if you want to change the code or keep using it offline after the first load.

You need [Python 3](https://www.python.org/downloads/) (any recent version) to serve the page, and an internet connection the first time so the browser can download Pyodide and the AI provider can be reached.

### 1. Get the files

**Option A: download a ZIP (no Git needed)**

1. On this repository's GitHub page, click the green **Code** button, then **Download ZIP**.
2. Unzip it. You'll get a folder called `datarounds-main`.

**Option B: clone with Git**

```bash
git clone https://github.com/cag-lab/datarounds
```

### 2. Start a local web server

Open a terminal (macOS: Terminal; Windows: PowerShell or Command Prompt), go into the folder, and start Python's built-in server:

```bash
cd datarounds          # or: cd datarounds-main  (if you downloaded the ZIP)
python3 -m http.server 8000
```

On Windows, use `python` (or `py`) in place of `python3` if `python3` isn't recognised.

### 3. Open it

Go to **http://localhost:8000** in Chrome, Edge, Firefox or Safari. Press `Ctrl+C` in the terminal to stop the server when you're done.

Double-clicking `index.html` to open it from disk usually won't work: browsers block the background worker that runs Python on `file://` pages, so the page needs to be served as above.

### Editing it

Everything lives in `index.html`: the styles, the tutor prompts (`systemPrompt()`), the sample datasets (`SAMPLES`) and the demo answer. Edit the file, save it and refresh the browser. There's no build step.

## Limitations

- First load downloads Pyodide and scientific packages (tens of MB); later loads are cached.
- `lifelines` isn't available in Pyodide; survival analyses use `statsmodels`.
- Large files (hundreds of thousands of rows) may be slow in the browser.
- Conversation history is trimmed to the last ~12 messages to fit model context limits.

## License

GPL-3.0. See [LICENSE](LICENSE).
