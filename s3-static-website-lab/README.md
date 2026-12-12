# Hosting a Website on Amazon S3 with a Locked-Down Bucket Policy

I put a small café website into an Amazon S3 bucket, turned off the account-level block on public access, and then used a bucket policy so only my own IP address could open the site. Anyone else gets `AccessDenied`.

![Architecture](images/00-architecture.png)

**What this shows:** S3 buckets and objects, Block Public Access, bucket policies, the AWS CLI, Boto3 (Python), Cloud9, and testing access from two different places.

## Environment

| Item | Detail |
|---|---|
| Where | Temporary AWS Academy lab account, provided by the AWS re/Start program (not my personal account) |
| Date | 11 December 2024 |
| Region | US East (N. Virginia), `us-east-1` |
| Tools | AWS Cloud9, AWS CLI 2.21.0, Python 3.12.6, Boto3 1.35.78 |
| Website | A sample café site supplied by the course (`code.zip`) |
| Bucket | `mo-2024-12-11-s3site` |

The website files and the starter scripts came from the course. The steps, the testing and the notes are mine.

## What I did

### 1. Opened Cloud9 and got the tools ready
I opened my Cloud9 environment, which is the terminal and editor I used for the whole lab.

![Cloud9 environment](images/01-cloud9-open.png)

I installed Boto3 (the AWS library for Python), downloaded the course files and unzipped them.

```bash
sudo pip install boto3
wget <course link>/code.zip
unzip code.zip
aws --version
```

![Install Boto3](images/02-install-boto3.png)
![Download and unzip](images/03-download-and-unzip.png)
![AWS CLI version](images/04-aws-cli-version.png)

### 2. Created the bucket
I created the bucket from the command line, in `us-east-1`.

```bash
aws s3api create-bucket --bucket mo-2024-12-11-s3site --region us-east-1
```

It returned the bucket location, and the bucket then showed in the S3 console.

![Bucket created](images/05-bucket-created.png)
![Bucket in the console](images/06-bucket-in-console.png)

### 3. Changed Block Public Access
New buckets block public access by default (**Block all public access: On**). A bucket policy cannot allow anything until that is changed, so I edited the setting.

![Block Public Access on](images/07-block-public-access-on.png)

I unticked "Block all public access" and left three of the four boxes ticked. The one left unticked is the one about new public bucket or access point policies, because that is what lets my policy take effect.

![Edit Block Public Access](images/08-edit-block-public-access.png)
![Setting saved](images/09-confirm-block-change.png)

### 4. Applied the bucket policy
The course gave me a Python script, `permissions.py`. It opens the policy file `website_security_policy.json` and sends it to S3 with Boto3:

```python
S3API.put_bucket_policy(Bucket=bucket_name, Policy=policy_file.read())
```

I created the policy file in Cloud9, pointed the script at my bucket name, and ran it. It printed `DONE`.

```bash
cd python_3
python3 permissions.py
```

![Policy file created](images/10-policy-file-created.png)
![permissions.py](images/11-permissions-script.png)
![Script finished](images/12-permissions-done.png)

**Gap in my evidence:** the screenshot of the policy file is empty, so I have no picture of the policy text. From the lab instructions, the policy allows reading only from my IP address and blocks one file, `report.html`, unless it is opened with a temporary signed link. I did not test the `report.html` rule.

### 5. Uploaded the website
I copied the site into the bucket. The `--cache-control "max-age=0"` option tells browsers not to keep an old copy, so changes show straight away.

```bash
aws s3 cp ../resources/website s3://mo-2024-12-11-s3site/ --recursive --cache-control "max-age=0"
```

The bucket then held 11 items.

![Upload](images/13-upload.png)
![Files in the bucket](images/14-files-in-bucket.png)

### 6. Opened the site from my own network
I opened `index.html` and copied its Object URL. This is a normal object address, not S3's static website hosting feature.

![Object URL](images/15-object-url.png)

The café site loaded in my browser, so the policy let my IP address in.

![Website loads](images/16-website-loads.png)

### 7. Tested from a different address
Cloud9 runs on an AWS server with a different IP address from mine. From its terminal I asked for the same page:

```bash
curl https://mo-2024-12-11-s3site.s3.amazonaws.com/index.html
```

S3 replied `AccessDenied`. That is what I wanted: the same file, allowed from one address and refused from another.

![Access denied](images/17-access-denied.png)

### 8. Looked at how the site loads its content
The site showed a "No API to call" alert when I clicked Login. I read the files to find out why.

![Login alert](images/18-login-alert.png)

- `config.js` has the two API settings set to `null`, so there is no back end connected. That explains the alert.
- `pastries.js` and `all_products.json` hold the pastry list, which the page loads and prints as cards.

![index.html](images/19-index-html.png)
![config.js](images/20-config-js.png)
![pastries.js](images/21-pastries-js.png)
![all_products.json](images/22-all-products.png)

The pastry cards and the contact section load from those files:

![Pastries](images/23-site-pastries.png)
![Buy Coffee and Contact](images/24-site-contact.png)

## Problems and what they mean
- **Public access is blocked by default.** Until I changed Block Public Access, no policy could open the bucket.
- **The Login alert is not a fault.** The API address is `null` by design in this lab.
- **`AccessDenied` from Cloud9 was the test passing, not failing.**

## What I learned
- Two layers decide access to a bucket: Block Public Access, and the bucket policy. Both have to agree.
- A policy can limit access by IP address, which is a useful way to test a rule.
- The CLI and Boto3 can both do the same job; I used each once.
- Checking from a second location is the only real way to prove a restriction works.

## Not covered
- The text of the policy (my screenshot was empty).
- The `report.html` signed-link rule.
- The site is not set up as S3 static website hosting, and has no HTTPS custom domain.
- No clean-up step was recorded. Always delete the bucket and its files afterwards.

## Notes on safety
This was a temporary lab account. My account number and name have been hidden in the screenshots.
