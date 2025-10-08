The fundamental idea is, that everything that defines the audit, should be tracked as a human- and machine-readable source file in a git repository. This enables the following features:

- Native audit trail of all changes
- Fully CI/CD enabled
- Delegated policy management and audit runs
- Self-service capabilities

See [[Policy Files and Directories]] for an overview how files are organized.

## Native audit trail of all changes

A native functionality of git is a full audit trail of all file changes. Depending on your repository hoster, you can also restrict who has write access to the repository and how changes can be made. 

## Fully CI/CD enabled

Use the native functionality of your CI provider (e.g. GitHub Actions, CircleCI or GitLab Pipelines) to run audits regularly or every time the policies are changed. No extra costs for a new vendor, use what you already have.

Needless to say, that this is the foundation for ongoing governance.

## Delegated policy management and audit runs

Smaller teams may not have the capabilities to perform and configure an audit. They may still need to be compliant with certain guidelines (e.g. from ISO 27001 or NIS2, if their organisation undergoes certification).

It is simply to delegate the security audit to an external partner, without giving away control. A partner could set up all policies once and then hand over the repo for ongoing governance. Or, as security guidelines evolve, could manage the repo for you.

## Self-service capabilities

In international organizations, it is not uncommon that a centralized ISO office provides guidelines how organizational units (OUs) must configure their Salesforce Orgs to be compliant. While the OUs are generally encouraged to manage their IT in a decentralized way, they still need to be enabled to ensure a certain level of security.

A centrally managed Git repository by your ISO office can enable self-service compliance. OUs can clone the repo and quickly verify that their org is compliant. This heavily reduces the organizational overhead to coordinate ISO office and local Salesforce Admins to achieve compliance.