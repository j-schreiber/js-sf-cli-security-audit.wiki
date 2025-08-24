Audit results are returned in a comprehensive JSON format that contains the following structured information: Executed policies, executed rules per policy, warnings and violations per rule, applied allow list, and deactivated rules.

> [!Note]
> WIP

## Types

The actual typescript types that are used to define the results.

```ts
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