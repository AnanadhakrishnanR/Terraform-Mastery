# Terraform Mastery Labs on AWS

One project, many labs. **Each lab has its own folder and works on its own.** Create it, understand it, destroy it, move on.

| Level | Labs |
|-------|------|
| Basics | 1 EC2, 2 S3, 3 Variables and outputs, 4 Loops and functions |
| Core AWS | 5 VPC, 6 Web server, 7 IAM |
| Working in a team | 8 State, 9 Modules, 10 Lifecycle |
| Applications | 11 Load balancer and Auto Scaling, 12 RDS, 13 Serverless, 14 Messaging and alarms, 15 CloudFront, 16 Secrets and encryption |
| Containers | 17 ECS, 18 EKS |
| Company practices | 19 Import and refactor, 20 Environments, 21 Multi-region, 22 Testing, 23 CI/CD, 24 Debugging, 25 Team tools |

## Before You Start

**Credits:** a free account runs on limited credits. Some services may be unavailable on the Free plan. Labs marked 💰 use credits faster, so destroy them the same day.

**Setup (once):**

1. Set a budget alert in the AWS Console.
2. Launch an Ubuntu 24.04 `t3.micro` server named `tf-workstation` in `ap-south-1`.
3. Attach an IAM role with `AdministratorAccess` (practice account only).
4. Install Terraform on it:

```bash
sudo apt update && sudo apt install -y gnupg git unzip
wget -O- https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp.gpg
echo "deb [signed-by=/usr/share/keyrings/hashicorp.gpg] https://apt.releases.hashicorp.com noble main" | sudo tee /etc/apt/sources.list.d/hashicorp.list
sudo apt update && sudo apt install -y terraform
terraform version        # needs 1.11 or newer
mkdir ~/tf-labs && cd ~/tf-labs
```

**Common file.** Save this as `~/tf-labs/providers.tf`, and copy it into every lab folder:

```hcl
terraform {
  required_version = ">= 1.11"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
  }
}

provider "aws" {
  region = "ap-south-1"

  default_tags {
    tags = {
      Project = "tf-labs"
    }
  }
}
```

**Start every lab like this:**

```bash
mkdir ~/tf-labs/01-ec2 && cd ~/tf-labs/01-ec2
cp ../providers.tf .
vim main.tf
```

**Run every lab like this:**

```bash
terraform init       # download providers
terraform fmt        # tidy the code
terraform validate   # find mistakes
terraform plan       # preview
terraform apply      # create
terraform destroy    # delete
```

---

## Lab 1: EC2

```hcl
data "aws_ssm_parameter" "ubuntu" {
  name = "/aws/service/canonical/ubuntu/server/24.04/stable/current/amd64/hvm/ebs-gp3/ami-id"
}

resource "aws_instance" "web" {
  ami           = data.aws_ssm_parameter.ubuntu.value
  instance_type = "t3.micro"

  tags = { Name = "lab1" }
}

output "public_ip" {
  value = aws_instance.web.public_ip
}
```

| Word | Meaning |
|------|---------|
| `resource` | Something Terraform creates |
| `data` | Something Terraform only reads |
| `aws_instance.web` | Type and your own name for it |
| `output` | A value shown after apply |

**Try:** change the `Name` tag and plan (`~` update). Change the AMI to another one and plan (`-/+` replace).

---

## Lab 2: S3

```hcl
data "aws_caller_identity" "me" {}

resource "aws_s3_bucket" "files" {
  bucket        = "tf-labs-files-${data.aws_caller_identity.me.account_id}"
  force_destroy = true
}

resource "aws_s3_bucket_versioning" "files" {
  bucket = aws_s3_bucket.files.id

  versioning_configuration {
    status = "Enabled"
  }
}

resource "aws_s3_bucket_public_access_block" "files" {
  bucket                  = aws_s3_bucket.files.id
  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}

resource "aws_s3_bucket_lifecycle_configuration" "files" {
  bucket = aws_s3_bucket.files.id

  rule {
    id     = "expire-old"
    status = "Enabled"

    filter {}

    expiration {
      days = 30
    }
  }
}

resource "aws_s3_object" "note" {
  bucket  = aws_s3_bucket.files.id
  key     = "note.txt"
  content = "hello from terraform"
}
```

**Try:** change `content`, apply, and see two versions in the console.

---

## Lab 3: Variables, Types, Locals and Outputs

```hcl
variable "env" {
  type    = string
  default = "dev"

  validation {
    condition     = contains(["dev", "test", "prod"], var.env)
    error_message = "env must be dev, test or prod."
  }
}

variable "server" {
  type = object({
    type    = string
    disk_gb = number
  })
  default = {
    type    = "t3.micro"
    disk_gb = 10
  }
}

variable "db_password" {
  type      = string
  sensitive = true
  default   = "demo-only"
}

locals {
  name = "lab3-${var.env}"
}

data "aws_ssm_parameter" "ubuntu" {
  name = "/aws/service/canonical/ubuntu/server/24.04/stable/current/amd64/hvm/ebs-gp3/ami-id"
}

resource "aws_instance" "app" {
  ami           = data.aws_ssm_parameter.ubuntu.value
  instance_type = var.server.type

  root_block_device {
    volume_size = var.server.disk_gb
  }

  tags = { Name = local.name }
}

output "name" {
  value = local.name
}

output "password" {
  value     = var.db_password
  sensitive = true
}
```

