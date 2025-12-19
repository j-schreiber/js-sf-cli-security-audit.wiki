Follow these steps for a quick setup with default options. You will get a feeling how the `org init` and `org run` commands behave and how to customize your audit config. We recommend to read [[Core Concepts]] to get a deeper understanding later.

> No commands ever modify your org. The auditor only retrieves metadata and executes queries.
> All processing is done locally.

## Preparations

We recommend to initialise a fresh git repository in an empty directory to store all audit configs files and reports. Running the audit from a non-empty repository is possible, but intended for more advanced users.

```
mkdir ~/Documents/jsc-security-audit
cd ~/Documents/jsc-security-audit
git init
```

Then, open the directory with the code editor of your choice

```bash
code .
```

Optionally, initialise a `.gitignore`

```txt
# tmp dirs
.jsc

# reports
report_*.json
```

## Install the Plugin

Open the terminal and install the plugin. Because this is not an official plugin from Salesforce, you have to confirm that you install an unsigned plugin.

```bash
sf plugins install @j-schreiber/sf-cli-security-audit
```

## Init a fresh Audit Run

This command will query your org and initialise policies and classifications at the target location. It queries your org for available profiles and permission sets and analyses the settings to initialise each config.

```bash
sf org audit init -o My_Prod_Alias -d prod
```

You should see a result similar to this. 

<img width="662" height="99" alt="image" src="https://github.com/user-attachments/assets/52be0f8f-8471-4d81-8744-99e83f5a4f88" />

## Classify Policy Entities

Before you can run the audit, classify at least one permission set and profile from the created policy (otherwise, all entities in these policies are skipped). You can read more about the available presets [here](https://github.com/j-schreiber/js-sf-cli-security-audit/wiki/Profile-and-Permission-Set-Module).

```yaml
profiles:
  System Administrator:
    preset: Admin
  Standard User:
    preset: Standard User
  My Custom Profile:
    preset: Power User
```

If your org has custom permissions, head to the `customPermissions.yml` and classify those as well. Read [[Permissions Classification]] about available risk levels.

## Execute the Audit Run

:rocket: Now its time to audit your org. We'll use the config that you just created.

```bash
sf org audit run -o My_Prod_Alias -d prod
```

🕥 Based on the number of policies that are executed, entities in each policy, and some other factors we don't control, this can take up to 5 minutes (but usually finishes in less than 10 seconds).

<img width="642" height="320" alt="image" src="https://github.com/user-attachments/assets/6cb3aefe-cdce-4e92-babc-d9019b7ed7ff" />

To understand the results and understand your next actions (based on all violations), head over to [[Rules Overview]].