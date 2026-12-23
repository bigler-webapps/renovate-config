# Renovate configuration

Shared Renovate presets for Bigler Webapps repositories.

- `default`: organisation-wide defaults.
- `auto-merge`: merges nothing any more; the name is kept because repositories extend it.
- `library`: range handling for shared libraries.

No preset merges an update by itself. Dependency updates are merged in the local weekly round after an explicit yes of the operator.

Whoever closes a Renovate PR also deletes its branch: Renovate checks the Dependency Dashboard approval only while the branch does not exist, so a left-over branch skips it.

Use `library` only in a repository that publishes a package other repositories depend on, where a declared range is a promise to consumers. It makes Renovate widen the range instead of raising its floor. Apps pin dependencies exactly and must not extend this preset.
