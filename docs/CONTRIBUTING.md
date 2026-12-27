# Terraform Cloudflare Modules - `terraform-cloudflare-r2` Repository Contributing Guidelines

## Repository layout

The root manages buckets and their settings. The public submodule in `modules/sippy/` manages migrations.
Put runnable configurations in `examples/` and native tests in each module's `tests/`. Maintainer guidance lives in `docs/`
and CI, ownership and tool configuration live in `.github/`.

## Development checks

Install Terraform, OpenTofu, Bun, pre-commit, terraform-docs, and TFLint, then run
`pre-commit install` and `pre-commit run --all-files`. Stage any hook edits and repeat until two consecutive runs pass.
The hooks format Terraform, regenerate root and submodule documentation, validate configurations,
and check workflows, spelling, Markdown, and secrets. Shared configuration lives in `.github/linters/`.

CI covers Terraform 1.8.5/1.16.6 and OpenTofu 1.11.14/1.13.1.
These versions test module compatibility. Providers may use a different test matrix.
OpenTofu 1.8.8 can crash when mocking null nested attributes. CI verifies the installed engine version.
CI discovers directories from tracked files. Stage new files before checking discovery.

Run `terraform init -backend=false`, `terraform validate` and `terraform test` from the root and `modules/sippy/`.
Repeat with `tofu` in place of `terraform`. Initialize and validate each example and both
`tests/fixtures/unknown/` configurations separately to check computed inputs.
Use `tests/*.tftest.hcl` for native test cases. Follow the [Terraform testing tutorial][testing_tutorial].
Mock the `cloudflare` provider so tests run without cloud credentials or live infrastructure.
The provider executable needs a working local plugin socket.
Assert observable behavior and compatibility guarantees instead of repeating implementation details.

### Generated documentation

Regenerate the [root report](SCHEMA.md) and [Sippy report](../modules/sippy/docs/SCHEMA.md)
when providers or module interfaces change.
Use the engine and provider versions recorded in each report's provenance.
Run these commands from the repository root after initialization.

```sh
terraform-docs -c .github/linters/.terraform-docs.yml .
terraform-docs -c .github/linters/.terraform-docs.yml modules/sippy
formr schema . -o docs/SCHEMA.md
formr check . --report docs/SCHEMA.md
formr schema modules/sippy -o modules/sippy/docs/SCHEMA.md
formr check modules/sippy --report modules/sippy/docs/SCHEMA.md
```

Formr's default policy checks for a complete inventory and unresolved analysis. Strict interface checks and
exception annotations are still unavailable. Review mappings and defaults yourself. A passing check cannot
tell you whether an omission is intentional. Document ownership and omissions in [ARCHITECTURE.md](ARCHITECTURE.md).

Keep provider configuration in the calling root. Let the provider assign resource IDs and other computed attributes.

Formr controls report layout. CI and pre-commit exclude the reports from Markdown lint.
To reuse a `terraform providers schema -json` snapshot without starting the provider, append
`--schema-file secrets/schema.json` to the Formr commands. Keep snapshots and credentials in the
ignored `secrets/` directory. Formr warns when engine or provider versions are missing.

Capture engine and provider versions when regenerating the root and Sippy reports.

## Live acceptance

In a dedicated account, create an R2 bucket and verify a second no-change plan. Test jurisdiction
routing, rule updates and clearing with empty lists, both public access paths, event delivery to
queues, Sippy enable/update/disable, and catalog activation/deactivation. Verify rule removal and
resource destruction semantics with the installed provider before adopting existing configuration.
Mock tests cannot establish API entitlements, credential validity, event delivery or deletion behavior.

## Documentation style

Use a plain Markdown title, a short purpose statement, Usage, Examples, and module-specific
configuration/lifecycle notes, followed by generated reference tables and Contributing, Authors,
and License. Avoid images, badges, HTML headers, and generated HTML anchors in READMEs.

