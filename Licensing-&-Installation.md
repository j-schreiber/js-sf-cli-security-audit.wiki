In the spirit of "Security through transparency", the project will be open source. It is published as a standalone plugin you install in your SF CLI. No need to authenticate an external service with your Salesforce Org. The plugin only has access to your already authenticated orgs.

There will be a "Community Edition" that is OS and free to use and an Enterprise License that is mainly focused on support.

## Installation

Checkout repo and link locally 

```bash
sf plugins link .
```

Install from published NPM (requires to confirm installation)

```bash
sf plugins install @j-schreiber/js-sf-cli-security-audit
```