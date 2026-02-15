# jpnelson.com

Personal website for J. Phillip Nelson, hosted on S3.

## Deploying to S3

Upload the contents of the `html/` directory to the `jpnelson-com` S3 bucket using the AWS CLI:

```bash
aws s3 cp html/ s3://jpnelson-com/ --recursive
```

This copies all files from `html/` into the root of the bucket, preserving the directory structure (e.g. `html/static/css/jpnelson.min.css` becomes `s3://jpnelson-com/static/css/jpnelson.min.css`).

**Note:** This uses `cp` rather than `sync --delete`, so it only uploads/overwrites files from the `html/` directory. It will **not** delete any other files or subfolders already in the bucket.

### Prerequisites

- [AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html) installed
- AWS credentials configured (`aws configure`)

### Dry run

To preview what would be uploaded without actually uploading:

```bash
aws s3 cp html/ s3://jpnelson-com/ --recursive --dryrun
```

## Invalidating CloudFront Cache

After uploading, create a CloudFront invalidation to serve the updated files:

```bash
# Invalidate a single file
aws cloudfront create-invalidation --distribution-id E3QGP74EAZOX9V --paths "/index.html"

# Invalidate multiple specific files
aws cloudfront create-invalidation --distribution-id E3QGP74EAZOX9V --paths "/index.html" "/static/css/jpnelson.min.css"

# Invalidate everything (use sparingly — first 1,000 paths/month are free, wildcard counts as one path)
aws cloudfront create-invalidation --distribution-id E3QGP74EAZOX9V --paths "/*"
```

Paths must start with `/` and match the URI as served by CloudFront (not the local file path).

You can check the status of an invalidation with:

```bash
aws cloudfront get-invalidation --distribution-id E3QGP74EAZOX9V --id <invalidation-id>
```
