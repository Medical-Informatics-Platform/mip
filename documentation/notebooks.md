# Jupyter notebooks, the MIP Python client, and Cohort Scout

MIP offers a JupyterLab workspace alongside the web analysis workflow.
Notebooks combine Python code, analysis results, visualizations, and explanatory
text so researchers can develop and revisit reproducible federated analyses.

## Getting started

1. Open the notebook entry point in the MIP portal. Notebook access requires
   JupyterHub to be configured for the installation.
2. Open `Welcome.ipynb` and run its cells to verify the platform connection.
3. Browse the examples in `examples/` (read-only, shared by every notebook and updated
   from the mip-examples repo). To adapt one, open it and use *File > Save Notebook As*
   into `scratch/`.
4. Discover data models, datasets, and variables, build an analysis selection,
   apply filters and preprocessing, and run algorithms with the `mip` client.
5. Save personal notebooks and analysis scripts in `scratch/`.

The workspace includes the `mip-client` package and configures the connection
for your notebook session.

```python
import mip

client = mip.Client.from_env()
catalog = client.catalog()
```

The client exposes analysis selections and pipelines for filters, missing-value
handling, outlier treatment, and reusable K-means cluster columns. Notebook
requests go through the platform backend and its access controls to Exaflow.
Patient-level records remain at the contributing sites.

## Use MIP from your own computer

Use the same Python client from scripts or notebooks on your own computer or
server. Remote sign-in requires a MIP deployment that has enabled local-client
access. The client uses the dataset permissions assigned to your portal account.

Install the 0.3.0 client from the release tag with Python 3.10–3.12 and Git.

```bash
python -m pip install "mip-client @ git+https://github.com/Medical-Informatics-Platform/mip-jupyter@0.3.0#subdirectory=python-client"
```

Replace `https://mip.example.org` with the HTTPS URL of your MIP portal and
run `mip login https://mip.example.org`. Open the link it prints, check that the
code matches, and approve the sign-in. On a headless machine, create an access
token on the portal's account page, run `mip login --token https://mip.example.org`,
and paste the token when prompted.

Once signed in, run `mip catalog` to list the data models you can access, or
import `mip` and call `mip.Client.from_env()` in a Python script. Use `mip logout`
to end the sign-in for that computer. [Remote access and troubleshooting](https://github.com/Medical-Informatics-Platform/mip-jupyter/blob/0.3.0/docs/user/remote-access.md)

### Work with an AI assistant

Run `mip agent init` in your project directory to generate `AGENTS.md` and a
`CLAUDE.md` that points to it. Your assistant can use `mip guide`, `mip catalog`,
`mip search-variables`, and `mip algorithms` to find guidance and prepare Python
analyses. Use an assistant approved for the data and results you share with it.
These commands are available wherever you install the client. Cohort Scout is
available in the hosted notebook workspace when configured.

## Notebook support agent

**Cohort Scout** is the MIP notebook support agent available through Jupyter AI
when the assistant service is configured. It helps researchers create and edit
notebooks, understand existing code and analysis results, discover available
analyses, and use the MIP Python client.

Example requests include:

- “Create a notebook that explores the available datasets and runs a histogram.”
- “Explain the preprocessing steps and algorithm used in this notebook.”
- “Help me adapt an example analysis to my selected variables.”

## Repository and further reading

The workspace template, Python client, Jupyter images, and assistant integration
ship together. Example notebooks are maintained in a separate repository.
[mip-jupyter 0.3.0](https://github.com/Medical-Informatics-Platform/mip-jupyter/tree/0.3.0) ·
[mip-examples](https://github.com/Medical-Informatics-Platform/mip-examples)

- [Quickstart](https://github.com/Medical-Informatics-Platform/mip-jupyter/blob/0.3.0/docs/user/quickstart.md)
- [Python client API reference](https://github.com/Medical-Informatics-Platform/mip-jupyter/blob/0.3.0/docs/user/api-reference.md)
- [Workspace guide](https://github.com/Medical-Informatics-Platform/mip-jupyter/blob/0.3.0/docs/user/workspace-guide.md)
- [Operator integration guide](https://github.com/Medical-Informatics-Platform/mip-jupyter/blob/0.3.0/docs/operators.md)
