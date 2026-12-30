# PLAINSHELF Cloud Development Environment

**Status:** Configuration prepared; Codespaces creation and CLI installation have not yet been executed or verified.

## Why this setup

The founder is working from an iPhone, so development should run in a browser-based cloud workspace rather than depend on a local computer. GitHub Codespaces can provide a Node.js development container. This repository configuration selects Node.js 22 and installs the Shopify CLI when the Codespace is created.

Official references:
- Shopify app scaffold: https://shopify.dev/docs/apps/build/scaffold-app
- Shopify React Router template: https://github.com/Shopify/shopify-app-template-react-router
- GitHub Codespaces: https://docs.github.com/en/codespaces

## Cost and account safeguards

Before creating a Codespace:

1. Review the displayed billing owner, included usage, machine type, and estimated cost.
2. Use the smallest suitable machine (2 cores) if it is included in the available allowance.
3. Do not add a payment method, enable paid usage, or accept a charge.
4. If the billing owner or cost is unclear, stop and ask for adult account-owner review.
5. Stop the Codespace when finished; do not leave it running.

This repository configuration does not itself create a Codespace, enable billing, or deploy anything.

## Create the app scaffold

After a Codespace has been safely created and the container setup has completed, open its terminal at the repository root and run:

```bash
shopify app init --template=https://github.com/Shopify/shopify-app-template-react-router
```

Follow Shopify CLI's prompts to name the app `plainshelf-store-guardian` and create the project in its own subdirectory. Do not paste passwords, API secrets, access tokens, or recovery codes into chat or commit them to Git.

The CLI may require a Shopify developer account and a development store. Complete account creation, identity, or terms-of-service steps only with the account owner's appropriate permission and oversight. Do not use a real merchant's production store for initial testing.

## First verification

Inside the generated app directory:

```bash
npm install
npm run build
```

Run these only if the scaffold has not already installed dependencies and the generated package scripts include `build`. Record the actual output. A successful build does not prove Shopify authentication or storefront journey testing works.

For Shopify's interactive development preview, the CLI may require account authentication, a linked app, and a development store:

```bash
shopify app dev
```

Do not proceed with any paid service or public deployment. The first target is a working development preview only.

## Current known limitations

- Codespaces has not yet been created.
- The Shopify CLI has not yet been installed or run in a live environment.
- No Shopify app scaffold exists yet.
- No app build or automated test has been executed.
- Hosting, production database, scheduling, and paid services remain undecided.
