This module audits the permissions and login history of users on your org. See [Rules Overview](Rules-Overview#users) to learn more about the available rules in this module and how to configure them.

> This module works slightly different than Profiles and Permission Sets. If a user is not classified in the config, it is still resolved and evaulated with the policy-level default role. This allows to keep the config tidy for large Orgs while only focusing on those of interest (Developers, Admins, etc).

## Basic Config

When a new users policy is initialised, it looks like this. We always export all active users on your org, but it makes sense to remove all users that are not of interest for you and configure the default role accordingly.

```yaml
enabled: true
options:
  defaultRoleForMissingUsers: Standard User
  analyseLastNDaysOfLoginHistory: 30
rules:
  NoOtherApexApiLogins:
    enabled: true
  NoInactiveUsers:
    enabled: true
    options:
      daysAfterUserIsInactive: 30
  EnforcePermissionClassifications:
    enabled: true
  EnforcePermissionPresets:
    enabled: true
users:
  user.name@my-domain.de:
    role: Power User
  other-user-name@my-domain.de:
    role: Admin
```

When this policy is executed, it always resolves and analyses all users on the target org. Users that are not explicitly mapped in the config are analysed with the default role that is configured in `defaultRoleForMissingUsers`.

## User Roles

To classify users, you use the same enums that are also used to classify [Profile / Permission Set presets](Profile-and-Permission-Set-Module#presets). The role of a user determines the allowed permissions. Similar to the audit for profiles and permission sets, this module analyses the profile and the assigned permission sets of an user. 

The policy includes two rules that make use of users roles.

### `EnforcePermissionPresets`

The engine compares the user role with the permission entity's preset, that is configured in the respective policy config file (`permissionSets.yaml` and `profiles.yaml`). Read more in [[Profile and Permission Set Module]] docs to learn about the risk level classifications.

### `EnforcePermissionClassifications`

This rule performs an actual deep scan of all permissions (standard and custom) that come with a profile or permission set. It executes the same logic from the same rule on profiles and permission sets ([EnforcePermissionClassifications](Rules-Overview#enforcepermissionclassifications)): It checks, that a user does not have a permission that is "higher" than their role allows.

## Rules

All rules are documented in the [Rules Overview](Rules-Overview#users)