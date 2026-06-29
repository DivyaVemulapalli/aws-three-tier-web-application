
# AWS Three-Tier Web Application

## Project Overview

This project demonstrates the deployment of a scalable and highly available three-tier web application architecture on AWS.

The application follows a classic three-tier design:

* **Presentation Tier:** Application Load Balancer (ALB)
* **Application Tier:** EC2 instances running a Node.js application
* **Database Tier:** Amazon RDS MySQL database

The infrastructure is designed to provide scalability, availability, and separation of concerns.

---

## Architecture

```text
User
  ↓
Application Load Balancer (ALB)
  ↓
Auto Scaling Group (EC2 Instances)
  ↓
Node.js Application
  ↓
Amazon RDS MySQL Database
```

---

## AWS Services Used

* Amazon EC2
* Auto Scaling Group (ASG)
* Application Load Balancer (ALB)
* Amazon RDS (MySQL)
* Amazon VPC
* Internet Gateway
* NAT Gateway
* Security Groups
* IAM
* Amazon CloudWatch

---

## Features

* Highly available architecture across multiple Availability Zones.
* Automatic scaling using EC2 Auto Scaling.
* Load balancing using Application Load Balancer.
* Backend developed using Node.js and Express.js.
* Database hosted on Amazon RDS MySQL.
* Secure network configuration using VPC and Security Groups.

---

## Project Workflow

1. User sends a request to the Application Load Balancer.
2. ALB forwards traffic to EC2 instances.
3. Node.js application processes the request.
4. Application communicates with Amazon RDS.
5. Data is retrieved from the database and returned to the user.

---

## Backend API Example

### Endpoint

```http
GET /
```

### Sample Response

```json
[
  {
    "id": 1,
    "name": "Divya",
    "role": "Cloud Engineer"
  }
]
```

---

## screenshots



* Architecture Diagram
* EC2 Instances Running
* Application Load Balancer
* Target Group Health Status
* Auto Scaling Group
* Amazon RDS Dashboard
* Backend API Output

---

## Future Enhancements

* Deploy application using Docker containers.
* Implement CI/CD using GitHub Actions or AWS CodePipeline.
* Add HTTPS using AWS Certificate Manager.
* Monitor infrastructure using CloudWatch dashboards.

---

## Author

**Divya Vemulapalli**


