This wiki describes core concepts of the audit tool. It is a CLI Plugin that does comprehensive (and configurable) security audit for an org, designed specifically for enterprises that need reproducible and automated compliance checks (due to general requirements or for certifications such as ISO 27001,NIS-2)

## Design Principles

The tool is designed with configurability, auditability, repeatability and transparency in mind. It is not about "understanding which user has what permissions". Instead, it is about "ensuring, that a defined set of 30 critical permissions is only assigned to 2 admins".

1. Policies and classifications are managed as source files (think of a git repo that stores your audit policies).
2. The audit is configured by modifying policy and classification files.
3. Run with the Salesforce CLI: A simple command interface (with all complexity in policy configs) to automate your audits.
4. Automate your audits and create standardized reports for your (C)ISO-Office.
5. Use allow-list to explicitly document acceptable policy exceptions.
6. Extendability by design: Decide which existing rules to run or implement your own rules and include them in the audit.

## Policy Modules

The audit engine is modularized and config-driven. Each module defines policies that are executed when an audit is performed. If a policy does not exist or is disabled, it is not executed. Each policy has a predefined set of rules that can be executed.

- [[Profile and Permission Set Module]]
- [[User Permissions Module]]
- Connected Apps (and Usage)
- User Logins
- Global Object Sharing Settings

See [[Policy Files and Directories]] for an in-depth explanation of folder structure.

## Allow-Listing

The fundamental assumption is, that there are acceptable violations - as long as they are documented and explained. The idea is not not apply the loosest policies possible to not have violations. Instead, you configure reasonable policies and then proceed to explain in your allow-list, why your CTO requires Developer Permissions ;).

Read more in [[Allow-Listing Violations]].

## Automation First

We try to encapsulate all complexity in the respective policy configurations (which are tracked in source code). As a byproduct, the command signatures are very simple and have very little room for customization. The plugin implements three commands

- [[Run Audit]]: Use existing policy files to run an audit on a target org and produce a report.
- [[Initialise New Audit]]: Initialise fresh policy files with sane defaults from a target org.
- [[Review Audit]]: Compare existing policy files with a target org. Useful if you enabled features or deployed more permission sets.
