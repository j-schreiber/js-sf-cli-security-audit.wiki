Audit results are returned in a comprehensive JSON format that contains the following structured information: Executed policies, executed rules per policy, warnings and violations per rule, applied allow list, and deactivated rules.

> [!Note]
> WIP

## Types

The actual typescript types that are used to define the results.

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

export type AuditPolicyResult = {
  
}

export type AuditResult = {
  [x: string]: AuditPolicyResult;
}
```

## Example

A serialized and shorted example

```json
{
  "profiles": {

  },
  "permissionSets": {

  },
  "users": {

  },
  "connectedApps": {
    
  }
}
```