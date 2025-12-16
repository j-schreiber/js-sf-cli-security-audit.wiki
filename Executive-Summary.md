
This page gives you an overview of the problems that companies typically face when they want to secure („harden“) their Salesforce orgs. 

It is written for business-oriented roles who want to understand WHAT problems the security auditor solves and WHY they should choose this tool above others. If you are in a technical role and are interested in HOW the solution works, the [[Core Concepts]] has you covered. 

# What is the Security Auditor?

- The security auditor is a command line-based tool to automate security audits of Salesforce core clouds. A security audit is an evaluation, if your Org follows a given set of _policies_.
- It solves the gap between Salesforce's "configure everything on prod, no processes needed" philosophy and the compliance needs from enterprises: The auditor checks the actual configuration of the org, regardless of how it was set or deployed.
- You compose an audit config by selecting and configuring the rules you want to run in "policies". These are are portable, human-readable text files that tell the engine precisely how to audit your org.
- The audit results are reported directly to the terminal and written to a JSON file. The JSON can be processed, for example to create a comment on a pull request or send an email.
- The auditor is open source and builds on existing infrastructure: It is a plugin for the standard CLI (`sf`) and is designed to work with `git`. You can automate audits using tooling you already have, such as GitHub Actions.

# The Main Challenges of Securing Your Org

Most companies need to solve three main challenges, when it comes to securing Salesforce Orgs.

- **Understand the status quo**: If an org is configured correctly and follows certain policies (best practices or custom)
- **Educate and enable their team** how to fix configuration, so the org complies with the enforced policies. 
- **Automate monitoring and compliance reporting**, so it requires zero manual effort and ensures consistency. 

Most enterprises need to go deeper, though: The policies that are enforced need to be highly customizable and fit to the companies actual needs. Some may even want to implement their own rules. Audits need to be accessible and transparent. Changes to policies need to be documented, approved and distributed.

The security auditor addresses all these challenges in a novel way: An audit is powered by an „executable config“, which is read from local files (more on that later). This enables a team to use common development practices and workflows to customize and distribute policies, and automate audits.

No new tooling or infrastructure needed. Just the one that your company already owns and that they use on a daily basis. 

# Who is this for?

This tool is written for expert users who want to get their hands dirty. Setup should be done by (or assisted by) someone who understands development best practices and the org that is audited (You need a terminal, a code editors like VS Code, version control like git, the Salesforce CLI bundle „sf“). To configure the policies, both an understanding of the org and a deep understanding of the built-in rules is required.

After initial setup is completed (and optimally the audit is automated) only very little maintenance is required (such as when new permission sets need to be classified). Auditing an org can be as simple as copy/pasting a command in the terminal or opening a „pull request“ in GitHub.

# Solving for The Main Challenges

The security auditor uses a few simple yet powerful designs to address these challenges: Use existing infrastructure and tooling and integrate with established workflows. Extendability, customizability, and automation first. UI and visualizations second.

## Audits From „Executable Config“

One fundamental design of the security auditor that distinguishes it from all other security tools you will find out there is the concept of an „portable executable audit config“.

This is a fancy term for saying that all configuration (permission classifications, profiles and user categorization, the enabled rules and policies and their run-time options) is stored in human- and machine-readable config files. These files can be put under version control  and maintained on a code hoster (GitHub, GitLab, etc.).

This makes an audit config portable by design: You initialize an audit with the configuration that fits your needs and share the git repository URL.

## Automation and Compliance First

The same design enables composable automation. What does that mean? Another fancy term for saying you can use simple bash scripting or fully-fledged CI pipelines to schedule automated audits and send reports to specific audiences.

Additionally, you can use your code hoster‘s access control features to control who can read or modify your policies and execute audits. 

If you need help with an enterprise rollout or integration in your CI stack, please reach out to me or the team from [flxbl](https://flxbl.io/). I partnered with them to aid enterprise customers with onboarding and initial setup. They bring the expertise and have the capacities you need to support you end-to-end.

## Configurability and Modularity

An audit consists of one or more policies. Each policy consists of a set of rules, sometimes with additional classifications. Even though we initialize an audit with all policies and rules enabled, you can always choose to pick only the ones that are relevant for you. Here's a simplified view on the components that compose a config.

<img width="857" height="541" alt="Security Auditor Config Architecture excalidraw" src="https://github.com/user-attachments/assets/da2b6a9b-d712-4320-80d6-a80500af1a94" />

As best practices evolve and implementation progresses, we will add more policies and more rules. Not all of them will be relevant for everyone. A small startup probably does not want to enforce IP ranges on all profiles with session restrictions enabled. It is up to you to make an informed decision if a rule or an entire policy is relevant for you.

Every policy and every rule within a policy can be individually enabled or disabled. Additionally, some policies and rules support runtime options to further fine-tune their behavior.

## Educating and Empowering Teams

An audit is worthless, if the team that owns the org does not understand its results. It is important to acknowledge, that UI-based tools will beat an CLI most of the time when it comes to accessibility and explaining rules and violations.

That being said, we do our best to document logic and intent of each rule and all possible violations it creates, together with the options you have to fix them. Most rules and policies should be intuitive for a Salesforce admin who knows their way around. The true value comes from the 360 degree view onto the org with a single audit that tells you within minutes where your org has problems.

If you find the provided documentation insufficient or misleading, please reach out to me or the team from [flxbl](https://flxbl.io/) and we will do our best to improve it.

# Audit Features

All this out of the way - let’s take a look at policies you can compose and what you can actually audit. 

## Users

The users module analyses your orgs users and how they login. It contains rules to ensure that „standard users“ don’t end up with admin permissions, that integration users use modern login flows, and that inactive users are disabled. 

Make sure to check the full documentation of the [[Users and Logins Module]] to learn about all available rules and how they work.

## Permission Sets and Profiles

These two modules have shared rules that are available in both, and individual rules that only apply for one entity. One of the shared rules ensures that an „admin“ profile does not have „developer“-level permissions). An example of a specific rule is „login ranges“ for certain profiles.

Make sure to check the full documentation of [both modules](Profile-and-Permission-Set-Module) to learn about all available rules and how they work.

## Connected Apps

This module analyses the connected apps that are installed on your org, the ones that are owned by your org, and those that are used by your users.

It contains rules to ensure that all apps are installed, and that all apps are configured to only allow pre-authorized users (as opposed to allow self-authorization). 

Make sure to check the [full documentation](Connected-Apps-Module) to learn about all available rules and how they work.

## Settings

This module analyses all settings on your org. It is a simple "compare the actual value vs. an expected value", and works with every Salesforce setting.

Read the full documentation of the [[Settings Module]] to learn more.