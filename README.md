# oddball-code-challenge-repo-1760791964399-smith-devops-engineer

# Coding Challenge

## Problem Description
Hello Jane, as a candidate for the DevOps Engineer position, we have prepared a challenge that reflects the responsibilities and skills required for this role at a senior level. The challenge will test your ability to manage cloud infrastructure, automate deployments, and implement security best practices using AWS and Terraform.

## Requirements
- You are required to create a Terraform configuration that defines an AWS infrastructure setup including an EC2 instance, a security group, and an S3 bucket.
- Implement a CI/CD pipeline using Jenkins to automate the deployment of a simple web application on the EC2 instance.
- Ensure that the necessary IAM roles and policies are correctly configured to adhere to security best practices.

## Technical Specifications  
- Terraform version: 1.0 or higher
- AWS account with appropriate permissions
- Jenkins installed and configured
- The challenge should be completable in 90 minutes.

## Starter Files

### File 1: `main.tf`
```hcl
provider "aws" {
  region = "us-west-2"
}

resource "aws_instance" "web" {
  ami           = "ami-0c55b159cbfafe1f0"
  instance_type = "t2.micro"

  tags = {
    Name = "WebServer"
  }
}

resource "aws_security_group" "allow_http" {
  name        = "allow_http"
  description = "Allow HTTP traffic"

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

resource "aws_s3_bucket" "example" {
  bucket = "my-unique-bucket-name"
  acl    = "private"
}
```

### File 2: `Jenkinsfile`  
```groovy
pipeline {
    agent any 
    stages {
        stage('Build') {
            steps {
                sh 'echo Building the application...'
                sh 'mkdir build && cp -r src/* build/'
            }
        }
        stage('Deploy') {
            steps {
                sh 'echo Deploying to AWS...'
                // Intentionally left out AWS CLI command for deployment
            }
        }
    }
    post {
        success {
            echo 'Deployment completed successfully!'
        }
        failure {
            echo 'Deployment failed!'
        }
    }
}
```

### File 3: `variables.tf` (if applicable)
```hcl
variable "region" {
  description = "The AWS region to deploy resources"
  type        = string
  default     = "us-east-1"
}

variable "instance_type" {
  description = "EC2 instance type"
  type        = string
  default     = "t2.micro"
}

// Intentional error in description
variable "bucket" {
  description = "The name of the S3 bucket"
  type        = string
  default     = "my-unique-bucket-name"
}
```

## Sample Data (if applicable)
You may use the following sample data for your web application:
```plaintext
Name, Description
App1, This is a sample application.
App2, This is another example application.
```

## Evaluation Criteria
- Correctness of the Terraform configuration and its ability to provision the specified resources.
- Functionality of the Jenkins pipeline for CI/CD.
- Adherence to security best practices in the IAM roles and permissions.
- Code readability and organization.

## Submission Instructions
Please submit your completed files in a single ZIP archive, ensuring that they include `main.tf`, `Jenkinsfile`, and optionally `variables.tf`. The files should be named exactly as specified above.