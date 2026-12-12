# Terraform Guide

## What the Configuration Declares

The Terraform files are in `terraform/`:

- `main.tf` requires `hashicorp/aws` with constraint `~> 5.0`.
- The provider uses AWS region `ap-south-1` and named AWS CLI profile
  `terraform-login`.
- `aws_vpc.main` declares a VPC with CIDR `10.0.0.0/16` and Name tag
  `end-to-end-cloudops-vpc`.
- `outputs.tf` defines `vpc_id` from `aws_vpc.main.id` and `vpc_cidr` from
  `aws_vpc.main.cidr_block`.
- `.terraform.lock.hcl` records the selected provider version and checksums.
  Keep this lock file under version control; the root `.gitignore` does not
  ignore it.

This is a VPC declaration only. There are no subnets, gateways, route tables,
EKS resources, or application deployment resources in the current Terraform
configuration. The presence of HCL does not establish that the VPC exists in
AWS. Live AWS resources and Terraform state were not inspected for this
documentation task, and no resource was created by it.

## AWS Profile and Credentials

The provider selects the profile named `terraform-login`; credentials are not
embedded in the Terraform files. Configure that profile securely on your own
machine using your organization's approved AWS authentication method (for
example, IAM Identity Center/SSO or a credential process). Never paste access
keys into source files, screenshots, command history, or public issue reports.

Before any operation that contacts AWS, confirm the intended account and
profile through your normal secure process. The profile name alone does not
prove which account it targets.

## State and Lock-File Safety

There is no remote backend block in the current configuration, so Terraform's
default local backend is used when commands are run from this directory. Local
state can contain infrastructure identifiers and sensitive values even when
the configuration itself contains no credentials.

- Never commit, upload, or paste Terraform state or saved plan contents.
- The root `.gitignore` excludes `.terraform/`, `*.tfstate`, `*.tfstate.*`,
  `terraform.tfvars`, and `*.tfvars`.
- Keep `.terraform.lock.hcl` tracked to preserve provider selection.
- Back up and protect state according to your team's policy; do not delete or
  replace state to make a plan appear clean.
- Review every plan and confirm the AWS profile/account before approving an
  apply.

## Command Order

Run commands from the Terraform directory:

```powershell
cd C:\Users\Dell\Desktop\end-to-end-cloudops-platform\terraform
```

The following is a **future-use sequence**, not a record of commands run for
this documentation task.

1. **Initialize providers**

   ```shell
   terraform init
   ```

   Downloads/initializes the provider required by the configuration and
   prepares the working directory. It does not create the VPC.

2. **Validate configuration**

   ```shell
   terraform validate
   ```

   Checks HCL structure and references locally after initialization.

3. **Review a plan**

   ```shell
   terraform plan
   ```

   Shows proposed changes without applying them. Check the selected AWS profile
   and expected scope. Do not share full plan output publicly.

4. **Apply only with explicit approval**

   ```shell
   terraform apply
   ```

   Prompts before making the planned changes. If approved, Terraform may create
   the declared VPC in the selected AWS account. This documentation task did
   not run `terraform apply`; do not proceed unless the account, plan, and
   project owner are confirmed.

5. **Read outputs**

   ```shell
   terraform output
   ```

   Displays `vpc_id` and `vpc_cidr` when the current state contains the
   corresponding resource. Output values are not proof of current cloud health.

6. **Verify with AWS CLI**

   ```shell
   aws ec2 describe-vpcs --filters Name=tag:Name,Values=end-to-end-cloudops-vpc --region ap-south-1 --profile terraform-login --output table
   ```

   Queries AWS for VPCs matching the tag using the same profile and region. No
   VPC result is claimed by this guide; run the command only when you are
   authorized and want to verify the account.

7. **Optional cleanup — destructive**

   ```shell
   terraform destroy
   ```

   Prompts to destroy resources tracked by the selected state. This is
   destructive: review the plan, verify the account/state and dependencies, and
   obtain the owner's approval before confirming. Destroying infrastructure can
   interrupt users or workloads; additional resources introduced later may
   incur charges. This command was not run.

## Validation Already Recorded

Available project history records a successful formatting check:

```shell
terraform fmt -check main.tf outputs.tf
```

It was run from `terraform/`. No `init`, `validate`, `plan`, `apply`, `output`,
`destroy`, or AWS CLI verification result is asserted here.

The project also contains Terraform provider lock/cache artifacts consistent
with a previously initialized working directory. The exact initialization
command, operator, and result are not available, so this is not treated as
validation of the current configuration.
