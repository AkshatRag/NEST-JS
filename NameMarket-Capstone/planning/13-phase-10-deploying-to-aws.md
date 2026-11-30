# Phase 10: Deploying to AWS

## Goal

Run NameMarket on the same kind of infrastructure Endless uses, described entirely in Terraform, deployed automatically from GitHub, and cheap enough to leave running for a demo and then tear down.

## What you'll learn

Docker multi stage builds, AWS networking basics (VPC, subnets, security groups), ECS Fargate, RDS, Secrets Manager, IAM roles, CloudWatch logs and alarms, Terraform state, CI/CD. This is the "cloud and DevOps" part your company outsources today.

## Endless reference

1. Notes: root `06-infrastructure-and-deployment.md`, `03-configuration-and-secrets.md`; findings in note 07 about the deploy script deleting migrations and `NODE_ENV` hardcoded in ECS.
2. Code: `terraform/` (`main.tf`, `modules/ecs`), `Dockerfile`, `buildspec-backend.yml`, `appspec.yml`, `run/deploy.sh`.

## Before you start

1. Create an AWS account, turn on MFA for root, then never use root again: create an IAM user or SSO identity for yourself.
2. **Set a billing budget with an email alert at 5 and 20 USD.** NAT gateways and RDS are the usual surprise bills. This plan avoids the NAT gateway (public subnets for the tasks with a tight security group) to stay near free.
3. Install the AWS CLI and Terraform.

## Scope

1. **Dockerfile**: multi stage (build with dev dependencies, run with production ones only), non root user, `HEALTHCHECK` on `/health`.
2. **Terraform**, in small files you understand:
   1. State in an S3 bucket with locking.
   2. A VPC with two public and two private subnets, security groups: the load balancer accepts 443, the app accepts only the load balancer, the database accepts only the app.
   3. RDS Postgres (`db.t4g.micro`, private subnets, automated backups on).
   4. ECR repository for the image.
   5. ECS cluster, task definition (secrets injected from Secrets Manager, logs to CloudWatch), service with one task behind an Application Load Balancer.
   6. Secrets Manager secret holding every config key. Your phase 1 loader validates them at boot exactly as before.
   7. S3 bucket for avatars, IAM task role allowing only that bucket's prefix.
   8. A CloudWatch alarm on 5xx count and on the poller's lag (publish it as a custom metric).
3. **Migrations on deploy**: a one off ECS task that runs `migration:run` before the service updates. Never delete or regenerate migrations during deploy (the Endless finding).
4. **GitHub Actions**: on every push, tests against a Postgres service container; on `main`, build and push the image, run migrations, update the service. Use GitHub's OIDC to assume an AWS role instead of storing access keys.
5. **Frontend**: deploy `namemarket-web` on Vercel, pointing at the load balancer URL (or a domain with an ACM certificate).
6. **Tear down**: `terraform destroy` works cleanly, and you've run it at least once.

## Acceptance criteria

1. A push to `main` deploys with no manual step, and a failing test stops the deploy.
2. Rotating a secret and restarting the service picks up the new value; a missing secret stops the new task from starting and the old one keeps serving.
3. Stage logs are searchable in CloudWatch by request id.
4. Two ECS tasks run at once and the poller still applies every event exactly once (phase 7's lock, tested for real).
5. `terraform destroy` then `terraform apply` rebuilds everything from nothing.

## Compare with Endless

Read Endless's `terraform/modules/ecs/main.tf` and note 06 again. List what they have that you don't (environments, autoscaling, more services) and the two findings you deliberately avoided. You can now hold a real conversation with the outsourced DevOps team, which is the point.

## Stretch

A staging and a production environment from the same Terraform with different variables, and a manual approval step between them.
