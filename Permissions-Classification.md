The classification of user permissions and custom permissions is the baseline for the [[Profile and Permission Set Module]] and the [[User Permissions Module]]. It defines the risk-classification of every `userPermission` and `customPermission` in your org. Based on the classification, the other modules evaluate if the permission is allowed in the assigned preset or role.

## Customizability

A minimal single permission entry looks like this:

```yaml
UserPermissionName:
  classification: Blocked | Critical | High | Medium | Low
```

Customize the `classification` as you see fit to change, how a permission is treated. You can optionally add `label` and `reason`, for more transparency.

```yaml
UserPermissionName:
  label: User Permission Label
  classification: Blocked | Critical | High | Medium | Low
  reason: An optional explanation why this permission is classified this way
```

### Classifications

The following classifications are available for use. Their description is more of a guideline and not a hard truth. If you personally feel that a certain permission should be classified as `Critical`, even though it does not technically allow to modify the application, this is fine.

| Level        | Description                                                               |
| ------------ | ------------------------------------------------------------------------- |
| **Blocked**  | Irrespective of what the permission allows. Forbids usage for anyone.     |
| **Critical** | Allow to inspect and modify customizings (deploy, install, etc)           |
| **High**     | Admin privileges: Manage users, roles, assign permissions, bypass sharing |
| **Medium**   | Power users. Still privileged, but within business boundaries             |
| **Low**      | Low-risk, cannot break stuff, usually needed for day-to-day work          |
| **Unknown**  | Not categorized. Will be ignored for analysis                             |

The presets you will later assign to permission sets and profiles define the set of allowed permissions in the profile / perm set (e.g. "Admin" only allows High, Medium and Low permissions). By changing the classification of a permission, you can modify if this permission is allowed or permitted in a certain profile / permset.

**Blocked** permissions are forbidden in all presets. Every profile or permission set that grants a blocked permission will create a violation.

## Example Configuration

Here is an excerpt of an example `userPermissions.yml` with default classifcations and reasons.

```yaml
CustomizeApplication:
  label: Customize Application
  classification: Critical
  reason: Allows to modify all parts of the app, including security settings.
ViewSetup:
  label: View Setup and Configuration
  classification: Critical
  reason: >-
    Allows to browse setup and view sensitive configurations. This should be
    restricted to Admins.
AuthorApex:
  label: Author Apex
  classification: Critical
  reason: >-
    Apex can perform harmful actions, and deployed Apex can run in system
    mode.
ManageAuthProviders:
  label: Manage Auth. Providers
  classification: Critical
  reason: Enables the user to set up external identity provider for SSO.
ModifyAllData:
  label: Modify All Data
  classification: High
  reason: Bypass all sharing, making all sharing architecture obsolete.
ViewAllData:
  label: View All Data
  classification: High
  reason: Bypass all sharing, making all sharing architecture obsolete.
ApiEnabled:
  label: API Enabled
  classification: High
  reason: >-
    Api access allows to perform a vast amount of actions and should be
    restricted to integrations, admins, and developers.
ManageTwoFactor:
  label: Manage MFA in API
  classification: High
  reason: Set up and reset the connected MFA for a user.
EmailSingle:
  label: Send Email
  classification: Unknown
```

Similar to user permissions, this is how a `customPermissions.yml` could look like

```yaml
My_Custom_Permission_1:
  label: My Custom Permission 1
  classification: High
  reason: Allows users to enter power-user territory and config stuff
My_Custom_Permission_2:
  label: My Custom Permission 2
  classification: Low
  reason: Just very basic access to custom config. Not critical.
```