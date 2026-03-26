# Terraform AWS Multi Account Peering

Terraform module to create and manage cross-account VPC peering in AWS, including requestor and acceptor route updates.

## What This Module Does

- Creates a VPC peering connection between requestor and acceptor VPCs.
- Accepts the peering connection in a second AWS account via assumed role.
- Creates routes in requestor and acceptor route tables.
- Applies standardized tags using the labels module.

## Requirements

| Type      | Name                                                                            | Version     |
| --------- | ------------------------------------------------------------------------------- | ----------- |
| Terraform | [Terraform](https://learn.hashicorp.com/terraform/getting-started/install.html) | `>= 1.10.0` |
| Provider  | [aws](https://aws.amazon.com/)                                                  | `>= 5.80.0` |

## Usage

```hcl
provider "aws" {
    region = "us-east-1"
}

module "vpc_peering" {
    source = "clouddrove/multi-account-peering/aws"

    name        = "vpc-peering"
    environment = "test"
    label_order = ["environment", "name"]

    enable_peering    = true
    accepter_role_arn = "arn:aws:iam::xxxxxxxxx:role/switch-role"
    accepter_region   = "us-east-1"
    requestor_vpc_id  = "vpc-xxxxxxxxxxxx"
    acceptor_vpc_id   = "vpc-xxxxxxxxxxxx"
}
```

For local examples, see [examples](./examples).

## Inputs and Outputs

- Full input reference: [docs/io.md](docs/io.md)
- Module variables: [variables.tf](variables.tf)
- Module outputs: [outputs.tf](outputs.tf)

## Module Dependencies

- [clouddrove/labels/aws](https://github.com/olika-T/terraform-aws-labels): resource naming and tagging.

## Notes

- Set `enable_peering = false` to skip resource creation.
- Cross-account acceptance requires a valid `accepter_role_arn` with required permissions.
- The module configures routes for CIDR associations on both VPCs.

## Examples and Releases

- Examples directory: [examples](./examples)
- Releases: [terraform-aws-multi-account-peering releases](https://github.com/clouddrove/terraform-aws-multi-account-peering/releases)

Using release versions is recommended for stable behavior.

## Changelog

See [CHANGELOG.md](CHANGELOG.md).

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## Security

See [SECURITY.md](SECURITY.md).
