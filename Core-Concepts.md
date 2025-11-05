This page describes the core concepts and design decisions of the audit tool. The tool is a plugin for the standard SF CLI that does comprehensive (and configurable) security audit for an org.

## Who is this for?

It is designed specifically for enterprises that need **automated** and **reliable** governance at scale. Think about 10s or 100s of Salesforce Orgs where you consistently need to monitor and enforce a set of custom defined security settings, permissions and sharing settings. Of course, this works equally well for a single org.

It is not about "understanding and exploring which user has what permissions". It is about "ensuring, that a defined set of 30 well understood critical permissions is only assigned to admins".

## Design Principles

The tool is designed with **configurability**, **auditability**, **repeatability** and **transparency** in mind.

1. Policies and classifications are [managed as source files](Policies-as-Source).
2. Highly configurable through modifying the underlying policies and classifications.
3. Automation first: A simple command interface (with all complexity in policy configs) to run your audits.
4. [Create standardized reports](Report-Formatting) for your (C)ISO-Office.
5. Explicit documentation of acceptable policy exceptions through "allow listing".
6. Extendability by design: Decide which existing rules to run or implement your own rules and include them in the audit.

## Policy Modules

The audit engine is modularized and config-driven. Each module defines policies that are executed when an audit is performed. If a policy does not exist or is disabled, it is not executed. Each policy has a predefined set of rules that can be executed.

- [[Profile and Permission Set Module]]
- [[User Permissions Module]]
- [[Connected Apps Module]]
- [[Users and Logins Module]]
- [[Global Object Sharing Module]]

See [[Policy Files and Directories]] for an in-depth explanation of folder structure.

See [[Rules Overview]] to learn more about the rules in each policy.

## Allow-Listing

The fundamental assumption is, that there are acceptable violations - as long as they are documented and explained. The idea is not to apply the loosest policies possible to not have violations. Instead, you define reasonable policies and then proceed to explain in your allow-list, why your CTO requires Developer Permissions ;).

Read more in [[Allow-Listing Violations]].

## Automation First

We try to encapsulate all complexity in the respective policy configurations (which are tracked in source code). As a byproduct, the command signatures are very simple and have only few parameters. You don't customize the behavior with different command parameters. Instead, you change the driving config. The plugin implements three commands:

- [[Run Audit]]: Use existing policy files to run an audit on a target org and produce a report.
- [[Initialise New Audit]]: Initialise fresh policy files with sane defaults from a target org.
- [[Review Audit]]: Compare existing policy files with a target org. Useful if you enabled features or deployed more permission sets.
