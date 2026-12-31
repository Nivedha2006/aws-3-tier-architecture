# AWS Three-Tier Web Application

A streetwear website deployed on AWS in the Mumbai region (ap-south-1), with separate web, application and database tiers.

![Architecture diagram](architecture-3d.png)

## Services and tools

| Area | Used |
|---|---|
| Networking | VPC (/16), 2 public and 4 private subnets, 2 Availability Zones, Internet Gateway, NAT Gateway |
| Compute | Amazon EC2 (web server and app server) |
| Load balancing | 2 internet-facing load balancers with target groups |
| Database | Amazon RDS for MySQL (Single-AZ) |
| Security | Security group rules |
| Software | Apache, HTML, CSS, JavaScript, Python (Flask), MySQL commands |

## Request flow

1. The user's request enters the VPC through the Internet Gateway.
2. The frontend load balancer forwards it to the Apache web server.
3. The backend load balancer forwards application traffic to the Flask app server.
4. The app tier works with the MySQL database on RDS.

## Build steps

1. Created the VPC and subnets across two Availability Zones.
2. Added the Internet Gateway and NAT Gateway.
3. Configured security group rules.
4. Launched the web and app servers on EC2.
5. Created the RDS MySQL database and ran MySQL commands.
6. Hosted the HTML, CSS and JavaScript files with Apache.
7. Added the Python Flask code on the app server.
8. Created the target groups and load balancers.

## Challenges and fixes

| Problem | Fix |
|---|---|
| SSH from web server to app server was denied | The app server used the PuTTY key pair, so I used that key in PEM format |
| `mysql` package not found on Amazon Linux 2023 | Installed the MariaDB client |
| Apache was inactive | Started and enabled `httpd` |
| Website files did not appear | Copied them to `/var/www/html` |
| CSS did not load | Corrected the stylesheet file name |
| Load balancer returned 503 | Corrected the target group configuration |

## Possible improvements

- Make the backend load balancer internal.
- Add HTTPS.
- Run web and app servers in both Availability Zones with Auto Scaling.
- Use Multi-AZ for RDS.

## Screenshots

### VPC
![VPC](screenshots/vpc.png)

### Load balancers
![Load balancers](screenshots/load-balancer.png)

### EC2 instances
![EC2 instances](screenshots/ec2.png)

### RDS database
![RDS database](screenshots/database.png)

### Route 53 hosted zone
![Route 53 hosted zone](screenshots/hosted-zone.png)

### Website output
![Website output](screenshots/output.png)

> All AWS resources were deleted after testing to avoid costs.
