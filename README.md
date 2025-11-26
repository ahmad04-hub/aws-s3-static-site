# AWS S3 Static Website with CI/CD (GitHub Actions)

A static e-commerce website hosted on **Amazon S3** with **continuous deployment**: every push to `main` triggers a GitHub Actions workflow that authenticates to AWS and syncs the site to the S3 bucket. Built as part of a Cloud Computing course project at Bahçeşehir University.

## Architecture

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

## How the pipeline works

The workflow lives in [`.github/workflows/deploy-to-s3.yml`](.github/workflows/deploy-to-s3.yml):

- **Trigger:** push to the `main` branch
- **Authentication:** `aws-actions/configure-aws-credentials@v4`, reading `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` from **GitHub Secrets**. No credentials are stored in the code or the commit history
- **Deployment:** `aws s3 sync . s3://<bucket> --delete --exclude ".git/*" --exclude ".github/*"`. `--delete` removes files from the bucket that were deleted from the repo, so the bucket always mirrors `main`
- **Hosting:** S3 static website hosting serves `index.html` over the bucket's website endpoint

## Tech stack

Amazon S3 · AWS CLI · IAM · GitHub Actions · HTML5 · CSS3 · JavaScript · Bootstrap

## Repository structure

```
├── .github/workflows/deploy-to-s3.yml   # CI/CD pipeline
├── index.html                           # site entry point
├── homepage.css / homepage.js           # styles and cart logic
└── images/                              # product and banner images
```

## Reproduce it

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

The site was hosted in a course lab account, so the original S3 endpoint may no longer be online. The workflow and code are kept here as a reference implementation.

## Author

**Ahmad Saeedy** · [LinkedIn](https://www.linkedin.com/in/ahmad-saeedy) · [GitHub](https://github.com/ahmad04-hub)
