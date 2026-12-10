# Table of contents

* [Introduction](README.md)

## Architecture

* [System architecture overview](architecture/system-architecture-overview.md)
* [Cross-repo dependency map](architecture/cross-repo-dependency-map.md)
* [API Guide](architecture/api-guide.md)
* [Consent Management (DPDPA)](architecture/consent-management.md)
* [Integrations](architecture/integrations/README.md)
  * [ABDM - FHIR Developer Intro](architecture/integrations/abdm-fhir-developer-intro/README.md)
    * [AMRIT ↔ ABDM Integration](architecture/integrations/abdm-fhir-developer-intro/amrit-abdm-integration/README.md)
      * [Milestone One (M1) - ABHA & Identity Layer](architecture/integrations/abdm-fhir-developer-intro/amrit-abdm-integration/milestone-one-m1-abha-and-identity-layer.md)
      * [Milestone Two (M2) - HIP Data Sharing](architecture/integrations/abdm-fhir-developer-intro/amrit-abdm-integration/milestone-two-m2-hip-data-sharing.md)
      * [Milestone Three (M3) - HIU Data Consumption](architecture/integrations/abdm-fhir-developer-intro/amrit-abdm-integration/milestone-three-m3-hiu-data-consumption.md)
      * [ABDM - AMRIT Sandbox Server runbook](architecture/integrations/abdm-fhir-developer-intro/amrit-abdm-integration/abdm-amrit-sandbox-server-runbook.md)
      * [HIP-Initiated Linking Module](architecture/integrations/abdm-fhir-developer-intro/amrit-abdm-integration/hip-initiated-linking-module.md)
      * [To Do/Future Enhancements](architecture/integrations/abdm-fhir-developer-intro/amrit-abdm-integration/to-do-future-enhancements.md)

## Developer Guide

* [Codebase structure](developer-guide/codebase-structure.md)
* [Development environment setup](developer-guide/development-environment-setup/README.md)
  * [System Requirements](developer-guide/development-environment-setup/system-requirements.md)
  * [Software dependencies](developer-guide/development-environment-setup/software-dependencies.md)
  * [Installation Instructions](developer-guide/development-environment-setup/installation-instructions/README.md)
    * [For UI repositories](developer-guide/development-environment-setup/installation-instructions/for-ui-repositories.md)
    * [For API repositories](developer-guide/development-environment-setup/installation-instructions/for-api-repositories.md)
  * [Common Issues and Troubleshooting](developer-guide/development-environment-setup/common-issues-and-troubleshooting.md)
* [MMU Offline Setup](developer-guide/mmu-offline-setup.md)
* [Elasticsearch](developer-guide/elasticsearch/README.md)
  * [Installation Instructions](developer-guide/elasticsearch/installation-instructions.md)
  * [Elasticsearch Sync Operations Guide](developer-guide/elasticsearch/elasticsearch-sync-operations-guide.md)

## Deployment

* [Installation guide](deployment/installation-guide.md)
* [CI/CD pipelines](deployment/ci-cd-pipelines.md)
* [Observability](deployment/observability.md)
* [Wildfly](deployment/wildfly/README.md)
  * [SSL Configuration for WildFly](deployment/wildfly/ssl-configuration-for-wildfly.md)

## Data Management

* [Database schema](data-management/database-schema.md)
* [Data privacy and security](data-management/data-privacy-and-security.md)
* [Data export](data-management/data-export.md)
* [Reporting](data-management/reporting/README.md)
  * [Integrating DHIS2 with AMRIT](data-management/reporting/integrating-dhis2-with-amrit.md)
  * [Example Python Scripts](data-management/reporting/example-python-scripts.md)

## Community and Support

* [Contributing to AMRIT](community-and-support/contributing-to-amrit.md)
* [How to get help](community-and-support/how-to-get-help.md)
* [Code of conduct](community-and-support/code-of-conduct.md)
* [Contribution guidelines](community-and-support/contribution-guidelines.md)
