# JSON Structure Guide - Optimized Format

## New Structure with Common + Broker-Specific Values

The JSON file now has two sections:
1. **`common`** - Values that are the same across all brokers (SMC, TRADESMART, TRADEBULLS)
2. **Broker sections** - Values that differ per broker

## File Location
```
.deploy/envs.json
```

## Structure

```json
{
  "common": {
    "image_name": "YOUR_IMAGE_NAME",
    "repo_name": "YOUR_ECR_REPO_NAME",
    "custom_trade_url": "https://example.trade.url",
    "queue_name": "YOUR_QUEUE_NAME",
    "redis_port": 6379,
    "port": 3000,
    "cookie_domain": ".atoms.trade"
  },
  "smc": {
    "aws_account_id": "YOUR_SMC_AWS_ACCOUNT_ID",
    "aws_access_key_id": "YOUR_SMC_AWS_ACCESS_KEY",
    "aws_secret_access_key": "YOUR_SMC_AWS_SECRET_KEY",
    "redis_host": "YOUR_SMC_REDIS_HOST",
    "redis_password": "YOUR_SMC_REDIS_PASSWORD",
    "db_url": "YOUR_SMC_DATABASE_URL",
    "ec2_instance_id": "YOUR_SMC_EC2_INSTANCE_ID",
    "base_url": "YOUR_SMC_BASE_URL"
  },
  "tradesmart": {
    "aws_account_id": "YOUR_TRADESMART_AWS_ACCOUNT_ID",
    "aws_access_key_id": "YOUR_TRADESMART_AWS_ACCESS_KEY",
    "aws_secret_access_key": "YOUR_TRADESMART_AWS_SECRET_KEY",
    "redis_host": "YOUR_TRADESMART_REDIS_HOST",
    "redis_password": "YOUR_TRADESMART_REDIS_PASSWORD",
    "db_url": "YOUR_TRADESMART_DATABASE_URL",
    "ec2_instance_id": "YOUR_TRADESMART_EC2_INSTANCE_ID",
    "base_url": "YOUR_TRADESMART_BASE_URL"
  },
  "tradebulls": {
    "aws_account_id": "YOUR_TRADEBULLS_AWS_ACCOUNT_ID",
    "aws_access_key_id": "YOUR_TRADEBULLS_AWS_ACCESS_KEY",
    "aws_secret_access_key": "YOUR_TRADEBULLS_AWS_SECRET_KEY",
    "redis_host": "YOUR_TRADEBULLS_REDIS_HOST",
    "redis_password": "YOUR_TRADEBULLS_REDIS_PASSWORD",
    "db_url": "YOUR_TRADEBULLS_DATABASE_URL",
    "ec2_instance_id": "YOUR_TRADEBULLS_EC2_INSTANCE_ID",
    "base_url": "YOUR_TRADEBULLS_BASE_URL"
  }
}
```

## What Goes Where?

### Common Section (Same for All Brokers)
- `image_name` - Docker image name
- `repo_name` - ECR repository name
- `custom_trade_url` - Trade URL
- `queue_name` - Queue name
- `redis_port` - Redis port (usually 6379)
- `port` - Application port (usually 3000)
- `cookie_domain` - Cookie domain

### Broker-Specific Sections (Different per Broker)
- `aws_account_id` - AWS account ID
- `aws_access_key_id` - AWS access key
- `aws_secret_access_key` - AWS secret key
- `redis_host` - Redis hostname
- `redis_password` - Redis password
- `db_url` - Database connection URL
- `ec2_instance_id` - EC2 instance ID
- `base_url` - Base API URL

## Example for Different Repos

### Tusta-Backend-Node
```json
{
  "common": {
    "image_name": "tusta-backend-node",
    "repo_name": "tusta-backend-node",
    ...
  },
  ...
}
```

### Tusta-Order-Manager
```json
{
  "common": {
    "image_name": "tusta-order-manager",
    "repo_name": "tusta-order-manager",
    ...
  },
  ...
}
```

**Note:** Only the `common` section changes per repo. Broker sections (smc, tradesmart, tradebulls) stay the same structure but with different values.

## Benefits

✅ **No Duplication** - Common values defined once  
✅ **Easy Maintenance** - Update common values in one place  
✅ **Cleaner Structure** - Broker sections only contain broker-specific values  
✅ **Same Format** - All repos use the same structure, only values differ

