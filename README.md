# CloudFormation Template : Route53 Alias Record

<!-- Row 1: Status - Most Important -->
[![Release](https://img.shields.io/github/v/release/subhamay-bhattacharyya-cfn/cfn-nested-aws-route53-alias-record?label=Release)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-route53-alias-record/releases)&nbsp;[![Release Workflow](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-route53-alias-record/actions/workflows/ci.yaml/badge.svg)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-route53-alias-record/actions/workflows/ci.yaml)&nbsp;[![Issues](https://img.shields.io/github/issues/subhamay-bhattacharyya-cfn/cfn-nested-aws-route53-alias-record)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-route53-alias-record/issues)&nbsp;[![Last Commit](https://img.shields.io/github/last-commit/subhamay-bhattacharyya-cfn/cfn-nested-aws-route53-alias-record)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-route53-alias-record/commits)

<!-- Row 2: Code Quality -->
[![Top Language](https://img.shields.io/badge/Languages-YAML-blue)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-route53-alias-record)&nbsp;[![Commits](https://img.shields.io/github/commit-activity/t/subhamay-bhattacharyya-cfn/cfn-nested-aws-route53-alias-record)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-route53-alias-record/commits)

<!-- Row 3: Tech Stack -->
[![CloudFormation](https://img.shields.io/badge/CloudFormation-IaC-orange?logo=amazonaws&logoColor=white)](https://aws.amazon.com/cloudformation/)&nbsp;[![Built with Claude Code](https://img.shields.io/badge/Built_with-Claude_Code-D97757?logo=anthropic&logoColor=white)](https://claude.ai/)

<!-- Row 4: Repository Info -->
[![Files](https://img.shields.io/github/directory-file-count/subhamay-bhattacharyya-cfn/cfn-nested-aws-route53-alias-record)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-route53-alias-record)&nbsp;[![Repo Size](https://img.shields.io/github/repo-size/subhamay-bhattacharyya-cfn/cfn-nested-aws-route53-alias-record)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-route53-alias-record)&nbsp;[![Release Date](https://img.shields.io/github/release-date/subhamay-bhattacharyya-cfn/cfn-nested-aws-route53-alias-record)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-route53-alias-record/releases)

<!-- Row 5: Custom Metrics -->
[![Custom Endpoint](https://img.shields.io/endpoint?url=https://gist.githubusercontent.com/bsubhamay/dd011629513b790383781460a5a9ce3f/raw/cfn-nested-aws-route53-alias-record.json)](https://gist.github.com/subhamay-bhattacharyya/dd011629513b790383781460a5a9ce3f)

---

A CloudFormation template that creates Route 53 alias records (IPv4, and optionally IPv6) for a subdomain or bare domain in an existing public hosted zone. The record can point at a CloudFront distribution, an Elastic Load Balancer, or an EC2 instance. When `CiSuffix` is set, the template also creates a CI S3 bucket and CloudFront distribution and points the record at them.

## Overview

The template is at [`cloudformation/template.yaml`](cloudformation/template.yaml). It is a standalone stack, so you can deploy it directly or reference it from a parent stack.

## Resources Created

| Resource | Created when | Purpose |
| ---------- | -------------- | --------- |
| `IPv4AliasRecord` | `AliasTargetType` is `CloudFront` or `LoadBalancer`, or CI build | A alias record to the target |
| `IPv6AliasRecord` | `CreateIPv6Record` is `true` and the target is not `Ec2` | AAAA alias record to the same target |
| `Ec2IPv4Record` | `AliasTargetType` is `Ec2` (and not a CI build) | Plain A record to `Ec2PublicIp` |
| `CiBucket` | `CiSuffix` is set | Private S3 bucket for CI content. Versioned, KMS-encrypted, public access blocked |
| `CiOriginAccessControl` | `CiSuffix` is set | Lets CloudFront sign requests to the private bucket (SigV4) |
| `CiDistribution` | `CiSuffix` is set | CloudFront distribution serving the CI bucket over HTTPS |
| `CiBucketPolicy` | `CiSuffix` is set | Allows only `CiDistribution` to read objects from the bucket |

## Parameters

| Parameter | Type | Default | Description |
| ----------- | ------ | --------- | ------------- |
| `HostedZoneId` | String | `Z04971833SSSXE4CFQ3M` | ID of the existing public hosted zone that receives the record |
| `DomainName` | String | `aws-projects.site` | Domain name of the hosted zone |
| `SubDomainName` | String | `ci` | Subdomain to create. Leave empty to use the bare domain |
| `AliasTargetType` | String | `CloudFront` | `CloudFront`, `LoadBalancer`, or `Ec2`. Ignored when `CiSuffix` is set |
| `DistributionDomainName` | String | `""` | CloudFront domain name (for example, `d111111abcdef8.cloudfront.net`). Used when the target is CloudFront |
| `LoadBalancerDNSName` | String | `""` | DNS name of the ALB, NLB or CLB. Used when the target is a load balancer |
| `LoadBalancerHostedZoneId` | String | `""` | Canonical hosted zone ID of the load balancer, shown on its details page |
| `CloudFrontHostedZoneId` | String | `Z2FDTNDATAQYW2` | Hosted zone ID for CloudFront alias targets. AWS uses one value for all distributions |
| `Ec2PublicIp` | String | `""` | Public IPv4 address of the EC2 instance. Use an Elastic IP. Used when the target is Ec2 |
| `CreateIPv6Record` | String | `"true"` | Also create an AAAA record (`"true"` or `"false"`). Not created for Ec2 targets |
| `KmsKey` | String | `""` | Existing customer managed KMS key that encrypts the CI bucket: key ID, key ARN, or `alias/...`. Required when `CiSuffix` is set |
| `CiSuffix` | String | `""` | Optional CI suffix. When set, the stack runs as a CI build and creates the CI resources |

## Conditions and Rules

- **CI build:** `CiSuffix` is not empty. CI builds always point the record at `CiDistribution`, whatever `AliasTargetType` is.
- **EC2 target:** `AliasTargetType` is `Ec2` and not a CI build. EC2 instances cannot be Route 53 alias targets, so the template creates a plain A record instead. No AAAA record is created.
- **Rule `CiBuildRequiresKmsKey`:** a CI build fails validation if `KmsKey` is empty, so the CI bucket is never created unencrypted.

## Outputs

- `RecordFQDN` — Domain name that resolves to the target (`Ec2IPv4Record` for Ec2 targets, otherwise `IPv4AliasRecord`)
- `CiDistributionDomainName` — Domain name of the CI distribution (CI builds only)

## Usage

### 1. Prepare Parameter Values

Pass parameters with `--parameter-overrides` or a parameters file. Example for a CloudFront target:

```bash
aws cloudformation deploy \
  --stack-name route53-alias-record-dev \
  --template-file cloudformation/template.yaml \
  --parameter-overrides \
    HostedZoneId=Z04971833SSSXE4CFQ3M \
    DomainName=aws-projects.site \
    SubDomainName=www \
    AliasTargetType=CloudFront \
    DistributionDomainName=d111111abcdef8.cloudfront.net \
    CreateIPv6Record=true
```

### 2. Point at a Load Balancer

```bash
aws cloudformation deploy \
  --stack-name route53-alias-record-app \
  --template-file cloudformation/template.yaml \
  --parameter-overrides \
    SubDomainName=app \
    AliasTargetType=LoadBalancer \
    LoadBalancerDNSName=my-alb-123.us-east-1.elb.amazonaws.com \
    LoadBalancerHostedZoneId=Z35SXDOTRQ7X7K
```

### 3. Point at an EC2 Instance

Use an Elastic IP. A plain public IP changes when the instance stops or starts.

```bash
aws cloudformation deploy \
  --stack-name route53-alias-record-ec2 \
  --template-file cloudformation/template.yaml \
  --parameter-overrides \
    SubDomainName=server \
    AliasTargetType=Ec2 \
    Ec2PublicIp=203.0.113.10
```

### 4. Deploy a CI Build

Set `CiSuffix` to a unique value per pipeline run, and set `KmsKey` to an existing key. The key policy must let `cloudfront.amazonaws.com` decrypt for this account's CI distributions, or CloudFront gets 403 from the bucket.

```bash
aws cloudformation deploy \
  --stack-name route53-alias-record-ci-$CI_PIPELINE_ID \
  --template-file cloudformation/template.yaml \
  --parameter-overrides \
    SubDomainName=ci \
    CiSuffix=$CI_PIPELINE_ID \
    KmsKey=alias/ci-bucket-key
```

The CI distribution uses the default `*.cloudfront.net` certificate and has no alias (CNAME) configured. Requests for `ci.<DomainName>` will return a CloudFront error until you add the alias and an ACM certificate to `CiDistribution`.

## Repository Layout

```text
cloudformation/
├── template.yaml        # Route 53 alias record template
├── parameters.json      # Parameter values used by CI
└── stack-config.json    # Stack name, template file and parameter file used by CI
```

## Best Practices Implemented

- ✅ Alias records use the fixed CloudFront or load balancer hosted zone IDs, with the target zone ID supplied as a parameter
- ✅ CI bucket is private: public access blocked, versioning enabled, KMS encryption
- ✅ CloudFront reaches the CI bucket through origin access control, and the bucket policy allows only the CI distribution
- ✅ CI builds cannot start without a KMS key
- ✅ Resource metadata (`com.aws.cloudformation.Context`) documents the purpose and constraints of each resource
- ✅ Passes `cfn-lint` with no warnings

## License

MIT
