# Atomic Azure CLI Command Models

## Description

This repository is used to perserve the atomic Azure CLI command models created by [aaz-dev-tools](https://github.com/Azure/aaz-dev-tools).

## Maintained command-model overrides

For API version `2026-09-01-preview`, `afd profile create` deliberately supplements the
Swagger contract with the optional `--environment-type NonProduction` input at
`properties.extendedProperties.environmentType`. Swagger marks the containing
`extendedProperties` dictionary read-only, but the RP accepts this specific value
when creating an AFD profile in a preview-enabled subscription.

Preserve this AAZ-only override when re-importing Swagger or regenerating commands.
Do not expose the dictionary as an arbitrary writable argument, add this input to
update commands, or apply it to Classic CDN. Response models remain read-only.

### Azure DocumentDB MongoCluster

For `2026-10-15-preview`, retain the shipped `documentdb mongocluster` CLI
customizations when editing or regenerating these models. Older AAZ versions are
not the complete compatibility baseline.

Root `update` uses GET, instance/generic update, and PATCH with the
`MongoClusterUpdate` writable schema. Identity assign/remove retain GET and PUT.
Compose fresh GET/PATCH operations with the canonical
`generate_generic_update_command` API, naming the PATCH argument root `resource`
before generating arguments. Do not rely on the automatic resource-reload
`GenericOnly` classification: it recognizes instance updates but would reconstruct
PUT instead of preserving this mixed transport arrangement.

Render CLI previews from disposable model copies: preview rendering can mutate
identity schema properties. Compare the serialized operation schemas before
exporting, not only before rendering the preview.

Preserve the six required create inputs (administrator user/password, compute tier,
high availability, shard count, and storage size), password aliases and prompt,
free-form preview-feature strings, replica-list `--source-cluster`, and promotion
and identity-remove confirmations. Identity commands expose user-assigned flags
only while retaining complete identity read/write models and their help examples.
Keep the existing Entra argument paths and public `microsoft-entra-user` group.
CLI integration must separately retain its `entra_user` package compatibility and
custom restore, replica-create, and promotion behavior; these models do not replace
those wrappers.

October command classification remains Stable. Only the optional, defaultless
create/update `--service-managed-failover-mode` argument is Preview. Preserve its
extensible string contract and response/identity round trips without exposing it
as an identity, restore, or replica-create input.