**Try each way of passing values** (later ones win):

```bash
export TF_VAR_env=test
terraform plan
echo 'env = "prod"' > terraform.tfvars
terraform plan
terraform plan -var="env=dev"
terraform plan -var="env=abc"    # fails validation
terraform output -json
```

`sensitive` hides a value on screen. It is still stored in the state file.

---

## Lab 4: `count`, `for_each`, Loops and Functions

This lab creates only security groups, which are free.

```hcl
variable "teams" {
  type    = set(string)
  default = ["web", "api"]
}

variable "ports" {
  type    = list(number)
  default = [80, 443]
}

variable "extra" {
  type    = bool
  default = false
}

data "aws_vpc" "default" {
  default = true
}

resource "aws_security_group" "numbered" {
  count  = 2
  name   = "lab4-num-${count.index}"
  vpc_id = data.aws_vpc.default.id
}

resource "aws_security_group" "team" {
  for_each = var.teams
  name     = "lab4-${each.key}"
  vpc_id   = data.aws_vpc.default.id

  dynamic "ingress" {
    for_each = var.ports
    content {
      from_port   = ingress.value
      to_port     = ingress.value
      protocol    = "tcp"
      cidr_blocks = [data.aws_vpc.default.cidr_block]
    }
  }
}

resource "aws_security_group" "optional" {
  count  = var.extra ? 1 : 0
  name   = "lab4-optional"
  vpc_id = data.aws_vpc.default.id
}

output "team_ids" {
  value = { for k, sg in aws_security_group.team : upper(k) => sg.id }
}

output "numbered_ids" {
  value = aws_security_group.numbered[*].id
}
```

```bash
terraform console
> length(var.ports)
> join(",", ["a", "b"])
> merge({a = 1}, {b = 2})
> lookup({dev = "t3.micro"}, "prod", "t3.small")
> cidrsubnet("10.0.0.0/16", 8, 2)
> [for p in var.ports : p * 10 if p > 100]
```

**Learn:** remove `"api"` from `teams` and plan. Only that group goes. With `count`, removing a middle item shifts the others.

---

## Lab 5: VPC (NAT is 💰)

```hcl
variable "enable_nat" {
  type    = bool
  default = false
}

resource "aws_vpc" "main" {
  cidr_block           = "10.0.0.0/16"
  enable_dns_hostnames = true
}

resource "aws_subnet" "public" {
  vpc_id                  = aws_vpc.main.id
  cidr_block              = "10.0.1.0/24"
  availability_zone       = "ap-south-1a"
  map_public_ip_on_launch = true
}

resource "aws_subnet" "private" {
  vpc_id            = aws_vpc.main.id
  cidr_block        = "10.0.2.0/24"
  availability_zone = "ap-south-1b"
}

resource "aws_internet_gateway" "igw" {
  vpc_id = aws_vpc.main.id
}

resource "aws_route_table" "public" {
  vpc_id = aws_vpc.main.id
}

resource "aws_route_table" "private" {
  vpc_id = aws_vpc.main.id
}

resource "aws_route" "internet" {
  route_table_id         = aws_route_table.public.id
  destination_cidr_block = "0.0.0.0/0"
  gateway_id             = aws_internet_gateway.igw.id
}

resource "aws_route_table_association" "public" {
  subnet_id      = aws_subnet.public.id
  route_table_id = aws_route_table.public.id
}

resource "aws_route_table_association" "private" {
  subnet_id      = aws_subnet.private.id
  route_table_id = aws_route_table.private.id
}

resource "aws_eip" "nat" {
  count  = var.enable_nat ? 1 : 0
  domain = "vpc"
}

resource "aws_nat_gateway" "nat" {
  count         = var.enable_nat ? 1 : 0
  allocation_id = aws_eip.nat[0].id
  subnet_id     = aws_subnet.public.id

  depends_on = [aws_internet_gateway.igw]
}

resource "aws_route" "private_nat" {
  count                  = var.enable_nat ? 1 : 0
  route_table_id         = aws_route_table.private.id
  destination_cidr_block = "0.0.0.0/0"
  nat_gateway_id         = aws_nat_gateway.nat[0].id
}

# private path to S3, without NAT
resource "aws_vpc_endpoint" "s3" {
  vpc_id          = aws_vpc.main.id
  service_name    = "com.amazonaws.ap-south-1.s3"
  route_table_ids = [aws_route_table.private.id]
}

# private DNS name inside the VPC (small monthly charge)
resource "aws_route53_zone" "internal" {
  name = "lab.internal"

  vpc {
    vpc_id = aws_vpc.main.id
  }
}
```

