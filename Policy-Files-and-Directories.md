One of the core concepts of the CLI is [[Policies as Source]]. See the linked page to read more about this concept.

## Folder Structure

The `audit run` command takes a directory input and runs all policies in this directory. The actual policies are located in `policies` subdirectory. The audit only executes modules that are present in the directory.

```bash
├── my-org-config                   # root directory for your audit run
│   ├── classification              # core configs that are required by your policies
│   │   ├── userPermissions.yml
│   │   ├── customPermissions.yml
│   │   ├── sandboxes.yml
│   ├── policies                    # the individual policies that will be run
│   │   ├── users.yml
│   │   ├── profiles.yml
│   │   ├── permission-sets.yml
│   │   ├── connected-apps.yml
│   ├── allow-lists                 # exceptions that will mute certain violations
│   │   ├── users.yaml
```