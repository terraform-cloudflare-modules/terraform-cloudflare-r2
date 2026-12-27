# Upgrading `terraform-cloudflare-r2`

This module requires Terraform or OpenTofu `>= 1.8` and `cloudflare/cloudflare >= 5.28.0, < 6.0.0`.

## Before you upgrade

1. Back up the state of the root configuration that calls the module.
2. Commit its `.terraform.lock.hcl`. A child module's lock file does not constrain the root.
3. Change the module version in the root configuration.
4. Run `terraform init -upgrade` or `tofu init -upgrade`.
5. Run `terraform plan` or `tofu plan`. Review the plan and the lock file changes before applying anything.

Check property names against the [documented inputs](../README.md#inputs). Terraform can silently discard
unknown properties when converting a value to an object.

Keep the bucket, domain and notification keys stable to preserve resource addresses.

No release has required a migration so far. The upgrade and adoption steps have not been tested in a live Cloudflare account.

## Taking over existing resources

Use the installed provider's resource-specific import support; some R2 settings do not support
import. Do not assume a bucket import adopts CORS, lifecycle, locks, domains, notifications or
catalog settings. Configure the actual settings first and review the resulting plan.

### Import a bucket

For a bucket outside state, match its name, account and jurisdiction. With Cloudflare 5.28.0, import
`module.storage.cloudflare_r2_bucket.this["assets"]` using `<account_id>/<bucket_name>/<jurisdiction>`.
Import an existing catalog separately at `module.storage.cloudflare_r2_data_catalog.this["assets"]`
using `<account_id>/<bucket_name>`. This provider version has no import for CORS, lifecycle or lock rules,
managed or custom domains, event notifications or Sippy. Check the plan for unexpected rule changes or deletions.

### Move resources already in state

For an equivalent bucket resource in the same state, add a move in the calling root.

```hcl
moved {
  from = cloudflare_r2_bucket.assets
  to   = module.storage.cloudflare_r2_bucket.this["assets"]
}
```

Nested domain and notification addresses use JSON-encoded pairs. A custom domain key
`public` in bucket `assets` is stored under `["assets","public"]`, including the brackets and
quotes in the key. Use the exact address shown by the plan when moving/importing resources.

Removing optional settings or disabling creation can destroy resources. Move ownership first.
Empty a bucket before deleting it. Review retention rules and catalog data
before destructive changes.
