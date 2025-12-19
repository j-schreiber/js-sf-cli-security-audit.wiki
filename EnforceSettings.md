Enforces arbitrary values for any Salesforce setting. This rule can be used to enforce any setting that is stored in the [`settings`](https://developer.salesforce.com/docs/atlas.en-us.api_meta.meta/api_meta/meta_settings.htm) directory.

## Config

To use this rule, create a rule with the name of the setting to your `settings.yaml`. The options body is required and is a complex object that consists of valid properties for the setting. For specified properties that do not exist, the rule reports warnings.

```yaml
rules:
  Enforce<SettingsName>:
    enabled: true
    options:
      anyValidProperty: expectedValue
```

For example, to enforce `SecuritySettings`, add an entry like this to the `rules` object. Remember, that you can use any valid property in the `options` of the rule. Nested objects (such as `sessionSettings`) are traversed recursively.

```yaml
EnforceSecuritySettings:
  enabled: true
  options:
    canUsersGrantLoginAccess: false
    enableAdminLoginAsAnyUser: false
    enableCoepHeader: true
    enableCoopHeader: true
    sessionSettings:
      lockSessionsToIp: true
```

## Limitations

The rule currently only allows to assert the following values: `object`, `string`, `number`, and `boolean`. You cannot assert lists.