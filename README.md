# Hosting_A_Dynamic_Web-App_On_Aws_With_Terraform-Modules-Docker-ECR-ECS

## Step 1: Create Project Structure
- mkdir terraform-ecs-webapp
- cd terraform-ecs-webapp

# Create module folders
- mkdir -p modules/ecr
- mkdir -p modules/ecs
![creating-directory](./New-pic-42/1.creating-folser.png)

## Step 2: ECR Module (modules/ecr/main.tf)

This creates an ECR repository to store your Docker image.
" nano modules/ecr/main.tf"

![ecr-main-file](./New-pic-42/2.ecr-main-file.png)

## Step 3: ECS Module (modules/ecs/main.tf)

This provisions an ECS cluster + Fargate service to run your container.
"nano modules/ecs/main.tf"

![ecs-main-file](./New-pic-42/3.ecs-main-file.png)

## Step 4: Root Terraform Configuration (main.tf)

This pulls in the modules." nano main.tf'

![root-main-file](./New-pic-42/4.root-main-file.png)

## Step 5: Build & Push Docker Image to ECR

After running terraform apply once to create the ECR repo:

## Authenticate Docker with ECR
aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin <your_account_id>.dkr.ecr.us-east-1.amazonaws.com

![authenticate-docker](./New-pic-42/5.authenticate-docker.png)

- ## Build and tag image
docker build -t your-webapp-repo .

![build-docker](./New-pic-42/6.docker-build.png)

## Push to ECR

![push-to-ecr](./New-pic-42/7.puh-to-ecr.png)

## Step 6: Deploy with Terraform
terraform init
terraform apply -auto-approve
![initialize](./New-pic-42/8.initialize.png)

![aplly](./New-pic-42/9.apply.png)

Once deployed, Terraform will output the ECS service details. You can grab the public IP/DNS of the service/load balancer and test.

## Observations and Challenges
Observations

Terraform Infrastructure Automation

Terraform made it easy to define and manage AWS resources such as ECR, ECS Cluster, Task Definition, IAM Roles, and Security Groups in a reusable, version-controlled way.

The modular structure (modules/ecr, modules/ecs) allowed better organization and reusability of code.

Changes to resources were easily tracked and applied using terraform plan and terraform apply.

ECS Deployment Behavior

ECS Fargate required correct subnet and security group configurations — both must belong to the same VPC for successful task placement.

The ECS service depends heavily on IAM permissions and networking setup (public IP assignment, ECR connectivity).

When configured correctly, Terraform automatically deployed all AWS resources in sequence.

ECR Repository Integration

ECR repository creation and image push were straightforward with Terraform and AWS CLI once permissions and roles were in place.

The ECR image URL (repository_url) was successfully passed into the ECS task definition for deployment.

## Challenges Faced

Region Mismatch Errors

Initially, resources were being created in different AWS regions (us-east-1 vs eu-west-2), which caused ECS cluster and subnet mismatches.

Resolved by explicitly setting the region in the Terraform provider block:provider "aws" {
  region = "eu-west-2"
}

VPC and Security Group Conflicts

Encountered the error:Security group does not belong to the same VPC as the subnets
This was fixed by identifying the correct VPC for the subnets using AWS CLI and choosing a matching security group.

IAM Role Duplication
The ecsTaskExecutionRole was created manually and also by Terraform, leading to EntityAlreadyExists errors.

Solved by referencing the existing role using a data source instead of creating a new one.

ECR Repository Already Exists

Terraform failed when trying to recreate an already existing ECR repository.

Resolved by using a data source to reference the existing repository or renaming the one in Terraform.

Account Hold Issue
ECS tasks could not start due to the AWS account being temporarily on hold, causing:was unable to place a task because your account is currently blocked
Deployment will proceed successfully once the account is active again.

Learning Curve

Understanding how Terraform modules communicate (via variables, outputs, and dependencies) required some troubleshooting.

Errors like “cycle detected” and “unclosed block” helped reinforce good Terraform syntax and resource structure practices.

## Conclusion

Despite several configuration and permission-related challenges, this project demonstrated how Terraform can automate the complete deployment of a containerized web application on AWS ECS Fargate.
Once the AWS account is active, the same Terraform configuration can be applied without any changes to automatically provision the full environment and run the application.