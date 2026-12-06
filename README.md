# Secure Website Hosting on AWS

A mini project demonstrating how to host a website on **Amazon EC2 (Amazon Linux 2023)**, route traffic through an **Application Load Balancer**, connect a custom domain using **Amazon Route 53**, and enable HTTPS with **AWS Certificate Manager (ACM)**.

**Domain used:** `cloudzyra.in` and `www.cloudzyra.in`  
**AWS Region:** Asia Pacific (Hyderabad) — `ap-south-2`

## Architecture

![AWS secure website hosting architecture](architecture/aws-architecture.png)

> Add the architecture diagram image to `architecture/aws-architecture.png` to display it here.

## AWS services and technologies

| Service / technology | Purpose |
|---|---|
| Amazon EC2 | Hosts the website |
| Amazon Linux 2023 | EC2 operating system |
| Apache HTTP Server | Serves the HTML website |
| Application Load Balancer (ALB) | Receives and routes incoming web traffic |
| Target Group | Registers the EC2 instance and performs health checks |
| Amazon Route 53 | Public DNS hosted zone and Alias A record |
| AWS Certificate Manager (ACM) | Provides the SSL/TLS certificate |
| HTTPS | Encrypts browser-to-load-balancer traffic |

## Implementation overview

1. Launch an EC2 instance using Amazon Linux 2023.
2. Install and start Apache.
3. Create a sample website in `/var/www/html/index.html`.
4. Create an ALB security group and restrict the EC2 HTTP rule to traffic from that security group.
5. Create the `web-tg` target group on HTTP port 80 and register the EC2 instance.
6. Create the internet-facing `web-alb` and forward HTTP traffic to `web-tg`.
7. Create or use a Route 53 public hosted zone for `cloudzyra.in`.
8. Create Alias A records pointing the domain names to the ALB.
9. Request an ACM public certificate for `cloudzyra.in` and `www.cloudzyra.in`, and complete DNS validation using Route 53 CNAME records.
10. Add an HTTPS listener on port 443 using the issued ACM certificate.
11. Configure the HTTP listener on port 80 to redirect to HTTPS using HTTP 301.
12. Verify the domain, certificate, target health, and HTTP-to-HTTPS redirect.

## Apache setup commands

```bash
sudo dnf update -y
sudo dnf install httpd -y
sudo systemctl start httpd
sudo systemctl enable httpd
sudo systemctl status httpd
```

Place the website file at:

```text
/var/www/html/index.html
```

## Verification

- Apache service is running.
- The EC2 instance is registered as a healthy target in `web-tg`.
- The ALB DNS name serves the website.
- Route 53 resolves the domain to the ALB.
- ACM certificate status is **Issued**.
- `https://cloudzyra.in` and `https://www.cloudzyra.in` load securely.
- HTTP requests redirect to HTTPS.

## Repository contents

```text
.
├── README.md
├── architecture/
│   └── aws-architecture.png
├── documentation/
│   └── project-documentation.pdf
└── website/
    └── index.html
```

## Notes

- The ACM certificate must be requested in the same AWS Region as the Application Load Balancer.
- The EC2 security group should allow HTTP port 80 from the ALB security group rather than from the entire internet.
- An ALB deployed across multiple Availability Zones does not by itself make a single-EC2 backend highly available. A second EC2 target in another Availability Zone would be a possible enhancement.
- If the AWS resources have been deleted after testing, describe this as a completed project demonstration and do not imply that the website is currently hosted/live.

## Author

Rahul T Remanan
