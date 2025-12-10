The "Connected Apps Module" audits your **inbound Salesforce Integrations**, i.e. "Connected Apps". This includes all three categories: User-approved apps that are not installed on your org, apps that were _installed_ by an admin, and apps your org owns (that were created by a developer).

## Example Configuration

The policy does not require to classify entities, so it is fully portable and requires no setup.

```yaml
enabled: true
rules:
  AllUsedAppsUnderManagement:
    enabled: true
  NoUserCanSelfAuthorize:
    enabled: true

```