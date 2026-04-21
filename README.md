# Raul Shodmonbekov - DevOps Engineer Website

A Terraform-based Infrastructure-as-Code project to deploy a professional resume website on AWS S3 with automated CI/CD integration.

## Project Overview

This project uses **Terraform** to provision and manage cloud infrastructure on **AWS**, specifically:
- **S3 Bucket** for static website hosting
- **Bucket Policies** for public access
- **Website Configuration** with custom error handling
- **Automatic File Upload** (HTML, CSS, Images)

## Architecture

```
┌─────────────────┐
│   AWS S3        │
│   (Static Site) │
│                 │
│ ├─ index.html   │
│ ├─ error.html   │
│ └─ CVphoto.jpg  │
└─────────────────┘
```

## Prerequisites

Before deploying, ensure you have:

- **Terraform** (v1.0+) - [Install Terraform](https://www.terraform.io/downloads.html)
- **AWS CLI** - [Install AWS CLI](https://aws.amazon.com/cli/)
- **AWS Account** with appropriate IAM permissions
- **AWS Credentials** configured locally (`~/.aws/credentials`)

### AWS IAM Permissions Required

Your AWS user needs permissions for:
- `s3:CreateBucket`
- `s3:ListBucket`
- `s3:PutObject`
- `s3:PutBucketPolicy`
- `s3:PutBucketWebsite`
- `s3:PutBucketAcl`
- `s3:PutBucketOwnershipControls`
- `s3:PutPublicAccessBlock`

## Project Structure

```
mywebsite/
├── README.md                          # This file
├── main.tf                            # Main Terraform configuration
├── provider.tf                        # AWS provider configuration
├── variable.tf                        # Input variables
├── output.tf                          # Output values
├── terraform.tfstate                  # Terraform state file (auto-generated)
├── terraform.tfstate.backup           # Terraform state backup (auto-generated)
│
├── index.html                         # Resume website (main page)
├── error.html                         # Custom error page (404)
└── CVphoto.jpeg                       # Profile photo
```

## Configuration Files

### `provider.tf`
Configures AWS provider and region:
```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region = "us-east-1"  # Change as needed
}
```

### `variable.tf`
Defines input variables:
- `bucketname` - S3 bucket name (must be globally unique)

### `main.tf`
Contains AWS resources:
- S3 Bucket creation
- Bucket ownership controls
- Public access configuration
- Bucket ACL settings
- File uploads (HTML, images)
- Website configuration

### `output.tf`
Exports website endpoint URL

## Deployment Instructions

### 1. Clone/Initialize the Project
```bash
cd /home/student/aws/mywebsite
```

### 2. Initialize Terraform
```bash
terraform init
```

### 3. Review the Plan
```bash
terraform plan
```

This shows all resources that will be created.

### 4. Deploy Infrastructure
```bash
terraform apply
```

Or for automatic approval without prompts:
```bash
terraform apply -auto-approve
```

### 5. Access Your Website
Once deployment is complete, Terraform will output the website endpoint. Visit the URL in your browser to see your resume.

## Common Issues & Solutions

### Issue: S3 Bucket Already Exists
**Error:** `BucketAlreadyExists: The requested bucket name is not available`

**Solution:** S3 bucket names are globally unique. Change the bucket name in `variable.tf`:
```hcl
variable "bucketname" {
  default = "myterraformbucket-unique-name-123"
}
```

### Issue: Permission Denied
**Error:** `AccessDenied: User is not authorized to perform`

**Solution:** Ensure your AWS IAM user has the required S3 permissions (see Prerequisites section).

### Issue: File Not Found
**Error:** `No such file or directory: index.html`

**Solution:** Ensure all HTML and image files are in the same directory as Terraform files.

## Updating the Website

To update website content:

1. **Edit HTML files** (`index.html`, `error.html`)
2. **Run Terraform again:**
   ```bash
   terraform apply -auto-approve
   ```

Terraform will automatically upload the updated files to S3.

## Cleanup & Destroy

To remove all AWS resources created by this project:

```bash
terraform destroy
```

Or with automatic approval:
```bash
terraform destroy -auto-approve
```

⚠️ **Warning:** This will delete the S3 bucket and all uploaded files. Use with caution!

## Terraform State

- **terraform.tfstate** - Tracks the current infrastructure state
- **terraform.tfstate.backup** - Previous version backup

⚠️ **Important:** Keep state files secure. For production, consider:
- Using remote state (S3 backend)
- Enabling state locking
- Restricting access to state files



### Change AWS Region
Edit `provider.tf`:
```hcl
provider "aws" {
  region = "eu-west-1"  # Change to your preferred region
}
```

### Change Bucket Name
Edit `variable.tf`:
```hcl
variable "bucketname" {
  default = "your-unique-bucket-name"
}
```

### Update Website Content
Edit the HTML files directly:
- `index.html` - Main resume page
- `error.html` - Error page for 404s
- `CVphoto.jpeg` - Profile photo

## Resources Created

| Resource | Type | Purpose |
|----------|------|---------|
| `aws_s3_bucket.mybucket` | S3 Bucket | Static website storage |
| `aws_s3_bucket_ownership_controls` | Bucket Control | ACL ownership settings |
| `aws_s3_bucket_public_access_block` | Access Block | Allow public read access |
| `aws_s3_bucket_acl` | Bucket ACL | Set public-read ACL |
| `aws_s3_bucket_object` (index) | S3 Object | index.html upload |
| `aws_s3_bucket_object` (error) | S3 Object | error.html upload |
| `aws_s3_bucket_object` (photo) | S3 Object | CVphoto.jpeg upload |
| `aws_s3_bucket_website_configuration` | Website Config | Static site hosting |

## Best Practices

✅ **Version Control:** Commit Terraform files to Git  
✅ **State Management:** Use remote backends for team collaboration  
✅ **Testing:** Run `terraform plan` before applying changes  
✅ **Documentation:** Keep this README updated  
✅ **Security:** Never commit AWS credentials  
✅ **Naming:** Use descriptive resource names  
✅ **Tagging:** Add tags for cost tracking and organization  

## Outputs

After successful deployment, Terraform provides:

```
websiteendpoint = "myterraformbucket-xyz.s3.amazonaws.com"
```

Use this URL to access your website.

## Support & Troubleshooting

### Check Terraform Status
```bash
terraform state list      # List all managed resources
terraform state show      # Show resource details
terraform refresh         # Refresh state from AWS
```

### View Logs
```bash
terraform apply -auto-approve -lock=false
```

### Additional Help
- [Terraform AWS S3 Documentation](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/s3_bucket)
- [AWS S3 Static Website Hosting](https://docs.aws.amazon.com/AmazonS3/latest/userguide/WebsiteHosting.html)
- [Terraform Documentation](https://www.terraform.io/docs)

## License

This project is open source and available under the MIT License.

## Author

**Raul Shodmonbekov**  
DevOps Engineer  


