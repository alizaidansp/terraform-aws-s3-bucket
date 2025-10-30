# terraform-aws-s3-bucket (v1)

Reusable S3 bucket module with SSE-S3, access logging, public access block,
optional versioning, HTTPS-only policy, and ownership controls.

Inputs: bucket_name, enable_versioning, logging_bucket_name, logging_prefix,
enable_ownership_controls, tags.

Outputs: bucket_id, bucket_arn, bucket_domain_name.

Before you can use contribute to module, you need to install the following tools:

pre-commit (PyPI)

pip install pre-commit,

pre-commit install --hook-type pre-commit --hook-type commit-msg