**Try:** `terraform apply -var="enable_nat=true"`, look at the routes, then destroy.

---

## Lab 6: Web Server with Security Group, Disk and Fixed IP

```hcl
data "aws_ssm_parameter" "ubuntu" {
  name = "/aws/service/canonical/ubuntu/server/24.04/stable/current/amd64/hvm/ebs-gp3/ami-id"
}

variable "my_ip" {
  type = string # your laptop IP with /32
}

resource "aws_security_group" "web" {
  name = "lab6-web"
}

resource "aws_vpc_security_group_ingress_rule" "http" {
  security_group_id = aws_security_group.web.id
  cidr_ipv4         = var.my_ip
  from_port         = 80
  to_port           = 80
  ip_protocol       = "tcp"
}

resource "aws_vpc_security_group_egress_rule" "all" {
  security_group_id = aws_security_group.web.id
  cidr_ipv4         = "0.0.0.0/0"
  ip_protocol       = "-1"
}

resource "aws_instance" "web" {
  ami                    = data.aws_ssm_parameter.ubuntu.value
  instance_type          = "t3.micro"
  vpc_security_group_ids = [aws_security_group.web.id]

  user_data = <<-EOF
    #!/bin/bash
    apt-get update
    apt-get install -y nginx
  EOF

  metadata_options {
    http_tokens = "required"
  }
}

resource "aws_ebs_volume" "data" {
  availability_zone = aws_instance.web.availability_zone
  size              = 5
  type              = "gp3"
  encrypted         = true
}

resource "aws_volume_attachment" "data" {
  device_name = "/dev/sdf"
  volume_id   = aws_ebs_volume.data.id
  instance_id = aws_instance.web.id
}

resource "aws_eip" "web" {
  instance = aws_instance.web.id
  domain   = "vpc"
}

output "url" {
  value = "http://${aws_eip.web.public_ip}"
}
```

Wait two minutes after apply, then open the URL.

---

## Lab 7: IAM

```hcl
resource "aws_iam_group" "devs" {
  name = "lab7-devs"
}

resource "aws_iam_user" "dev" {
  name = "lab7-dev"
}

resource "aws_iam_user_group_membership" "dev" {
  user   = aws_iam_user.dev.name
  groups = [aws_iam_group.devs.name]
}

data "aws_iam_policy_document" "read_s3" {
  statement {
    actions   = ["s3:ListAllMyBuckets", "s3:GetBucketLocation"]
    resources = ["*"]
  }
}

resource "aws_iam_policy" "read_s3" {
  name   = "lab7-read-s3"
  policy = data.aws_iam_policy_document.read_s3.json
}

resource "aws_iam_group_policy_attachment" "devs" {
  group      = aws_iam_group.devs.name
  policy_arn = aws_iam_policy.read_s3.arn
}

data "aws_iam_policy_document" "trust_ec2" {
  statement {
    actions = ["sts:AssumeRole"]

    principals {
      type        = "Service"
      identifiers = ["ec2.amazonaws.com"]
    }
  }
}

resource "aws_iam_role" "app" {
  name               = "lab7-app"
  assume_role_policy = data.aws_iam_policy_document.trust_ec2.json
}

resource "aws_iam_role_policy_attachment" "app" {
  role       = aws_iam_role.app.name
  policy_arn = aws_iam_policy.read_s3.arn
}

resource "aws_iam_instance_profile" "app" {
  name = "lab7-app"
  role = aws_iam_role.app.name
}
```

**Learn:** least privilege means giving only what is needed.

---

## Lab 8: State and Remote Backend

**Step A.** In `08-state/bootstrap/`, create the state bucket:

```hcl
data "aws_caller_identity" "me" {}

resource "aws_s3_bucket" "state" {
  bucket        = "tf-labs-state-${data.aws_caller_identity.me.account_id}"
  force_destroy = true
}

resource "aws_s3_bucket_versioning" "state" {
  bucket = aws_s3_bucket.state.id

  versioning_configuration {
    status = "Enabled"
  }
}
```

**Step B.** In `08-state/app/`, use it (replace the account number):

```hcl
terraform {
  backend "s3" {
    bucket       = "tf-labs-state-123456789012"
    key          = "lab8/terraform.tfstate"
    region       = "ap-south-1"
    encrypt      = true
    use_lockfile = true
  }
}

resource "aws_ssm_parameter" "color" {
  name  = "/lab8/color"
  type  = "String"
  value = "blue"
}

output "color_name" {
  value = aws_ssm_parameter.color.name
}
```

**Step C.** In `08-state/reader/`, read the other project's outputs:

```hcl
data "terraform_remote_state" "app" {
  backend = "s3"

  config = {
    bucket = "tf-labs-state-123456789012"
    key    = "lab8/terraform.tfstate"
    region = "ap-south-1"
  }
}

output "from_app" {
  value = data.terraform_remote_state.app.outputs.color_name
}
```

