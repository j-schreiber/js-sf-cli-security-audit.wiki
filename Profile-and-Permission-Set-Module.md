This module defines Profile and Permission Set policies and depends on User Permission and Custom Permission classifications to audit the actual permissions that are granted with existing profiles and permission sets.

## Presets

The configuration revolves around presets. You can choose from four available presets to define, how rules evaluate the profile.

| Name          | Definition                                  |
| ------------- | ------------------------------------------- |
| Developer     | All permissions (Critical and lower)        |
| Admin         | Allows "High" permissions and lower.        |
| Power User    | Allows "Medium" permissions and lower.      |
| Standard User | Only allows "Low" permissions.              |

Read more about how [standard and custom permissions are classified](https://github.com/j-schreiber/js-sf-cli-security-audit/wiki/Permissions-Classification).

## Rules

Some rules only apply to profiles, others apply to both sub modules.

### `NoUnallowedPermsInProfileOrPermSet`

Rule applies to Profiles and Permission Sets. Enforces the allowed permissions: If an higher permission is found (e.g. "Critical" permission in an "Power User" permission set), an violation is created.

### `SingleAdminProfile`

Rule applies to Profiles. Checks all active users and compares their profiles against the configuration. Creates a violation, if more than one profile classified as "Admin" is in use.

## Example Configurations

See example configurations for profiles and permission sets. These files are automatically generated based on profiles & permission sets on your org, when you initialise a new audit.

### Profiles

```yaml
enabled: true
profiles:
  Admin:
    preset: Admin
    enforceIpRanges: true
  My Custom Admin:
    preset: Admin
    enforceIpRanges: true
  Standard:
    preset: Standard User
  My Standard User Profile:
    preset: Standard User
  Minimum Access - API Only:
    preset: Integration
    enforceIpRanges: true
rules:
  SingleAdminProfile:
    enabled: true
  NoDevelopersOnProduction:
    enabled: true
  NoUnusedCustomProfiles:
    enabled: true
  NoStandardProfilesOnActiveUsers:
    enabled: true
  NoUnallowedPermsInProfileOrPermSet:
    enabled: true
```

### Permission Sets

```yaml
enabled: true
permissionSets:
  My_Custom_PermSet_1:
    preset: Standard User
  My_Custom_PermSet_2:
    preset: Power User
  My_Advanced_Custom_PermSet_3:
    preset: Admin
rules:
  NoUnallowedPermsInProfileOrPermSet:
    enabled: true
```