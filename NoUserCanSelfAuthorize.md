All connected apps are configured to allow only admin-approved users. This can be achieved by manually configuring every installed app's policy or by enabling API Access Control and activating the "only admin-approved users have access" setting.

## Config

Add this rule to your `rules` object in your `connectedApps.yml`. The rule does not accept additional options.

```yaml
enabled: false
rules:
  NoUserCanSelfAuthorize:
    enabled: true
```

## Rationale

If users can self-authorize a connected app (the default value), every standard user can authorize integrations that act on behalf of the user, with their permissions. It is recommended to change this setting to "only admin-approved users are pre-authorized", and then assign fine-grained control by enabling selected permission sets. This way, only users who are permitted to use a certain integration, can authorize it.

## Algorithm

The rule exports all connected apps that are used on the org: Those that are installed (where an admin can manage the policies) and those that only have OAuth Tokens (but are not yet installed). It then checks the app's policies and creates a violation, if the app is configured to allow self-authorization.

## Remediation

You have the following options to resolve violations

1. If the app is not yet installed, revoke a user's access token. Please note, that this does not hinder the user to simply re-authorize, if your org-wide access control settings allow this.
2. If the app is installed, navigate to the app and update it's policy. Then carefully consider, which profiles or permission sets you grant access.