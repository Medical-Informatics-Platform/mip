# Medical Informatics Platform (MIP)  <!-- omit in toc --> 


A federated analytics platform for clinical research networks that need to
collaborate on sensitive health data without centralizing patient-level records.
More information is available on the [MIP Website](https://ebrains.eu/data-tools-services/medical-analytics/medical-informatics-platform).

# Table of Contents <!-- omit in toc --> 

- [About MIP](#about-mip)
- [MIP 9.3.2 release](#mip-932-release)
- [MIP 9.3.1 release](#mip-931-release)
- [MIP 9.3.0 release](#mip-930-release)
- [What MIP Includes](#what-mip-includes)
- [Deployment](#deployment)
- [Federated Analysis Algorithms](#federated-analysis-algorithms)
- [Jupyter Notebooks and Support Agent](#jupyter-notebooks-and-support-agent)
- [Data Management](#data-management)
- [Architecture](#architecture)
- [Onboarding](#onboarding)

# About MIP

The Medical Informatics Platform enables privacy-preserving analysis across
distributed clinical datasets. Hospitals and data providers keep patient-level
data within their local governance boundaries, while researchers can run
federated statistical and machine-learning analyses across participating sites.

This repository collects the technical, deployment, data-management, and
architecture documentation needed to understand, deploy, and operate MIP.

# MIP 9.3.2 Release

Platform UI 3.1.2 displays an explicit privacy empty-state message when all
histogram bins are masked below the privacy threshold in Data Exploration
and Data Handling.
[Component versions](documentation/Components.md) · [Platform UI release notes](https://github.com/Medical-Informatics-Platform/platform-ui/releases/tag/3.1.2)

# MIP 9.3.1 Release

Platform UI 3.1.1 preserves missing-value handling for PCA and K-means when
analyses use derived columns and improves the Analysis Studio interface.
[Component versions](documentation/Components.md) · [Platform UI release notes](https://github.com/Medical-Informatics-Platform/platform-ui/releases/tag/3.1.1)

# MIP 9.3.0 Release

- **Programmatic and AI-assisted access.** Install `mip-client` to discover
  data and run federated analyses from Python on your own computer or server.
  The `mip` command adds sign-in and catalog discovery, and `mip agent init`
  sets up a workspace for an AI assistant. [MIP Python client guide](documentation/notebooks.md#use-mip-from-your-own-computer)
- **Analysis Studio and Analyses Dashboard.** Explore variables and review
  prepared data in the studio, inspect updated charts and tables, and organize
  saved analyses into studies and analysis groups. API integrations use the
  `/services/analyses` and `/services/studies` endpoints. [Component versions and API links](documentation/Components.md)
- **PCA and K-means preprocessing.** The new PCA Column Creator makes
  principal component scores available as numerical inputs to downstream
  analyses. The K-means Column Creator can now fit a model directly or reuse
  an existing fit to assign cluster labels. [Federated algorithms and preprocessing](documentation/algorithms.md#preprocessing)
- **Clearer analysis errors.** Analysis messages distinguish invalid input
  and insufficient data from execution failures. Service errors distinguish
  an unavailable submission path from a run that exceeds the reply timeout.
  [Analysis error handling](documentation/Architecture.md#analysis-errors)
- **RabbitMQ and simpler Exaflow deployment.** The backend submits analyses
  and receives results through RabbitMQ. Exaflow's controller coordinates a
  single type of worker, removing the dedicated global worker and its resource
  requirements. [Kubernetes upgrade guide](deployment/kubernetes/README.md#upgrading-from-92x)
- **Notebook operator.** Kubernetes deployments can delegate notebook pod and
  volume creation to the MIP notebook operator. Its optional HTTPS spawn API
  lets JupyterHub do this without Kubernetes API access. [Notebook operator guide](documentation/notebook-operator.md)

# What MIP Includes

MIP combines a web interface, backend services, federated analysis engine,
Jupyter notebooks, deployment tooling, and supporting data-management tools.
The main [MIP building blocks](documentation/Components.md) are listed with the
repositories that host them.

# Deployment

MIP supports both local development deployments and Kubernetes-based deployments
for production-like or federated installations.

- [Deployment Documentation](deployment)

# Federated Analysis Algorithms

The algorithm documentation describes the available federated analyses and links
to the underlying Exaflow analytic engine documentation.

- [Available federated analysis algorithms](documentation/algorithms.md)
- [Exaflow Analytic Engine](https://github.com/madgik/exaflow/tree/1.4.0)

# Jupyter Notebooks and Support Agent

Use the notebook workspace to discover available data, compose preprocessing
pipelines, run federated algorithms, and document results alongside Python code.
Cohort Scout can assist with notebook creation and explanation.

- [Notebook getting-started guide](documentation/notebooks.md)
- [MIP Jupyter workspace and Python client](https://github.com/Medical-Informatics-Platform/mip-jupyter/tree/0.3.0)
- [MIP example notebooks](https://github.com/Medical-Informatics-Platform/mip-examples)

# Data Management

Data providers prepare and validate source datasets and metadata before upload.
Researchers configure filters and transformations per analysis in the Analysis
Studio or notebook pipelines.

- [Dataset onboarding: Data Management Guide](documentation/MIP_Data_management_documentation.md)

A detailed user guide for the Data Quality Control tool can be found here:
 - [Data Quality Control Tool Guide](https://github.com/HBPMedical/DataQualityControlTool/wiki)

Data Catalog is a component of MIP for EBRAINS. It enables management,
visualization, and access to data models and medical conditions.
 - [Data Catalog Guide](https://github.com/Medical-Informatics-Platform/datacatalog)

# Architecture

- [High-level view of the architecture](documentation/Architecture.md), the main building blocks and data flows.

# Onboarding

- [Onboarding to the Medical Informatics Platform MIP](https://wiki.ebrains.eu/bin/view/Collabs/onboarding-to-the-mip/) on EBRAINS Collaboratory

# Acknowledgement
This project/research received funding from the European Union’s Horizon 2020 Framework Programme for Research and Innovation under the Framework Partnership Agreement No. 650003 (HBP FPA).
