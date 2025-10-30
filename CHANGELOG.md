# Changelog

All notable changes to this project will be documented in this file.

This project adheres to Semantic Versioning.

## [1.0.0] - 2025-10-30 # is the release version using Semantic Versioning (major.minor.patch)

### Added

- Initial release of `terraform-aws-s3-bucket` module.
- S3 bucket with:
  - Default encryption (SSE-S3 / AES256)
  - Server access logging to a provided logs bucket
  - Public Access Block (all four settings enabled)
  - Optional versioning (disabled by default)
  - HTTPS-only access bucket policy (deny non-TLS)
  - Optional ownership controls (BucketOwnerPreferred)
  - Tagging support across resources
- Outputs: `bucket_id`, `bucket_arn`, `bucket_domain_name`.
