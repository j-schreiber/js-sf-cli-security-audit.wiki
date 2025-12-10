This polymorphic rule is available for [Profiles, Permission Sets](Profile-and-Permission-Set-Module), and [Users](Users-and-Logins-Module) policies. The behavior is slightly different, but the logic is always the same: It ensures that a given _entity_ (profile, permset or user) does not have a permission that they should not have.

## Config

To enable it, add this snippet to the respective policy.yaml

```yaml
rules:
  EnforcePermissionClassifications:
    enabled: true
```

> [!NOTE]
> For orgs that were never audited, we recommend to **disable** this rule on users. The rule quickly reports hundreds or thousands of 
> violations, which can be overwhelming for first-time usage. The results are redundant with the violations from permissionSets and profile 
> policy. 
>
> For first-time audits, it is recommended to only enable [[EnforcePermissionPresets]] for users.