This document provides an comprehensive documentation over all rules available to a policy. It explains the violations that are rule creates, and how you can fix them to be compliant.

## Profiles

### `EnforceUserPermissionClassifications`

Enforces compliance with the risk-level that is associated with a user permission that is granted by the profile. If the profile preset does not allow a certain risk-level, the rule is violated. To learn more about valid combinations, read [[Permissions Classification]].

#### Example

If you use a classification that has `ViewSetup` classified as `High`, this permission is only allowed for presets of "Admin" or higher. If a profile that uses "Standard User" holds this permission, this is a violation.

#### Fixing Violations

To fix violations, you have two options:

- Give a higher preset to the profile (e.g. grant the "Developer" profile)
- Change the risk level of this particular permission (e.g. classify `CustomizeApplication` to "Low", so even Standard Users may have it)

It is up to you to make smart decisions.

### `EnforceCustomPermissionClassifications`

Works similar to `EnforceUserPermissionClassifications`, but enforces compliance for custom permissions.

## Permission Sets

### `EnforceUserPermissionClassifications`

Works identical to the same rule on Profiles.

### `EnforceCustomPermissionClassifications`

Works identical to the same rule on Profiles.

## Connected Apps

> coming soon

## Users

Rules in this policy analyse the user object together with a user's login history and their permissions (via assigned permission sets and profiles).

### `NoOtherApexApiLogins`

This rule searches for logins of the type `Other Apex API`, which is an insecure login type. It used to be the go-to way to connected integration users with a username, password and security token. This means, that the integration stores both username and password and most certainly uses an outdated library to connected to Salesforce.

This rule uses **policy-level configuration** to determine how far the login history is analysed.

```yaml
enabled: true
options:
  loginHistoryLastNDays: 30
```

To fix violations, move to an OAuth-based flow for the integration user.

### `NoInactiveUsers`

This rule checks the login history of a **active** users to determine, if they are actively using Salesforce. It uses **rule-level configuration** to determine, when a User is considered inactive.

```
rules:
  NoInactiveUsers:
    enabled: true
    options:
      daysAfterUserIsInactive: 90
```

There are two types of violations from this rule:

- User has not logged in in the last N days
- User has never logged in

## Audit Log

> coming soon