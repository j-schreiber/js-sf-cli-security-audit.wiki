This rule is available on the [Users](Users-and-Logins-Module) policy. Use it to get a lean report that only compares privilege-levels of users and their assignments without performing a deep scan of the actual permissions.

## Config

To enable it, add this snippet to the rules key of the respective `policy.yaml`. The rule does not have options.

```yaml
rules:
  EnforcePermissionPresets:
    enabled: true
```

## Algorithm

The rule processes two input streams to audit all users

- The privilege-level of the audited user
- The privilege-level of the user's profile and all assigned permission sets

> [!NOTE]
> This rule does not perform a deep scan of the actual permissions of the assigned entities. Output from [[EnforcePermissionClassifications]] rule on the [[Profile and Permission Set Module]] is absolutely vital to ensure, that a permission set that is classified as "Power User" only grants "Power User Permissions".

A simple example:

- A given profile is classified as "Admin"
- A given permission set is classified as "Developer"
- When auditing a user that has the privilege level of "Developer", the rule will create no violation
- When auditing a user that is not present in the policy, the user will be treated with the default privilege level (which is usually "Standard User"). In that case, the rule will report 2 violations.

## Remedy

For any violation, review the following options to resolve them:

1. Remove the permission set or profile assignment from the user.
2. Check the privilege-level of the user and consider a higher level (e.g. upgrade a "Standard User" to "Power User")
3. Check the privilege-level of the permission set or profile and consider a lower level