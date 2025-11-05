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

> coming soon

## Audit Log

> coming soon