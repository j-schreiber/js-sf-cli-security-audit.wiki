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
│   │   ├── users.yml
```

## Folder Structure

The top level folder (`my-org-config` in the example above) is the root directory of the entire configuration. Think about one folder per Org Hierarchy (Prod with all relevant sandboxes).

### Classification

This folder contains helper files that that categorize certain low-level elements. These categorizations are fundamental to policies, but are not "executed" themselves.

### Policies

This folder contains the policies that are executed. Each file represents one module and can be enabled or disabled (by setting the flag or deleting the policy file).