```bash
terraform state list
terraform state show aws_ssm_parameter.color
terraform state pull > backup.tfstate     # may contain secrets; delete after
terraform init -migrate-state             # after changing backend settings
terraform force-unlock <lock-id>          # only if no one else is running
```

Destroy `app` first, then `bootstrap`.

---

## Lab 9: Modules

```
09-modules/
├── main.tf
├── providers.tf
└── modules/bucket/{main,variables,outputs}.tf
```

`modules/bucket/variables.tf`:

```hcl
variable "name" {
  type = string
}
```

`modules/bucket/main.tf`:

```hcl
resource "aws_s3_bucket" "this" {
  bucket_prefix = "${var.name}-"
  force_destroy = true
}
```

`modules/bucket/outputs.tf`:

```hcl
output "id" {
  value = aws_s3_bucket.this.id
}
```

`main.tf`:

```hcl
module "buckets" {
  source   = "./modules/bucket"
  for_each = toset(["logs", "uploads"])

  name = "lab9-${each.key}"
}

# a ready-made module from the public Terraform Registry
module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "~> 6.0"

  name           = "lab9"
  cidr           = "10.9.0.0/16"
  azs            = ["ap-south-1a", "ap-south-1b"]
  public_subnets = ["10.9.1.0/24", "10.9.2.0/24"]
}

output "bucket_ids" {
  value = [for m in module.buckets : m.id]
}
```

**Learn:** always pin module versions. Companies often keep modules in Git and use a tag, such as `?ref=v1.0.0`.

---

## Lab 10: Lifecycle, Dependencies and Provisioners

```hcl
variable "color" {
  type    = string
  default = "blue"
}

resource "aws_security_group" "app" {
  name_prefix = "lab10-"
  description = "color ${var.color}" # changing this forces a new group

  lifecycle {
    create_before_destroy = true
  }
}

resource "aws_ssm_parameter" "manual" {
  name  = "/lab10/manual"
  type  = "String"
  value = "start"

  lifecycle {
    ignore_changes = [value] # someone else manages the value
  }
}

resource "aws_s3_bucket" "keep" {
  bucket_prefix = "lab10-keep-"

  lifecycle {
    prevent_destroy = true
  }
}

resource "terraform_data" "notify" {
  triggers_replace = [var.color]

  provisioner "local-exec" {
    command = "echo color is ${var.color} >> notes.txt"
  }

  depends_on = [aws_security_group.app]
}
```

```bash
terraform apply -var="color=green"
terraform apply -replace=terraform_data.notify
terraform destroy      # fails because of prevent_destroy; set it to false, then destroy
```

Use provisioners only when nothing else works. Prefer `user_data`.

---

## Lab 11: Load Balancer and Auto Scaling 💰

```hcl
data "aws_vpc" "default" {
  default = true
}

data "aws_subnets" "default" {
  filter {
    name   = "vpc-id"
    values = [data.aws_vpc.default.id]
  }
}

data "aws_ssm_parameter" "ubuntu" {
  name = "/aws/service/canonical/ubuntu/server/24.04/stable/current/amd64/hvm/ebs-gp3/ami-id"
}

resource "aws_security_group" "lb" {
  name = "lab11-lb"

  ingress {
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}

resource "aws_security_group" "app" {
  name = "lab11-app"

  ingress {
    from_port       = 80
    to_port         = 80
    protocol        = "tcp"
    security_groups = [aws_security_group.lb.id]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}

resource "aws_launch_template" "web" {
  name_prefix            = "lab11-"
  image_id               = data.aws_ssm_parameter.ubuntu.value
  instance_type          = "t3.micro"
  vpc_security_group_ids = [aws_security_group.app.id]

  user_data = base64encode(<<-EOF
    #!/bin/bash
    apt-get update
    apt-get install -y nginx
    hostname > /var/www/html/index.html
  EOF
  )
}

resource "aws_lb" "web" {
  name            = "lab11-lb"
  security_groups = [aws_security_group.lb.id]
  subnets         = data.aws_subnets.default.ids
}

resource "aws_lb_target_group" "web" {
  name     = "lab11-tg"
  port     = 80
  protocol = "HTTP"
  vpc_id   = data.aws_vpc.default.id
}

resource "aws_lb_listener" "web" {
  load_balancer_arn = aws_lb.web.arn
  port              = 80
  protocol          = "HTTP"

  default_action {
    type             = "forward"
    target_group_arn = aws_lb_target_group.web.arn
  }
}

resource "aws_autoscaling_group" "web" {
  min_size            = 1
  max_size            = 3
  desired_capacity    = 2
  vpc_zone_identifier = data.aws_subnets.default.ids
  target_group_arns   = [aws_lb_target_group.web.arn]
  health_check_type   = "ELB"

  health_check_grace_period = 180

  launch_template {
    id      = aws_launch_template.web.id
    version = aws_launch_template.web.latest_version
  }

  instance_refresh {
    strategy = "Rolling"
  }
}

resource "aws_autoscaling_policy" "cpu" {
  name                   = "lab11-cpu"
  autoscaling_group_name = aws_autoscaling_group.web.name
  policy_type            = "TargetTrackingScaling"

  target_tracking_configuration {
    predefined_metric_specification {
      predefined_metric_type = "ASGAverageCPUUtilization"
    }
    target_value = 60
  }
}

output "url" {
  value = "http://${aws_lb.web.dns_name}"
}
```

