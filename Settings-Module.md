This page explains the **Settings Module**, which is designed to audit almost all Salesforce "no code" settings. This policy is slightly different than the other policies: It has a **single programmable rule**, that can be re-used to audit any Salesforce setting, as long as it follows a certain logic.

## Example Configuration

The settings policy does not have a fixed set of pre-implemented rules. Instead, it implements a single programmable rule that follows the naming convention [`Enforce<SettingName>Settings`](EnforceSettings). The rule accepts an arbitrary `options` parameter that replicates the structure of the actual settings file.

```yaml
enabled: true
rules:
  EnforceSecuritySettings:
    enabled: true
    options:
      canUsersGrantLoginAccess: false
      enableAdminLoginAsAnyUser: false
      enableCoepHeader: true
      enableCoopHeader: true
      sessionSettings:
        lockSessionsToIp: true
  EnforceUserInterfaceSettings:
    enabled: true
    options:
      enableSldsV2: true
  EnforceUserManagementSettings:
    enabled: true
    options:
      enableNewProfileUI: true
      userAccessPoliciesEnabled: true
      enhancedPermSetList: true
  EnforceConnectedAppSettings:
    enabled: true
```

The rule has the same logic that you would use, when you build your `scratch-org-definition.json`: It accepts any valid [`Setting`](https://developer.salesforce.com/docs/atlas.en-us.258.0.api_meta.meta/api_meta/meta_settings.htm) name.