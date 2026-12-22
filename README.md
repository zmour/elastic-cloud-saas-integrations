# Elastic integrations : Cloud platforms, CNAPP and SaaS audit

7 intégrations Elastic Agent / Fleet pour les plateformes cloud, le CNAPP et l'audit des applications SaaS, prêtes à installer sur une stack Elastic.
Ce dépôt fait partie d'un ensemble de 8 dépôts par famille (liste en bas de page).

> ⚠️ Statut : version 0.1.0, contribution personnelle réalisée avec l'aide de l'IA. Chaque intégration est proposée à Elastic dans une PR sur [elastic/integrations](https://github.com/elastic/integrations) ; aucune n'est encore acceptée. Les tests `elastic-package` sur une stack réelle n'ont tourné que pour `webex`.

## Installer

Les paquets construits (`<nom>.zip` + `all-integrations.zip`) sont publiés dans la [release *latest*](../../releases/latest), reconstruite par GitHub Actions à chaque push sur `main`.

**Une seule intégration (interface Kibana)** : *Integrations → Upload integration*, puis choisir `<nom>.zip`.

**Toutes, ou une sélection (API Fleet)** :

```bash
export KIBANA_URL=https://mon-kibana:5601
export KIBANA_API_KEY=<clé API avec droits Fleet / Integrations>
./install.sh all
./install.sh alibaba_cloud oci
```

**Développeurs** : `cd packages/<nom> && elastic-package build`, puis `elastic-package install` sur une stack locale.
Le workflow *test-package* (Actions → Run workflow) lance les tests `elastic-package` d'un package sur une stack Elastic éphémère.

## Intégrations

| Package | Titre | Description | Kibana | PR Elastic |
|---|---|---|---|---|
| `alibaba_cloud` | Alibaba Cloud ActionTrail | Collect Alibaba Cloud ActionTrail audit events from Simple Log Service (SLS) with Elastic Agent. | `^8.19.0 \|\| ^9.1.0` | [#23170](https://github.com/elastic/integrations/pull/23170) |
| `oci` | Oracle Cloud Infrastructure Audit | Collect Oracle Cloud Infrastructure (OCI) audit logs through OCI Streaming with Elastic Agent. | `^8.19.0 \|\| ^9.1.0` | [#23169](https://github.com/elastic/integrations/pull/23169) |
| `qualys_totalcloud` | Qualys TotalCloud CSPM | Collect cloud posture control evaluations (CSPM) for AWS, Azure and GCP from Qualys TotalCloud with Elastic Agent. | `^8.19.0 \|\| ^9.1.0` | [#23192](https://github.com/elastic/integrations/pull/23192) |
| `vanta` | Vanta | Collect compliance test results and vulnerabilities from Vanta with Elastic Agent. | `^8.19.0 \|\| ^9.1.0` | [#23161](https://github.com/elastic/integrations/pull/23161) |
| `zendesk` | Zendesk | Collect audit logs from Zendesk with Elastic Agent. | `^8.19.0 \|\| ^9.1.0` | [#23157](https://github.com/elastic/integrations/pull/23157) |
| `teamviewer` | TeamViewer | Collect audit events and connection reports from TeamViewer with Elastic Agent. | `^8.19.0 \|\| ^9.1.0` | [#23158](https://github.com/elastic/integrations/pull/23158) |
| `webex` | Cisco Webex Control Hub | Collect admin audit events and user sign-in/sign-out events from Cisco Webex Control Hub with Elastic Agent. | `^9.4.0` | [#23196](https://github.com/elastic/integrations/pull/23196) |
| `lacework` | Lacework FortiCNAPP | Collect alerts from Lacework FortiCNAPP (cloud, workload, container and identity threats) with Elastic Agent. | `^8.19.0 \|\| ^9.1.0` | [#23347](https://github.com/elastic/integrations/pull/23347) |

## À venir

Intégrations retenues pour cette famille dans le [lot 3 (décision Go / No-Go)](https://github.com/zmour/elastic-integrations/blob/main/docs/lot3-go-no-go.md), pas encore construites :

| Package | Produit | Décision | Preuve de demande |
|---|---|---|---|
| `orca_security` | Orca Security | APPROVE | Issue elastic #1143 (fermée sans package) ; Sentinel ; Datadog ; Google SecOps SOAR |
| `aqua_security` | Aqua Security | APPROVE | Datadog ; Google SecOps ; app Sumo Logic |
| `databricks` | Databricks | APPROVE | Sentinel ; app Sumo Logic (Databricks Audit) |
| `bigid` | BigID | APPROVE | Sentinel (BigID) |
| `hubspot` | HubSpot | APPROVE | Sentinel (Hubspot) |
| `miro` | Miro | APPROVE | Sentinel (Miro) |
| `mulesoft` | MuleSoft Anypoint | APPROVE | Sentinel ; Google SecOps |

Lot 4 ([décision Go / No-Go détaillée](docs/lot4-go-no-go.md)) :

| Package | Produit | Décision | Preuve de demande |
|---|---|---|---|
| `appomni` | AppOmni | APPROVE | Datadog appomni ; Google SecOps ; Panther |
| `obsidian_security` | Obsidian Security | APPROVE | Sentinel « Obsidian Datasharing » ; Datadog obsidian-security ; Google SecOps |
| `valence` | Valence Security | APPROVE | Sentinel : Valence Security ; Google SecOps VALENCE |
| `n8n` | n8n | APPROVE | Datadog n8n ; Google SecOps N8N_SECURITY_AUDIT_LOGS |
| `sentry` | Sentry | APPROVE | Google SecOps : parser Sentry |
| `dynatrace` | Dynatrace (audit, problèmes, sécurité) | APPROVE | Sentinel : Dynatrace ; Google SecOps DYNATRACE |
| `ngrok` | ngrok | APPROVE | Datadog ngrok |

## Autres familles

- [elastic-identity-integrations](https://github.com/zmour/elastic-identity-integrations) : les sources d'identité, d'IAM et de PAM
- [elastic-threat-intel-integrations](https://github.com/zmour/elastic-threat-intel-integrations) : la threat intelligence, la déception et la surface d'attaque
- [elastic-devsecops-integrations](https://github.com/zmour/elastic-devsecops-integrations) : le CI/CD, la sécurité du code, les dépôts d'artefacts et les passerelles d'API
- [elastic-infrastructure-integrations](https://github.com/zmour/elastic-infrastructure-integrations) : la virtualisation, les équipements réseau, les bases de données et les serveurs d'applications
- [elastic-data-protection-integrations](https://github.com/zmour/elastic-data-protection-integrations) : la sauvegarde et le stockage
- [elastic-endpoint-email-integrations](https://github.com/zmour/elastic-endpoint-email-integrations) : les postes, les mobiles, la messagerie et la sensibilisation
- [elastic-network-security-integrations](https://github.com/zmour/elastic-network-security-integrations) : les pare-feu, proxys, NDR, VPN et la micro-segmentation

## Licence

Elastic License 2.0 (`source.license` de chaque manifest).
