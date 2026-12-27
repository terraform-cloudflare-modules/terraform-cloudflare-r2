# `terraform-cloudflare-r2` Architecture

One call manages R2 buckets and their settings. Each bucket's map key identifies it in Terraform.
Domains and notifications use JSON-encoded pairs of bucket and entry keys to avoid collisions.
A separate [Sippy call](../modules/sippy/README.md) manages one migration into an existing bucket.

## Coverage

This section describes what the module owns, and the generated
[root schema report](SCHEMA.md) and [Sippy schema report](../modules/sippy/docs/SCHEMA.md) list the provider fields.

### Managed resources

| Resource                                  | Where | Purpose                                                               |
| ----------------------------------------- | ----- | --------------------------------------------------------------------- |
| `cloudflare_r2_bucket`                    | Root  | Set bucket identity, placement, jurisdiction and storage class.       |
| `cloudflare_r2_bucket_cors`               | Root  | Set cross-origin resource sharing (CORS) rules.                       |
| `cloudflare_r2_bucket_lifecycle`          | Root  | Expire objects, abort incomplete uploads and change storage classes.  |
| `cloudflare_r2_bucket_lock`               | Root  | Retain objects for a duration, until a date or indefinitely.          |
| `cloudflare_r2_managed_domain`            | Root  | Enable or disable public development access through r2.dev.           |
| `cloudflare_r2_custom_domain`             | Root  | Connect a hostname in an existing zone and configure TLS and ciphers. |
| `cloudflare_r2_bucket_event_notification` | Root  | Route bucket events to an existing queue.                             |
| `cloudflare_r2_data_catalog`              | Root  | Activate the data catalog for a bucket.                               |
| `cloudflare_r2_bucket_sippy`              | Sippy | Configure migration and credentials for both ends.                    |

### Left out

- Object uploads, downloads and multipart transfers belong to S3 clients or Workers. The provider has no R2 object resource.
- Clients sign presigned URLs with their own credentials. The module does not issue them.
- Emptying a bucket requires deleting its objects. The bucket resource has no `force_destroy` option.
- S3 ACLs, policy documents, versioning, replication and S3 Object Lock configuration are not equivalent
  R2 controls. Consult [S3 API compatibility](https://developers.cloudflare.com/r2/api/s3/api/).
- The bucket resource has no `bucket_prefix` option to generate a suffix. The module uses literal prefixes.
- Queues and their consumers belong to the Queues product. The module only owns R2 notifications.
- Worker code and R2 bindings belong to `terraform-cloudflare-workers` and consume bucket names here.
- API token issuance, cache rules, WAF and Zero Trust Access belong to their corresponding products.
- Bulk Super Slurper jobs have no dedicated provider resource. Sippy handles incremental migration only.
- The provider has no R2 resource for data access logs, local uploads or temporary credentials. The module does not run shell commands to manage them.
- Catalog activation does not manage table definitions, credential provisioning, compaction policies,
  snapshot expiration, query engines or SQL features. The catalog resource's only configurable fields
  are account and bucket name. It has no jurisdiction selector, so only default-jurisdiction buckets qualify.

## Bucket settings

Give each bucket, ruleset, public development domain, custom hostname and bucket/queue pair one owner.
All rules for a queue belong in the same notification entry for that bucket. A queue can serve several buckets.

The caller or the bucket supplies each configurable value. Outputs return complete objects,
including the read-only catalog credential status and maintenance settings. Formr marks some results as unused because it cannot trace
nested maps or Sippy's `one(...)` expression.

## Migration

Sippy has its own lifecycle so that migration credentials can be managed separately from the bucket.
Ending the migration leaves the destination and copied objects in place.

## References

- [Cloudflare provider R2 bucket schema](https://registry.terraform.io/providers/cloudflare/cloudflare/latest/docs/resources/r2_bucket)
- [R2 lifecycle schema](https://github.com/cloudflare/terraform-provider-cloudflare/blob/v5.28.0/docs/resources/r2_bucket_lifecycle.md)
- [Bucket locks](https://developers.cloudflare.com/r2/buckets/bucket-locks/)
- [Event notifications](https://developers.cloudflare.com/r2/buckets/event-notifications/)
- [Sippy](https://developers.cloudflare.com/r2/data-migration/sippy/)
