# Securely Deploying Resources in a VPC using CloudFormation

## Introduction

This project demonstrates how to securely create and deploy resources in an
AWS Virtual Private Cloud (VPC) using an **AWS CloudFormation
template**. The VPC spans two Availability Zones (AZs) with both
**public** and **private subnets**, an **Internet Gateway (IGW)**, a
**NAT Gateway** with an Elastic IP, route tables, security groups, and
EC2 instances.\
Access to instances is secured via **AWS Systems Manager Session Manager
(SSM)** instead of SSH.

------------------------------------------------------------------------

## Architecture

![VPC Diagram](./docs/vpc_diagram.png)\

------------------------------------------------------------------------

## Deployment Instructions

### 1. Prerequisites

-   AWS Account with permissions to create VPC, EC2, IAM, and SSM
    resources
-   AWS CLI or access to the AWS Management Console
-   CloudFormation template file: `infra.yaml`

### 2. Deploy the Stack

Using AWS CLI:

``` bash
aws cloudformation create-stack \  
--stack-name vpc-ssm-stack \   
--template-body file://infra.yaml \  
--capabilities CAPABILITY_NAMED_IAM \  
--parameters ParameterKey=FullName,ParameterValue="Your Full Name"
```

> ⚠️ By default, SSH key pairs are **not required**. All access is
> through Session Manager.

Wait until the stack reaches `CREATE_COMPLETE`.

### 3. Verify Resources

-   Go to the **CloudFormation Outputs** tab:
    -   Copy the **WebServerURL** and open in your browser. You should
        see a page with your **full name**.

------------------------------------------------------------------------

## Tasks

Perform the following tasks:

1.  **Access the web server**\
    Open the Web Server URL in a browser.

2.  **Ping private server from the web server**

    -   Start **Session Manager** → connect to the **Web Server**\
    

    ``` bash
    ping -c 4 <Private_Instance_IP>
    ```

3.  **Ping Google.com from the web server**

    ``` bash
    ping -c 4 google.com
    ```

4.  **Ping the web server from the private server**

    -   Start **Session Manager** → connect to the **Private Instance**\


    ``` bash
    ping -c 4 <Web_Server_Private_IP>
    ```

5.  **Ping Amazon.com from the private server**

    ``` bash
    ping -c 4 amazon.com
    ```

## Cleanup

To avoid charges:

``` bash
aws cloudformation delete-stack --stack-name vpc-ssm-stack
```

This will remove all created resources including the VPC, subnets, NAT
Gateway, and EC2 instances.

------------------------------------------------------------------------
