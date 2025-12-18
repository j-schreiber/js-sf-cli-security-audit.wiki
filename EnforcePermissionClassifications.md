This polymorphic rule is available for [Profiles, Permission Sets](Profile-and-Permission-Set-Module), and [Users](Users-and-Logins-Module) policies. The behavior is slightly different, but the underlying logic is identical: It ensures that a given _entity_ (profile, permset or user) does not have a permission that they _should_ not have.

## Config

To enable it, add this snippet to the rules key of the respective `policy.yaml`

```yaml
rules:
  EnforcePermissionClassifications:
    enabled: true
```

> [!NOTE]
> For orgs that were never audited, we recommend to **disable** this rule on the user policy. The rule quickly reports hundreds or thousands 
> of violations, which can be overwhelming for first-time usage. The results are redundant with the violations from permissionSets and 
> profile policy. 
>
> For first-time audits, it is recommended to only enable [[EnforcePermissionPresets]] for users.

## Algorithm

The rule processes two input streams to audit the entities of its policy:

- The privilege-level of the audited entity (from the respective policy file)
- The [permission classification](Permissions-Classification) for standard- and custom permissions (from the classifications file)

With these inputs, it basically compares that a given permission set or profile does not grant a permission that is higher than it's privilege allows. For users, it analyses every assigned permission set and the user's profile and classifies those with the **user's privilege-level**.

A simple example:

- A given profile is classified as "Admin", which means it only allows permissions up to "High" classification
- This profile grants the `CustomizeApplication` permission, which is classified as `Critical`.
- The profile also grants `ViewSetup`, which is classified as `High`.
- When auditing the profile, the rule will create 1 violation, for `CustomizeApplication`.
- When auditing a user, it depends on the user's privilege-level. If the user is a Power User, the rule will report 2 violations (for both permissions). If the user is a Developer, the rule will report 0 violations.

## Remedy

For any violation, review the following options you have to resolve them:

1. For permission sets and profile: Remove the respective permission from the entity.
2. For users: Remove the permission set or profile assignment from the user.
3. Check the privilege-level of the entity and consider a higher level (e.g. upgrade a "Standard User" to "Power User")
4. Review the risk-classification of the permission itself. Depending on your needs, you can effectively allow a permission by lowering its classification (e.g. classifying `CustomizeApplication` as "High" will allow it for all Admins).