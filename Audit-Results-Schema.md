Audit results are returned in a comprehensive JSON format that contains the following structured information: Executed policies, executed rules per policy, warnings and violations per rule, applied allow list, and deactivated rules.

> [!Note]
> WIP

## Types

The actual typescript types that are used to define the results.

### AuditPolicyResult

Full result of a policy. Includes executed rules and not-executed rules.

```ts
export type AuditPolicyResult = {
  /**
   * Flag that indicates, if the policy was executed.
   */
  enabled: boolean;

  /**
   * All executed rules were compliant.
   */
  isCompliant: boolean;

  /**
   * Record of rules that were executed. Rules are mapped by their name.
   */
  executedRules: {
    [ruleName: string]: PolicyRuleExecutionResult;
  }

  /**
   * List of rules that exist for the policy that were not executed.
   */
  skippedRules: PolicyRuleSkipResult[];

  /**
   * If the policy was not enabled, a brief message that explains why.
   */
  disabledReason?: string;

  /**
   * Path to the config file that was processed for this audit.
   */
  configPath?: string;
}

```

### PolicyRuleExecutionResult

Execution result of the individual rule from a policy. The configs

```ts
export type PolicyRuleExecutionResult = {
  /**
   * Identifier of the rule, as it is configured in the policy.yml
   */
  ruleName: string;

  /**
   * Short-hand accessor, if an execution had at least one violation.
   */
  isCompliant: boolean;

  /**
   * All violations of the rule that were reported.
   */
  violations: PolicyRuleViolation[];

  /**
   * Violations that were identified, but were muted by a matching allow-list.
   * Muted violations do not affect compliance.
   */
  mutedViolations: PolicyRuleViolationMute[];

  /**
   * Components of a rule that were not successfully processed and returned errors from the org
   */
  errors: RuleComponentMessage[];

  /**
   * Components that were not auditable, but did not hinder the execution of the audit
   * Such as permissions on the org that are not classified
   */
  warnings: RuleComponentMessage[];
}
```

### AuditResult

The complete result of the audit, including a map of all executed policies

```ts
export type AuditResult = {
  /**
   * All executed policies were compliant.
   */
  isCompliant: boolean;

  /**
   * Record map of all modules (policies) that were run.
   */
  policies: {
    [moduleName: string]: AuditPolicyResult;
  }
}
```

## Example

A serialized and shorted example

```json
{
  "profiles": {
    "enabled": true,
    "isCompliant": false,
    "executedRules": {
      "NoDevelopersOnProduction": {
        "ruleName": "NoDevelopersOnProduction",
        "isCompliant": true,
        "violations": []
      },
      "SingleAdminProfile": {
        "ruleName": "SingleAdminProfile",
        "isCompliant": false,
        "violations": [
          {
            "identifier": "Custom Admin Profile",
            "reason": "This profile is classified as Admin and used by X active users"
          },
          {
            "identifier": "Admin",
            "reason": "This profile is classified as Admin and used by Y active users"
          }
        ],
        "warnings": [
          {
            "identifier": "Some Unknown Profile",
            "details": "Profile used by Z users, but was not classified."
          }
        ]
      },
      "NoUnallowedPermsInProfileOrPermSet": {
        "ruleName": "NoUnallowedPermsInProfileOrPermSet",
        "isCompliant": false,
        "violations": [
          {
            "identifier": "Standard.ViewSetup",
            "reason": "Standard profile is not allowed to have permission classified as: High"
          },
          {
            "identifier": "Custom Admin Profile.CustomizeApplication",
            "reason": "Admin profile is not allowed to have permission classified as: Critical"
          }
        ],
        "warnings": []
      }
    },
    "skippedRules": []
  },
  "permissionSets": {
    "enabled": true
  },
  "users": {
    "enabled": true
  },
  "connectedApps": {
    "enabled": true,
    "isCompliant": true
  }
}
```