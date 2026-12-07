# Components in MIP 9.3.1

MIP combines the following independently released components. These are the
versions used by the MIP 9.3.1 release.

| Repository | Version | Role and major changes |
| --- | --- | --- |
| [platform-ui](https://github.com/Medical-Informatics-Platform/platform-ui/tree/3.1.1) | 3.1.1 | Analysis Studio and Analyses Dashboard, studies and analysis groups, new data exploration and result views, account-page tokens for the `mip` client, and an enforced Content Security Policy. |
| [platform-backend](https://github.com/Medical-Informatics-Platform/platform-backend/tree/11.0.1) | 11.0.1 | Analysis and study APIs, RabbitMQ analysis submission, clearer analysis errors, and stronger sign-in, session, and dataset access checks. |
| [exaflow](https://github.com/madgik/exaflow/tree/1.4.0) | 1.4.0 | RabbitMQ analysis consumer, FastAPI controller, PCA component columns, fit and reuse modes for K-means cluster columns, and one worker role. |
| [mip-jupyter](https://github.com/Medical-Informatics-Platform/mip-jupyter/tree/0.3.0) | 0.3.0 | JupyterHub and JupyterLab images, Cohort Scout, and `mip-client` for Python scripts, notebooks, and AI assistants. The package provides the `mip` Python module and CLI. |

## Deployment and infrastructure

- [Deployment package](../deployment): local and federated installation tooling
  in this repository.
- [MIP Infrastructure](https://github.com/Medical-Informatics-Platform/mip-infra):
  MIP KaaS infrastructure based on ArgoCD deployments.
- The MIP chart provisions RabbitMQ 4.4.1 for analysis requests and replies.
  [RabbitMQ deployment](../deployment/kubernetes/README.md#analyses-through-rabbitmq)
- The optional notebook operator provisions notebook pods and volumes. Its
  HTTPS spawn API lets JupyterHub manage notebook sessions without Kubernetes
  API access. [Notebook operator](notebook-operator.md)
- [Notebook integration notes](https://github.com/Medical-Informatics-Platform/mip-jupyter/blob/0.3.0/docs/operators.md):
  JupyterHub, authentication, workspace images, and assistant configuration.

Deploy the listed versions together. External clients must migrate to
`/services/analyses` and `/services/studies` for analysis and study management.
[Backend API contracts](https://github.com/Medical-Informatics-Platform/platform-backend/blob/11.0.1/docs/context/module-index.md) ·
[Upgrading from 9.2.x](../deployment/kubernetes/README.md#upgrading-from-92x)

Notebook access requires JupyterHub deployment and authentication wiring, and
Cohort Scout requires its assistant service to be configured.

## Additional standalone tools

- [Quality Control Tools](https://github.com/HBPMedical/DataQualityControlTool/tree/v.4.1)
- [DataCatalog](https://github.com/Medical-Informatics-Platform/datacatalog/tree/3.0.0)