**Try:** refresh the URL to see different servers. Terminate one and watch it return.

---

## Lab 12: RDS Database 💰

```hcl
resource "aws_db_instance" "db" {
  identifier        = "lab12-db"
  engine            = "mysql"
  instance_class    = "db.t3.micro"
  allocated_storage = 20
  db_name           = "shop"
  username          = "admin"

  manage_master_user_password = true # AWS keeps the password in Secrets Manager
  publicly_accessible         = false
  storage_encrypted           = true
  backup_retention_period     = 1
  skip_final_snapshot         = true
}

output "endpoint" {
  value = aws_db_instance.db.endpoint
}

output "secret_arn" {
  value = aws_db_instance.db.master_user_secret[0].secret_arn
}
```

Creation takes several minutes. In production, keep the final snapshot and turn on deletion protection.

---

## Lab 13: Serverless (Lambda, API Gateway, DynamoDB)

Add the `archive` provider inside `required_providers` in this lab's `providers.tf`:

```hcl
    archive = {
      source = "hashicorp/archive"
    }
```

`app.py`:

```python
import os
import boto3

table  = boto3.resource("dynamodb").Table(os.environ["TABLE"])


def handler(event, context):
    item= table.update_item(
        Key={"id": "visits"},
        UpdateExpression="ADD n :one",
        ExpressionAttributeValues={":one": 1},
        ReturnValues="UPDATED_NEW",
    )
    return {"statusCode": 200, "body": str(item["Attributes"]["n"])}
```

`main.tf`:

```hcl
resource "aws_dynamodb_table" "visits" {
  name         = "lab13-visits"
  billing_mode = "PAY_PER_REQUEST"
  hash_key     = "id"

  attribute {
    name = "id"
    type = "S"
  }
}

data "archive_file" "app" {
  type        = "zip"
  source_file = "${path.module}/app.py"
  output_path = "${path.module}/app.zip"
}

resource "aws_iam_role" "fn" {
  name = "lab13-fn"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect    = "Allow"
      Principal = { Service = "lambda.amazonaws.com" }
      Action    = "sts:AssumeRole"
    }]
  })
}

resource "aws_iam_role_policy_attachment" "logs" {
  role       = aws_iam_role.fn.name
  policy_arn = "arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole"
}

resource "aws_iam_role_policy" "table" {
  role = aws_iam_role.fn.id

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect   = "Allow"
      Action   = "dynamodb:UpdateItem"
      Resource = aws_dynamodb_table.visits.arn
    }]
  })
}

resource "aws_lambda_function" "app" {
  function_name    = "lab13-app"
  role             = aws_iam_role.fn.arn
  runtime          = "python3.13"
  handler          = "app.handler"
  filename         = data.archive_file.app.output_path
  source_code_hash = data.archive_file.app.output_base64sha256

  environment {
    variables = { TABLE = aws_dynamodb_table.visits.name }
  }
}

resource "aws_apigatewayv2_api" "http" {
  name          = "lab13-api"
  protocol_type = "HTTP"
  target        = aws_lambda_function.app.arn
}

resource "aws_lambda_permission" "api" {
  action        = "lambda:InvokeFunction"
  function_name = aws_lambda_function.app.function_name
  principal     = "apigateway.amazonaws.com"
  source_arn    = "${aws_apigatewayv2_api.http.execution_arn}/*/*"
}

output "url" {
  value = aws_apigatewayv2_api.http.api_endpoint
}
```

---

## Lab 14: Messaging, Schedules, Logs and Alarms

