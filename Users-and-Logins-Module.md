This module audits the permissions and login history of users on your org. See [Rules Overview](Rules-Overview#users) to learn more about the available rules in this module and how to configure them.

> This module works slightly different than Profiles and Permission Sets. If a user is not classified in the config, it is still resolved and evaulated with the policy-level default role. This allows to keep the config tidy for large Orgs while only focusing on those of interest (Developers, Admins, etc).

## Basic Config

When a new users policy is initialised, it looks like this. We always export all active users on your org, but it makes sense to remove all users that are not of interest for you and configure the default role accordingly.

```yaml
enabled: true
options:
  defaultRoleForMissingUsers: Standard User
rules:
  EnforceClassificationPresetsDeepScan:
    enabled: true
  NoOtherApexApiLogins:
    enabled: true
  NoInactiveUsers:
    enabled: true
    options:
      daysAfterUserIsInactive: 30
users:
  user.name@my-domain.de:
    role: Power User
  other-user-name@my-domain.de:
    role: Admin
```

## User Roles

To classify users, you use the same values from [Profile / Permission Set presets](Profile-and-Permission-Set-Module#presets). The role of a user determines the allowed permissions. Permissions are evaluated indirectly through the user's profile and assigned permission sets.

## Rules

All rules are documented in the [Rules Overview](Rules-Overview#users)