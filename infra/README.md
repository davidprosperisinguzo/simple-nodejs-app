# AWS infrastructure

This Terraform configuration provisions the AWS resources for the Node.js CI/CD
assignment. It does not create GitHub Actions workflows or deploy application
code. Run Terraform yourself from this directory after confirming the AWS
credentials and region.

## Resources

- ECR repository `nodejs-cicd-app`, with image scanning on push and a lifecycle
  rule that expires images beyond the newest five.
- A new ED25519 EC2 key pair. Terraform generates its private key and saves it
  to `~/.ssh/nodejs-cicd-key.pem` with mode `0400`.
- A security group in the default VPC, allowing SSH (22) and the app port
  (3000) from `0.0.0.0/0`. SSH is intentionally public to accommodate
  GitHub-hosted runners' changing IP addresses; access should be protected by
  the private key. Restrict SSH to known IP ranges when a stable range is
  available. The repository's `docker-compose.yml` overrides the app port to
  8080; if you deploy with Compose, apply with `-var=app_port=8080` instead.
- An EC2 role and instance profile with the AWS-managed
  `AmazonEC2ContainerRegistryReadOnly` policy.
- An Ubuntu Server 24.04 LTS EC2 instance, using the current Canonical SSM AMI
  parameter and `t3.micro` by default. `t3.micro` was listed as free-tier
  eligible in `eu-west-2` when this configuration was prepared; eligibility
  and charges depend on the AWS account and current AWS terms.
- The instance's automatically assigned public IP (no Elastic IP).
- IAM role `nodejs-cicd-github-actions`, trusted only for the `master` branch
  of `davidprosperisinguzo/simple-nodejs-app` through the existing GitHub OIDC
  provider. The role has ECR push/pull permissions scoped to this repository.
  The existing provider is referenced, not managed or destroyed by Terraform.

All taggable AWS resources receive `Project=nodejs-cicd-assignment` and an
explicit `Name` tag matching that resource's name. The instance's automatically
assigned public IP can change after a stop/start.

## Apply and destroy

Prerequisites: Terraform, AWS CLI credentials authorized to create these
resources, and the GitHub CLI authenticated to the fork. Make sure the SSH
directory exists before applying:

```sh
mkdir -p ~/.ssh
chmod 700 ~/.ssh
terraform init
terraform plan
terraform apply
```

After apply, wait for the instance status checks, then verify Docker and AWS
CLI on the host:

```sh
aws ec2 wait instance-status-ok \
  --instance-ids "$(terraform output -raw instance_id)"
ssh -i ~/.ssh/nodejs-cicd-key.pem -o StrictHostKeyChecking=accept-new \
  "ubuntu@$(terraform output -raw instance_public_ip)" \
  'docker --version && aws --version'
```

Terraform creates a local state file containing the generated SSH private key.
Keep it private, do not commit it, and back it up securely if needed. The
`.gitignore` excludes Terraform state and the private key file.

To clean up all Terraform-managed AWS resources and the generated local key:

```sh
terraform destroy
```

The ECR repository is configured for force deletion so destroy also works if it
contains images. Terraform destroy removes the GitHub OIDC role and its inline
policy, but does not remove the shared GitHub OIDC provider.

## GitHub secrets and variables

After applying, run the following from the repository root. The AWS role ARN is
the only AWS authentication secret required; workflows should request a GitHub
OIDC token and assume this role.

```sh
terraform -chdir=infra output -raw github_actions_role_arn | gh secret set AWS_ROLE_ARN
terraform -chdir=infra output -raw instance_public_ip | gh secret set EC2_HOST
printf '%s' ubuntu | gh secret set EC2_USER
gh secret set EC2_SSH_KEY < ~/.ssh/nodejs-cicd-key.pem

terraform -chdir=infra output -raw aws_region | gh variable set AWS_REGION
terraform -chdir=infra output -raw ecr_repository_name | gh variable set ECR_REPOSITORY
terraform -chdir=infra output -raw app_port | gh variable set APP_PORT
```

Remove any legacy `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` repository
secrets when migrating from IAM user credentials. Terraform does not create or
modify GitHub secrets or variables.