```hcl
variable "email" {
  type = string
}

resource "aws_sns_topic" "alerts" {
  name = "lab14-alerts"
}

resource "aws_sns_topic_subscription" "email" {
  topic_arn = aws_sns_topic.alerts.arn
  protocol  = "email"
  endpoint  = var.email
}

resource "aws_sqs_queue" "dead" {
  name = "lab14-dead"
}

resource "aws_sqs_queue" "jobs" {
  name = "lab14-jobs"

  redrive_policy = jsonencode({
    deadLetterTargetArn = aws_sqs_queue.dead.arn
    maxReceiveCount     = 3
  })
}

resource "aws_cloudwatch_log_group" "app" {
  name              = "/lab14/app"
  retention_in_days = 7
}

resource "aws_cloudwatch_metric_alarm" "queue" {
  alarm_name          = "lab14-queue-backlog"
  namespace           = "AWS/SQS"
  metric_name         = "ApproximateNumberOfMessagesVisible"
  dimensions          = { QueueName = aws_sqs_queue.jobs.name }
  statistic           = "Maximum"
  period              = 60
  evaluation_periods  = 1
  threshold           = 2
  comparison_operator = "GreaterThanThreshold"
  alarm_actions       = [aws_sns_topic.alerts.arn]
}

resource "aws_cloudwatch_event_rule" "daily" {
  name                = "lab14-daily"
  schedule_expression = "rate(1 day)"
}

resource "aws_cloudwatch_event_target" "daily" {
  rule = aws_cloudwatch_event_rule.daily.name
  arn  = aws_sqs_queue.jobs.arn
}

resource "aws_sqs_queue_policy" "events" {
  queue_url = aws_sqs_queue.jobs.id

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect    = "Allow"
      Principal = { Service = "events.amazonaws.com" }
      Action    = "sqs:SendMessage"
      Resource  = aws_sqs_queue.jobs.arn
      Condition = { ArnEquals = { "aws:SourceArn" = aws_cloudwatch_event_rule.daily.arn } }
    }]
  })
}
```

Confirm the email, then send three or more messages to `lab14-jobs` in the console.

---

## Lab 15: CloudFront with a Private S3 Bucket

```hcl
resource "aws_s3_bucket" "site" {
  bucket_prefix = "lab15-site-"
  force_destroy = true
}

resource "aws_s3_object" "index" {
  bucket       = aws_s3_bucket.site.id
  key          = "index.html"
  content      = "<h1>Served by CloudFront</h1>"
  content_type = "text/html"
}

resource "aws_cloudfront_origin_access_control" "site" {
  name                              = "lab15"
  origin_access_control_origin_type = "s3"
  signing_behavior                  = "always"
  signing_protocol                  = "sigv4"
}

data "aws_cloudfront_cache_policy" "cache" {
  name = "Managed-CachingOptimized"
}

resource "aws_cloudfront_distribution" "site" {
  enabled             = true
  default_root_object = "index.html"

  origin {
    domain_name              = aws_s3_bucket.site.bucket_regional_domain_name
    origin_id                = "s3"
    origin_access_control_id = aws_cloudfront_origin_access_control.site.id
  }

  default_cache_behavior {
    target_origin_id       = "s3"
    viewer_protocol_policy = "redirect-to-https"
    allowed_methods        = ["GET", "HEAD"]
    cached_methods         = ["GET", "HEAD"]
    cache_policy_id        = data.aws_cloudfront_cache_policy.cache.id
  }

  restrictions {
    geo_restriction {
      restriction_type = "none"
    }
  }

  viewer_certificate {
    cloudfront_default_certificate = true
  }
}

resource "aws_s3_bucket_policy" "site" {
  bucket = aws_s3_bucket.site.id

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect    = "Allow"
      Principal = { Service = "cloudfront.amazonaws.com" }
      Action    = "s3:GetObject"
      Resource  = "${aws_s3_bucket.site.arn}/*"
      Condition = { StringEquals = { "AWS:SourceArn" = aws_cloudfront_distribution.site.arn } }
    }]
  })
}

output "url" {
  value = "https://${aws_cloudfront_distribution.site.domain_name}"
}
```

A custom domain needs Route 53 and an ACM certificate (in `us-east-1`), plus a domain you own.

---

## Lab 16: Secrets and Encryption

```hcl
resource "aws_kms_key" "app" {
  description             = "lab16"
  deletion_window_in_days = 7
  enable_key_rotation     = true
}

resource "aws_kms_alias" "app" {
  name          = "alias/lab16"
  target_key_id = aws_kms_key.app.key_id
}

# temporary value that is not saved in state
ephemeral "aws_secretsmanager_random_password" "db" {
  password_length = 20
}

resource "aws_secretsmanager_secret" "db" {
  name                    = "lab16-db"
  kms_key_id              = aws_kms_key.app.arn
  recovery_window_in_days = 0
}

resource "aws_secretsmanager_secret_version" "db" {
  secret_id                = aws_secretsmanager_secret.db.id
  secret_string_wo         = ephemeral.aws_secretsmanager_random_password.db.random_password
  secret_string_wo_version = 1
}
```

**Learn:** run `terraform state pull` and confirm the password is not there. Raise `secret_string_wo_version` to set a new one.

---

## Lab 17: Containers with ECR and ECS Fargate 💰

