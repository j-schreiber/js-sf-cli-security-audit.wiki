This module defines Profile and Permission Set policies and depends on User Permission and Custom Permission classifications to audit the actual permissions that are granted with existing profiles and permission sets.

## Rules

...

## Configuration

The configuration revolves around presets. You can choose from four available presets to define, which permissions are allowed in a certain permission set or profile. If an higher permission is found (e.g. "Critical" permission in an "Power User" permission set), an violation is created.

| Name          | Definition                                  |
| ------------- | ------------------------------------------- |
| Developer     | All permissions (Critical and lower)        |
| Admin         | Allows "High" permissions and lower.        |
| Power User    | Allows "Medium" permissions and lower.      |
| Standard User | Only allows "Low" permissions.              |

Read more about how [standard and custom permissions are classified](https://github.com/j-schreiber/js-sf-cli-security-audit/wiki/Standard-and-Custom-Permissions-Classification).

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
    preset: Standard
  My Standard User Profile:
    preset: Standard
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
    preset: Standard
  My_Custom_PermSet_2:
    preset: Standard
  My_Advanced_Custom_PermSet_3:
    preset: Admin
rules:
  NoUnallowedPermsInProfileOrPermSet:
    enabled: true
```