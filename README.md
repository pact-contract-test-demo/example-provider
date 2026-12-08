# Example Provider

An Express API (products) that verifies the contracts (pacts) of its consumers, here [example-consumer](https://github.com/pact-contract-test-demo/example-consumer), against its real implementation and publishes the results to the Pact Broker.

**Start with the [pact-broker](https://github.com/pact-contract-test-demo/pact-broker) repository:** it explains the overall concept, the CI flows and has step-by-step commands for a local and a remote Pact Broker.

Originally based on [pactflow/example-provider](https://github.com/pactflow/example-provider), adapted to a self-hosted Pact Broker.

## Pact verifications

When using Pact in a CI/CD pipeline, there are two reasons for a pact verification task to take place:

* When the provider changes (to make sure it does not break any existing consumer expectations)
* When a pact changes (to see if the provider is compatible with the new expectations)

When the provider changes, the pact verification task runs as part the provider's normal build pipeline, generally after the unit tests, and before any deployment takes place. This pact verification task is configured to dynamically fetch all the relevant pacts for the specified provider from the Pact Broker, verify them, and publish the results back to the Pact Broker.

To ensure that a verification is also run whenever a pact changes, we create a webhook in the Pact Broker that triggers a provider build, and passes in the URL of the changed pact, to verify it against the head and deployed/released versions of the provider. Ideally, this would be a completely separate build from your normal provider pipeline, and it should just verify the changed pact.

## Features

* In [.github/workflows/build.yml](.github/workflows/build.yml)
  * The Pact Broker URL and credentials (`PACT_BROKER_BASE_URL`, `PACT_BROKER_USERNAME`, `PACT_BROKER_PASSWORD`) are set from GitHub secrets. CI uses read/write credentials because it publishes verification results; for local development read-only credentials are enough.

* In [.github/workflows/contract_requiring_verification_published.yml](.github/workflows/contract_requiring_verification_published.yml)
  * Triggered by the Pact Broker webhook when a consumer publishes a pact with changed content. It receives the URL of the changed pact plus the provider commit sha and branch, checks out that sha and verifies only that pact. See [here](https://docs.pact.io/pact_broker/webhooks#the-contract-requiring-verification-published-event) for details on the `contract_requiring_verification_published` event.
  * How to create the webhook in the Pact Broker: see [pact-broker/README-remote.md](https://github.com/pact-contract-test-demo/pact-broker/blob/main/README-remote.md).

* In the [Makefile](Makefile):
  * The target `ci` runs when the provider has pushed a new commit:
    * Run the isolated tests (including the pact verification tests, which publish the verification results)
    * Check if we are safe to deploy using `can-i-deploy` (do we have a successfully verified pact with the consumer version currently deployed in the target environment)
    * If we are on `main`: deploy (just pretend) and record the deployment, so the Pact Broker knows which provider version is in production when the consumer runs `can-i-deploy`
  * The target `ci_webhook` just runs the pact verification for the pact passed in `$PACT_URL`; it is used by the webhook-triggered workflow.

* In [src/product/product.providerChange.pact.test.js](src/product/product.providerChange.pact.test.js):
  * When the `$PACT_URL` is not set (ie. the build is running because the provider changed), the provider is configured to fetch all the pacts for the 'pactflow-example-provider' provider which belong to the latest consumer versions associated with their main branch and those currently deployed to an environment. This ensures the provider is compatible with the latest changes that the consumer has made, and is also backwards compatible with the production/test versions of the consumer.
  * When the `$PACT_URL` is set (ie. the build is running because it was triggered by the ['contract requiring verification published'](https://docs.pact.io/pact_broker/webhooks#the-contract-requiring-verification-published-event) webhook, we just verify the pact at the `$PACT_URL` against the head, test and production versions of the provider.
  * Pact-JS has a very flexible verification task configuration that allows us to use the same code for both the main pipeline verifications and the webhook-triggered verifications, with dynamically set options. Depending on your pact implementation, you may need to define separate tasks for each of these concerns.
  * When the verification results are published, the provider version number is set to the git sha, and the provider version branch is the git branch name. You can read more about versioning [here](https://docs.pact.io/getting_started/versioning_in_the_pact_broker).