Usage must be a small, complete module configuration that differs from the basic example. Declare
required inputs and referenced resources; do not use ellipses or undefined references. Avoid routine
provider setup tutorials. Explain provider configuration only when a non-obvious provider or unusual
connection settings are essential. Keep provider blocks in example `versions.tf` files.

Describe use cases instead of recipes for unrelated applications. The full example must show every
input and nested field, with alternatives and prerequisites explained. Use separate configurations
where settings are mutually exclusive or installation stages require separate plans. Keep examples
runnable; do not combine incompatible settings just to list them.

## Continuous integration and releases

Testing and Super-Linter run independently on pushes and pull requests targeting `main` or `next`.
Both also support manual dispatch. Testing runs the full pre-commit gate and TFLint before the engine matrix.
After its own checks pass on a push, it dispatches the standalone Release workflow with the tested SHA.
Super-Linter does not gate that dispatch. Release rejects a tested SHA if the branch has advanced.

All workflows default to zero token permissions; jobs receive only the permissions they need.
Actions are pinned to commit SHAs. Renovate configuration is in `.github/renovate.json`.
Releases use the repository's `GITHUB_TOKEN`; no personal access token is required.
Manual Release runs may omit the SHA to release the selected branch head; use a tested SHA when possible.

semantic-release uses `.releaserc` and conventional commits to publish release notes, tags,
and the changelog. Configure repository rules to allow its authorized release writes.
The selected branch must contain a version tag. Include tests for changes to module behavior.

Document changes to engine and provider requirements, inputs, defaults, outputs, map keys and resource
addresses in the [upgrade guide][upgrading]. Explain replacements and provide `moved` blocks or explicit
migration steps when addresses change. Keep resource names and keys stable where possible.

## ℹ️ Commit Message Format

Follow [Conventional Commits][conventional_commits]. Start the body with objective bullet points and wrap every line at 72 columns.

```text
<type>(<scope>): <summary>

- <objective change>
- <objective change>

<one objective paragraph: why the change was needed>

Fixes #<issue>
BREAKING CHANGE: <what breaks and how to migrate>
```

### Header

The scope is optional. Use a lowercase type and an imperative, lowercase summary with no trailing period.

| Type       | Use                                  |
| ---------- | ------------------------------------ |
| `feat`     | A new feature                        |
| `fix`      | A bug fix                            |
| `docs`     | Documentation only                   |
| `refactor` | A change that neither fixes nor adds |
| `test`     | Tests only                           |
| `build`    | The build system or dependencies     |
| `ci`       | The CI configuration                 |
| `chore`    | Anything else that does not release  |

A `feat` commit releases a minor version and a `fix` commit releases a patch. Breaking changes release a major version.
Split mixed work into separate commits.

### Scopes

| Scope                  | Covers                                                 |
| ---------------------- | ------------------------------------------------------ |
| `modules`, `module/*`  | Root module, shared interfaces or a named child module |
| `example`, `example/*` | Examples or one named example                          |
| `tests`, `tests/*`     | Test suite or one subject                              |
| `actions`              | Workflows, hooks and dependency updates                |
| `docs`                 | Repository documentation                               |

### Body

A body is required for every type except `docs`. Use at least 20 characters. The bullets state what changed and the closing
paragraph states why. Neither narrates how the change was found.

### Footer

Footers hold only `Fixes #<issue>` and `Closes #<issue>` references and `BREAKING CHANGE: <what breaks and how to migrate>`.

### Reverts

Use `revert:` followed by the original header. Include `This reverts commit <SHA>` and explain the reason in the body.

<!-- INTERNAL REFERENCES -->

<!-- File references -->

[upgrading]: UPGRADING.md

<!-- Third-party -->

[testing_tutorial]: https://developer.hashicorp.com/terraform/tutorials/configuration-language/test
[conventional_commits]: https://www.conventionalcommits.org/en/v1.0.0/
