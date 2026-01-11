# AWS Static Website Project

A highly available and scalable static website deployment on AWS using EC2 instances, Application Load Balancer (ALB), Auto Scaling Group, Route 53, and ACM for SSL/TLS certificates.

## 📋 Overview

This project demonstrates a production-ready static website deployment on AWS with the following features:

- **High Availability**: Multi-AZ deployment across two Availability Zones
- **Scalability**: Auto Scaling Group automatically adjusts EC2 instances based on demand
- **Load Balancing**: Application Load Balancer distributes traffic across multiple EC2 instances
- **Security**: Private subnets for web servers, NAT Gateways for outbound access, Bastion Host for secure access
- **HTTPS Support**: SSL/TLS certificates managed through AWS Certificate Manager
- **DNS Management**: Route 53 for domain name resolution

## 🏗️ Architecture

The architecture consists of:

### Core Components

1. **VPC (Virtual Private Cloud)**
   - Multi-AZ setup (Availability Zone a & b)
   - Public subnets for ALB, NAT Gateways, and Bastion Host
   - Private subnets for EC2 web servers (App layer)
   - Private subnets for data layer (reserved for databases)

2. **Application Load Balancer (ALB)**
   - Deployed across public subnets in both AZs
   - Distributes incoming traffic to EC2 instances
   - Integrated with ACM for HTTPS termination

3. **EC2 Web Servers**
   - Host static website content using Apache HTTP Server
   - Deployed in private subnets for enhanced security
   - Managed by Auto Scaling Group

4. **Auto Scaling Group**
   - Automatically scales EC2 instances based on demand
   - Replaces unhealthy instances
   - Ensures high availability and elasticity

5. **Amazon S3**
   - Stores static website files (zip archive)
   - EC2 instances download content during bootstrap

6. **AWS Certificate Manager (ACM)**
   - Manages SSL/TLS certificates for HTTPS
   - Integrated with ALB

7. **Route 53**
   - DNS service for domain name resolution
   - Routes user traffic to the ALB

8. **NAT Gateways**
   - Enables outbound internet access for EC2 instances in private subnets
   - One per Availability Zone

9. **Bastion Host**
   - Secure entry point for SSH access to private EC2 instances
   - Located in public subnet

## 📁 Project Structure

```
aws-static-website-project/
│
├── README.md                          # Project documentation
├── architecture/
│   └── reference architecture.png     # Architecture diagram
├── user-data/
│   └── webserver-userdata.sh          # EC2 bootstrap script
├── screenshots/                        # AWS console screenshots
│   ├── vpc.png                        # VPC configuration
│   ├── alb.png                        # Application Load Balancer
│   ├── target-group-healthy.png       # Target group health checks
│   ├── https-working.png              # HTTPS configuration
│   ├── Route53.png                    # Route 53 DNS setup
│   ├── security-group.png             # Security group rules
│   ├── Auto-scaling.png               # Auto Scaling Group
│   └── acm.png                        # Certificate Manager
└── asset/                              # Project assets
```

## 🚀 Prerequisites

Before deploying this infrastructure, ensure you have:

- AWS Account with appropriate permissions
- AWS CLI configured with credentials
- Terraform or CloudFormation (if using IaC) OR AWS Console access
- An S3 bucket with your static website files (zip archive)
- A registered domain name (for Route 53 and ACM)
- Basic knowledge of AWS services (VPC, EC2, ALB, Route 53)

## 🔧 Deployment Steps

### 1. Prepare S3 Bucket

Upload your static website files to an S3 bucket:
- Create an S3 bucket (e.g., `dev-techmax-app-webfiles1`)
- Upload your website files as a zip archive (e.g., `techmax.zip`)

### 2. Configure User Data Script

Update the `user-data/webserver-userdata.sh` script with your S3 bucket URI:

```bash
export S3_URI="s3://your-bucket-name/your-website.zip"
```

### 3. Create VPC and Networking

- Create a VPC with CIDR block
- Create public and private subnets in at least 2 Availability Zones
- Create Internet Gateway and attach to VPC
- Create NAT Gateways in public subnets
- Update route tables for public and private subnets

### 4. Configure Security Groups

- **ALB Security Group**: Allow inbound HTTP (80) and HTTPS (443) from internet
- **EC2 Security Group**: Allow inbound HTTP (80) and HTTPS (443) from ALB security group
- **Bastion Security Group**: Allow inbound SSH (22) from your IP

### 5. Launch EC2 Instances

- Use the user-data script to bootstrap instances
- Deploy instances in private subnets
- Attach IAM role with S3 read permissions
- Configure Auto Scaling Group with desired capacity

### 6. Set Up Application Load Balancer

- Create ALB in public subnets across multiple AZs
- Configure target group pointing to EC2 instances
- Set up health checks
- Configure listener rules for HTTP and HTTPS

### 7. Configure SSL/TLS Certificate

- Request certificate in AWS Certificate Manager
- Validate domain ownership
- Attach certificate to ALB HTTPS listener

### 8. Configure Route 53

- Create hosted zone for your domain
- Create A record (alias) pointing to ALB
- Update nameservers at your domain registrar

## 📸 Screenshots

The `screenshots/` directory contains visual documentation of:
- VPC configuration and subnets
- Application Load Balancer setup
- Target group health status
- HTTPS/SSL certificate configuration
- Route 53 DNS records
- Security group rules
- Auto Scaling Group configuration
- Certificate Manager setup

## 🔍 Troubleshooting

Common issues include:
- EC2 instances not receiving traffic from ALB
- Health check failures
- SSL certificate validation issues
- S3 access permissions
- Security group misconfigurations

## 🔐 Security Considerations

- EC2 instances are deployed in private subnets
- Only ALB is accessible from the internet
- NAT Gateways provide secure outbound access
- Bastion Host provides controlled SSH access
- Security groups follow least privilege principle
- HTTPS is enforced for secure communication

## 📝 Notes

- Ensure IAM roles have appropriate permissions for S3 access
- Monitor Auto Scaling Group metrics for optimal performance
- Regularly update EC2 instances and apply security patches
- Consider implementing CloudWatch alarms for monitoring

## 📚 AWS Services Used

- **EC2**: Compute instances for hosting web servers
- **VPC**: Network isolation and segmentation
- **Application Load Balancer**: Traffic distribution
- **Auto Scaling**: Automatic scaling of EC2 instances
- **Route 53**: DNS management
- **ACM**: SSL/TLS certificate management
- **S3**: Static file storage
- **IAM**: Access control and permissions
- **CloudWatch**: Monitoring and logging

## 🤝 Contributing

This is a reference implementation for deploying static websites on AWS. Feel free to adapt it to your specific requirements.

## 📄 License

This project is provided as-is for educational and reference purposes.