```hcl
data "aws_vpc" "default" {
  default = true
}

data "aws_subnets" "default" {
  filter {
    name   = "vpc-id"
    values = [data.aws_vpc.default.id]
  }
}

resource "aws_ecr_repository" "app" {
  name         = "lab17-app"
  force_delete = true

  image_scanning_configuration {
    scan_on_push = true
  }
}

resource "aws_ecs_cluster" "main" {
  name = "lab17"
}

resource "aws_ecs_task_definition" "web" {
  family                   = "lab17-web"
  requires_compatibilities = ["FARGATE"]
  network_mode             = "awsvpc"
  cpu                      = 256
  memory                   = 512

  container_definitions = jsonencode([{
    name         = "nginx"
    image        = "public.ecr.aws/nginx/nginx:stable"
    portMappings = [{ containerPort = 80 }]
  }])
}

resource "aws_security_group" "web" {
  name = "lab17-web"

  ingress {
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}

resource "aws_ecs_service" "web" {
  name            = "web"
  cluster         = aws_ecs_cluster.main.id
  task_definition = aws_ecs_task_definition.web.arn
  desired_count   = 1
  launch_type     = "FARGATE"

  network_configuration {
    subnets          = data.aws_subnets.default.ids
    security_groups  = [aws_security_group.web.id]
    assign_public_ip = true
  }
}
```

Find the task's public IP in the ECS console and open it.

---

## Lab 18: Kubernetes with EKS 💰💰 (optional)

EKS charges for every hour the cluster exists, plus the servers. It may be restricted on the Free plan. Check current pricing first and destroy it straight after.

```hcl
data "aws_vpc" "default" {
  default = true
}

data "aws_subnets" "default" {
  filter {
    name   = "vpc-id"
    values = [data.aws_vpc.default.id]
  }
}

module "eks" {
  source  = "terraform-aws-modules/eks/aws"
  version = "~> 21.0"

  name       = "lab18"
  vpc_id     = data.aws_vpc.default.id
  subnet_ids = data.aws_subnets.default.ids

  endpoint_public_access                   = true
  enable_cluster_creator_admin_permissions = true

  addons = {
    coredns                = {}
    kube-proxy             = {}
    vpc-cni                = { before_compute = true }
    eks-pod-identity-agent = { before_compute = true }
  }

  eks_managed_node_groups = {
    main = {
      instance_types = ["t3.small"]
      min_size       = 1
      max_size       = 2
      desired_size   = 1
    }
  }
}
```

---

## Lab 19: Import, Move, Remove and Drift

1. Create a bucket by hand in the console.
2. Import it:

```hcl
import {
  to = aws_s3_bucket.old
  id = "your-bucket-name"
}
```

```bash
terraform plan -generate-config-out=generated.tf
terraform apply
```

3. **Rename without rebuilding.** Change `old` to `logs` in `generated.tf`, delete the import block, and add:

```hcl
moved {
  from = aws_s3_bucket.old
  to   = aws_s3_bucket.logs
}
```

4. **Drift.** Add a tag in the console, then run `terraform plan -refresh-only` and `terraform plan`.
5. **Stop managing it, but keep it.** Delete the resource and `moved` blocks, and add:

```hcl
removed {
  from = aws_s3_bucket.logs

  lifecycle {
    destroy = false
  }
}
```

---

## Lab 20: Environments

```hcl
locals {
  sizes = { default = 1, dev = 1, prod = 2 }
}

resource "aws_ssm_parameter" "size" {
  name  = "/lab20/${terraform.workspace}/size"
  type  = "String"
  value = local.sizes[terraform.workspace]
}
```

```bash
terraform workspace new dev
terraform apply
terraform workspace new prod
terraform apply
terraform workspace list
terraform destroy && terraform workspace select dev && terraform destroy
```

Many companies prefer separate folders or state files for each environment, such as `envs/dev` and `envs/prod`, which call the same modules. Try that with Lab 9.

---

## Lab 21: More Than One Region

```hcl
provider "aws" {
  alias  = "us"
  region = "us-east-1"
}

resource "aws_s3_bucket" "india" {
  bucket_prefix = "lab21-in-"
}

resource "aws_s3_bucket" "usa" {
  provider      = aws.us
  bucket_prefix = "lab21-us-"
}
```

The same `alias` method, with `assume_role`, is used to manage several AWS accounts.

---

## Lab 22: Testing and Code Quality

`main.tf`:

```hcl
variable "size" {
  type    = string
  default = "t3.micro"
}

data "aws_ssm_parameter" "ubuntu" {
  name = "/aws/service/canonical/ubuntu/server/24.04/stable/current/amd64/hvm/ebs-gp3/ami-id"
}

resource "aws_instance" "app" {
  ami           = data.aws_ssm_parameter.ubuntu.value
  instance_type = var.size

  lifecycle {
    precondition {
      condition     = startswith(var.size, "t3.")
      error_message = "Only t3 sizes are allowed."
    }

    postcondition {
      condition     = self.public_ip != ""
      error_message = "The server has no public IP."
    }
  }
}

check "running" {
  assert {
    condition     = aws_instance.app.instance_state == "running"
    error_message = "The server is not running."
  }
}
```

`tests/size.tftest.hcl` (fake AWS, creates nothing):

```hcl
mock_provider "aws" {}

run "default_size" {
  command = plan

  assert {
    condition     = aws_instance.app.instance_type == "t3.micro"
    error_message = "Wrong default size."
  }
}

run "large_size_rejected" {
  command = plan

  variables {
    size = "m5.large"
  }

  expect_failures = [aws_instance.app]
}
```

