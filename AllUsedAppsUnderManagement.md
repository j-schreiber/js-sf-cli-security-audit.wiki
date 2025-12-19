All connected apps that are used by users must also be "installed" on the org (which means an admin can manage the app's policies).

## Config

To enable it, add this snippet to the rules key of the `connectedApps.yaml`. The rule does not accept additional options.

```yaml
rules:
  AllUsedAppsUnderManagement:
    enabled: true
```

## Rationale

The default policies for external apps that are integrating with Salesforce are not secure (e.g. perpetual validity for refresh tokens, users can self-authorize). To be able to change these settings, an admin must "install" a connected app from the "OAuth Usage" panel.

## Algorithm

The rule exports all `OAuthToken` that users granted and compares the name of the app with the list of installed Connected Apps on the org. If the app is not installed, a violation is created.

## Remediation

For any violation, review the following options you have to resolve them:

1. Manually revoke the OAuth Token of all users who use this app
2. Install the app in your org (You do not need to change it's policies)