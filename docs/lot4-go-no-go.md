# Lot 4 : décision Go / No-Go (cloud-saas)

Candidats évalués le 18/12/2026 avec la matrice Go / No-Go : absents du catalogue Elastic (525 packages) et sans PR ouverte sur elastic/integrations (404 PR vérifiées). 7 retenu(s) (APPROVE), 0 en réserve ou en attente de preuve. Aucune intégration n'est encore construite.

| Package | Produit | Décision | Preuve de demande | Collecte envisagée | Lien de preuve |
|---|---|---|---|---|---|
| `appomni` | AppOmni | APPROVE | Datadog appomni ; Google SecOps ; Panther | http_endpoint + aws-s3 (Event Streaming) | [lien](https://docs.datadoghq.com/integrations/appomni/) |
| `obsidian_security` | Obsidian Security | APPROVE | Sentinel « Obsidian Datasharing » ; Datadog obsidian-security ; Google SecOps | CEL : alertes, événements, audit | [lien](https://docs.datadoghq.com/integrations/obsidian-security/) |
| `valence` | Valence Security | APPROVE | Sentinel : Valence Security ; Google SecOps VALENCE | CEL / webhook : alertes SaaS (posture, identités) | [lien](https://github.com/Azure/Azure-Sentinel/tree/master/Solutions/Valence%20Security) |
| `n8n` | n8n | APPROVE | Datadog n8n ; Google SecOps N8N_SECURITY_AUDIT_LOGS | filestream / http : logs + audit sécurité | [lien](https://docs.datadoghq.com/integrations/n8n/) |
| `sentry` | Sentry | APPROVE | Google SecOps : parser Sentry | CEL : audit logs d'organisation | [lien](https://docs.cloud.google.com/chronicle/docs/reference/default-parsers) |
| `dynatrace` | Dynatrace (audit, problèmes, sécurité) | APPROVE | Sentinel : Dynatrace ; Google SecOps DYNATRACE | CEL : API v2 (audit, problems, security problems) | [lien](https://github.com/Azure/Azure-Sentinel/tree/master/Solutions/Dynatrace) |
| `ngrok` | ngrok | APPROVE | Datadog ngrok | http_endpoint : event destinations (trafic + audit) | [lien](https://docs.datadoghq.com/integrations/ngrok/) |