```bash
terraform fmt -check -recursive
terraform validate
terraform test
```

Also install and run **TFLint** (mistakes) and **Trivy** (`trivy config .`, security problems). **terraform-docs** writes documentation for modules.

---

## Lab 23: CI/CD with GitHub Actions

Goal: a pull request shows the plan, and a merge applies it after approval. No AWS keys are stored.

1. Create a GitHub repository.
2. Create the state bucket from Lab 8.
3. In `23-cicd/setup/`, create the login role. Get the prefix with `gh api repos/<owner>/<repo>/actions/oidc/customization/sub --jq .sub_claim_prefix`.

```hcl
variable "sub_prefix" {
  type = string
}

resource "aws_iam_openid_connect_provider" "github" {
  url            = "https://token.actions.githubusercontent.com"
  client_id_list = ["sts.amazonaws.com"]
}

resource "aws_iam_role" "github" {
  name = "lab23-github"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect    = "Allow"
      Principal = { Federated = aws_iam_openid_connect_provider.github.arn }
      Action    = "sts:AssumeRoleWithWebIdentity"
      Condition = {
        StringEquals = {
          "token.actions.githubusercontent.com:aud" = "sts.amazonaws.com"
          "token.actions.githubusercontent.com:sub" = [
            "${var.sub_prefix}:pull_request",
            "${var.sub_prefix}:environment:dev",
          ]
        }
      }
    }]
  })
}

resource "aws_iam_role_policy_attachment" "github" {
  role       = aws_iam_role.github.name
  policy_arn = "arn:aws:iam::aws:policy/AdministratorAccess" # practice only
}

output "role_arn" {
  value = aws_iam_role.github.arn
}
```

Companies use a read-only role for plan and a separate, limited role for apply.

4. In the repository root, put `providers.tf`, a small `main.tf` (such as Lab 2) and a `backend` block like Lab 8 with `key = "lab23/terraform.tfstate"`.
5. In GitHub, add the variable `ROLE_ARN`, and create an environment `dev` with yourself as reviewer, limited to `main`.
6. Add `.github/workflows/terraform.yml`:

```yaml
---
name: Terraform
on:
  pull_request:
  push:
    branches: [main]

permissions:
  id-token: write
  contents: read

jobs:
  plan:
    if: github.event_name == 'pull_request'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: hashicorp/setup-terraform@v3
      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ vars.ROLE_ARN }}
          aws-region: ap-south-1
      - run: terraform fmt -check -recursive
      - run: terraform init
      - run: terraform validate
      - run: terraform plan

  apply:
    if: github.event_name == 'push'
    runs-on: ubuntu-latest
    environment: dev
    steps:
      - uses: actions/checkout@v4
      - uses: hashicorp/setup-terraform@v3
      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ vars.ROLE_ARN }}
          aws-region: ap-south-1
      - run: terraform init
      - run: terraform plan -out=tfplan
      - run: terraform apply tfplan
```

Add `.terraform/`, `*.tfstate*` and `tfplan` to `.gitignore`. Commit `.terraform.lock.hcl`.

---

## Lab 24: Debugging

Use any earlier lab.

| Practice | Command |
|----------|---------|
| Detailed logs | `TF_LOG=DEBUG terraform plan` |
| Save logs | `TF_LOG=DEBUG TF_LOG_PATH=tf.log terraform plan` |
| Change one resource only (emergencies) | `terraform apply -target=aws_instance.web` |
| Skip refresh in large projects | `terraform plan -refresh=false` |
| Read a saved plan as JSON | `terraform plan -out=p && terraform show -json p` |
| Upgrade providers | `terraform init -upgrade` |
| Dependency picture | `terraform graph` |

**Break things on purpose:** use a wrong AMI ID, create a bucket name that already exists, delete a resource in the console. Read the error and fix it.

---

## Lab 25: Team Tools

| Tool | What to try |
|------|-------------|
| HCP Terraform | Free tier: remote runs, shared state, variables, private modules |
| Policy as code | Block public buckets with Sentinel or OPA |
| Terragrunt | Reduce repeated backend and environment settings |
| Atlantis | Run plan and apply from pull request comments |
| Infracost | Show the cost of a change before applying |
| OpenTofu | Open-source alternative that some companies use |

---

## Daily Clean Up

```bash
terraform destroy
```

Then check the AWS Billing page and these consoles for leftovers: EC2, Elastic IPs, volumes, load balancers, NAT gateways, RDS and EKS. Stop or terminate `tf-workstation` when you finish.

## Remember

1. **Read the plan before typing yes.**
2. **Never commit state files or secrets.**
3. **Never edit state by hand.**
4. **Destroy each lab before starting the next.**

## Skill Checklist

You are ready for interviews when you can explain these without notes: state and locking, `count` vs `for_each`, modules, lifecycle rules, import and drift, environments, secrets, and a safe CI/CD flow.
