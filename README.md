# AWS Static Website: S3 + CI/CD, and a Private EC2 Web Server behind an ALB

Cloud Computing course project (Bahçeşehir University) in two parts:

1. **S3 static website with continuous deployment.** Every push to `main` triggers a GitHub Actions workflow that authenticates to AWS and syncs the site to an S3 bucket.
2. **The same site served from a private EC2 instance** inside a custom VPC (public/private subnets across two Availability Zones, NAT gateways), reachable only through an internet-facing Application Load Balancer.

## Part 1: S3 static hosting with CI/CD

### Architecture

```
Developer ──git push──► GitHub (main)
                           │
                           ▼
                 GitHub Actions workflow
                 1. checkout repository
                 2. configure AWS credentials (from encrypted GitHub Secrets)
                 3. aws s3 sync → bucket (with --delete)
                           │
                           ▼
              Amazon S3 bucket (static website hosting)
                           │
                           ▼
                     Users' browsers
```

### How the pipeline works

The workflow lives in [`.github/workflows/deploy-to-s3.yml`](.github/workflows/deploy-to-s3.yml):

- **Trigger:** push to the `main` branch
- **Authentication:** `aws-actions/configure-aws-credentials@v4`, reading `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` from **GitHub Secrets**. No credentials are stored in the code or the commit history
- **Deployment:** `aws s3 sync . s3://<bucket> --delete --exclude ".git/*" --exclude ".github/*"`. `--delete` removes files from the bucket that were deleted from the repo, so the bucket always mirrors `main`
- **Hosting:** S3 static website hosting serves `index.html` over the bucket's website endpoint

## Part 2: Private web server behind an Application Load Balancer

```mermaid
flowchart TB
    U[Users] -->|HTTP :80| ALB
    subgraph VPC["Custom VPC 10.0.0.0/16"]
        IGW[Internet Gateway]
        subgraph AZa["us-east-1a"]
            PubA[Public subnet<br/>NAT Gateway]
            PrivA[Private subnet<br/>EC2 web server<br/>Apache, no public IP]
        end
        subgraph AZb["us-east-1b"]
            PubB[Public subnet<br/>NAT Gateway]
            PrivB[Private subnet]
        end
        ALB[Application Load Balancer<br/>internet-facing, both public subnets]
    end
    IGW --- ALB
    ALB -->|target group, health check on /| PrivA
    PrivA -->|outbound only| PubA
```

**Network**
- Custom VPC (`10.0.0.0/16`) with **4 subnets** (2 public, 2 private) across **2 Availability Zones**
- Internet Gateway for the public subnets; **one NAT Gateway per AZ** so private subnets keep outbound internet access even if one AZ fails
- Public route table: `0.0.0.0/0 → IGW`. Each private route table: `0.0.0.0/0 → NAT Gateway in its own AZ`

**Compute and load balancing**
- EC2 instance (Amazon Linux 2023, t3.micro) in a **private subnet with no public IP**
- A **user data script** installs Apache (`httpd`) at boot and pulls the website content into `/var/www/html`
- Internet-facing **ALB** on HTTP :80 in both public subnets, forwarding to a target group with **HTTP health checks** on `/`

**Security: security group chaining**
| Security group | Inbound rule | Effect |
|---|---|---|
| `alb-sg` | HTTP 80 from `0.0.0.0/0` | Only the load balancer is public |
| `ec2-sg` | HTTP 80 **only from `alb-sg`** | The web server cannot be reached directly from the internet |

## Tech stack

Amazon S3 · VPC · EC2 · Application Load Balancer · NAT Gateway · Security Groups · IAM · AWS CLI · GitHub Actions · Apache · HTML5 · CSS3 · JavaScript · Bootstrap

## Repository structure

```
├── .github/workflows/deploy-to-s3.yml   # CI/CD pipeline
├── index.html                           # site entry point
├── homepage.css / homepage.js           # styles and cart logic
└── images/                              # product and banner images
```

## Reproduce Part 1

1. Create an S3 bucket and enable **static website hosting** (index document: `index.html`); allow public read access to objects with a bucket policy
2. Create an IAM user (or role) limited to `s3:ListBucket`, `s3:PutObject` and `s3:DeleteObject` on that bucket
3. Add `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` as repository secrets
4. Change the bucket name and region in the workflow, then push to `main`

## Security notes and improvements

What this project already does right:
- Credentials live only in GitHub Secrets and are never committed
- The pipeline excludes `.git/` and `.github/` from the upload

What I would improve in a production setup:
- **Replace long-lived access keys with GitHub OIDC** (`role-to-assume`), so the workflow gets short-lived credentials and no keys exist to leak
- Apply **least-privilege IAM** scoped to the single bucket
- Serve the site through **CloudFront with HTTPS** and keep the bucket private (Origin Access Control) instead of a public website endpoint
- Exclude non-site files such as `README.md` from the sync

## Status

Both parts ran in a course lab account, so the original endpoints may no longer be online. The workflow and code are kept here as a reference implementation.

## Author

**Ahmad Saeedy** · [LinkedIn](https://www.linkedin.com/in/ahmad-saeedy) · [GitHub](https://github.com/ahmad04-hub)
