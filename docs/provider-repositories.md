# Provider repositories

The `vm-api` GitHub organization can host providers that implement the [provider contract](implementing-a-provider.md). These terms are a starting point. They will grow as more providers join.

## Proposing a provider

Open an [issue](https://github.com/vm-api/vm-api/issues) with:

- a link to the existing repository and its license;
- who will maintain it;
- which platform versions it was tested on, and how;
- which VM API fields it does not support yet.

A provider must be licensed under Apache-2.0. Move an existing repository with a GitHub transfer, so its history, tags, and redirects are kept.

## Names

| Item | Pattern | Example |
|---|---|---|
| Repository | `vm-api-provider-<platform>` | `vm-api-provider-proxmox` |
| API group | `infrastructure.<platform>.vm-api.io` | `infrastructure.proxmox.vm-api.io` |
| Kind | `<Platform>VirtualMachine` | `ProxmoxVirtualMachine` |

Kinds end in `VirtualMachine`, not `Machine` or `VM`, because Cluster API providers often run in the same cluster and already use names such as `ProxmoxMachine` and `VSphereVM`. Short names must not reuse those of the core API, Cluster API providers, or the platform's own resources. Add every provider CRD to the `vm-api` category.

## Maintainers

Each provider has its own maintainers team, `vm-api-provider-<platform>-maintainers`, with at least one maintainer. Provider maintainers review and merge changes, cut releases, handle security reports for their repository, and keep the provider working with current VM API releases. Being a provider maintainer grants no rights in VM API, and the reverse.

Contributions follow the [CNCF Code of Conduct](https://github.com/cncf/foundation/blob/main/code-of-conduct.md) and the [DCO](https://github.com/vm-api/vm-api/blob/main/CONTRIBUTING.md#developer-certificate-of-origin). Commits made before the transfer do not need a sign-off. Their author may add one with a remediation commit.

## Support

Hosting a provider does not mean the VM API maintainers support it. Each provider's README states who supports it and which VM API versions it works with.

## Inactive providers

If a provider has no active maintainer, the VM API maintainers look for a new one through a public issue. If nobody steps forward, they may archive the repository. An archived repository stays readable.
