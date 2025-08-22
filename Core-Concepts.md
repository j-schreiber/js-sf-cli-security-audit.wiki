This wiki describes core concepts of the audit tool. It is a CLI Plugin that does comprehensive (and configurable) security audit for an org, designed specifically for enterprises that need reproducible and automated compliance checks (due to general requirements or for certifications such as ISO 27001,NIS-2)

## Design Principles

The tool is designed with configurability, auditability, repeatability and transparency in mind. It is not about "understanding which user has what permissions". Instead, it is about "ensuring, that a defined set of 30 critical permissions is only assigned to 2 admins".

1. Policies and classifications are managed as source files (think of a git repo that stores your audit policies).
2. The audit is configured by modifying policy and classification files.
3. Run with the Salesforce CLI: A simple command interface (with all complexity in policy configs) to automate your audits.
4. Automate your audits and create standardized reports for your (C)ISO-Office.
5. Use allow-list to explicitly document acceptable policy exceptions.
6. Extendability by design: Decide which existing rules to run or implement your own rules and include them in the audit.

## Policies

The audit engine is modularized and config-driven. Each module, defines policies that are executed in an audit run. If a policy does not exist or is disabled, it is not executed. Each policy has a predefined set of rules that can be executed.

- [Profiles and Permission Sets](https://github.com/j-schreiber/js-sf-cli-security-audit/wiki/Profile-and-Permission-Set-Module)
- (Assigned) User Permissions
- Connected Apps (and Usage)
- User Logins
- Global Object Sharing Settings

### Profiles and Permission Sets

Classify your permission sets and profiles against one of the fixed presets: **Developer**, **Admin**, **Power User**, and **Standard User**. Based on a classification of all available `userPermission` and `customPermission`, the policy audits that none of your profiles and perm sets have a permission, that is not allowed in the preset.

A simple example: `CustomizeApplication` is a **Critical** permission, that is only allowed with the Developer preset (this is fixed). Based on your requirements, you can configure that no profile has a preset _higher_ than Admin (not allowing permissions that are classified as critical).

If you run the audit, and a profile has `CustomizeApplication`, the audit reports an violation.

Read more [here](https://github.com/j-schreiber/js-sf-cli-security-audit/wiki/Profile-and-Permission-Set-Module).

### (Assigned) User Permissions

Similar to the audit for profiles and permission sets, this module compares the profile and the assigned permission sets of an user. Each user that is more privileged than the standard user is configured a priviledge level. Then, the audit compares if the user has a profile or permission set assigned, that is higher than their priviledge.

Because permissions are already audited (and reported) on profile or permission set level, this module only checks against the configured preset of the perm set