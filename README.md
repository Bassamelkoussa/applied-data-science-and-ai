# Applied Data Science and AI

**20 notebooks · 7 modules · Python 3.12**

How much demand should a bike rental service expect tomorrow? Which customer groups drive sales? When does a language model misread Arabic feedback? Work through these questions with Python and finish by prototyping an automation for a real business decision.

[Start with Python](01-python-foundations/README.md) · [Explore the datasets](datasets/README.md) · [Jump to the capstone](07-capstone-project/README.md)

## Learning path

| Module | What you will do | Estimated time |
| --- | --- | --- |
| [01 · Python foundations](01-python-foundations/README.md) | Build and filter a pandas table. | 45 min |
| [02 · Data analysis](02-data-analysis/README.md) | Find missing values and explain housing prices with charts. | 2 hours |
| [03 · Statistics](03-statistics/README.md) | Choose a test for a question and interpret uncertainty. | 3–4 hours |
| [04 · Machine learning](04-machine-learning/README.md) | Compare regression, classification and clustering on new data. | 4–5 hours |
| [05 · Generative AI](05-generative-ai/README.md) | Evaluate sentiment predictions on 150 Arabic comments. | 45 min |
| [06 · Business case studies](06-business-case-studies/README.md) | Use transactions, sales and invoices to recommend a business action. | 3 hours |
| [07 · Capstone project](07-capstone-project/README.md) | Design an automation prototype with a human review step. | 2–3 hours |

## Run a lesson

**In a browser** — Open a module and choose **Open in Colab**. The first cell clones the public course files into the runtime when needed. Use the local environment below for the tested package versions.

**On your computer** — Install Git and Python 3.12. From a terminal run

```bash
git clone https://github.com/Bassamelkoussa/applied-data-science-and-ai.git
cd applied-data-science-and-ai
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m jupyterlab
```

On Windows, create the environment with `py -3.12 -m venv .venv` and activate it in PowerShell with `.venv\Scripts\Activate.ps1`.

Open a notebook inside the checkout and run all cells in order. Generated models and tables go to `outputs/`. The Arabic lesson uses saved predictions by default. No Azure account is needed for the default path.

## Instructor

[Bassam El Koussa](https://github.com/Bassamelkoussa) · AI engineer and course curator

See the [source map and attribution notes](ATTRIBUTION.md) for original notebooks, datasets and assignment files.
