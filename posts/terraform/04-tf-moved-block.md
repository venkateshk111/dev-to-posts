---
title: Terraform Terminologies Explained for Beginners with AWS Examples
published: false
description: 'Learn Terraform terminologies in simple words: blocks, providers, resources, variables, modules and state, with AWS examples'
tags: 'aws, terraform, devops, letuscloud'
cover_image: ./assets/04-tf-moved-block/00-tf-moved-block-1000x420-dev.png
canonical_url: null
id: 5249747
---

# Our Terraform Code Kept Growing With Every Request: Here's How `for_each` and `moved` Solved It

*How we stopped our Terraform code from growing with every application team request, and migrated existing resources into `for_each` without touching a single byte of data in AWS.*

---

## TL;DR

- Application teams kept asking for new S3 prefixes, and every request meant another copy-pasted `aws_s3_object` block.
- Switching to one `for_each` resource driven by a `.tfvars` map means new requests are **just a few lines in a variables file**.
- The existing prefixes were already in state under old addresses. A `moved` block tells Terraform *"that resource now lives at this new address"*, with **no changes to AWS resources or data**.
- I looked at `terraform state mv` first, but `moved` blocks turned out to be safer, reviewable, and far easier across multiple environments.
- S3 prefixes are just the example. The same pattern fits IAM roles, SSM parameters, Route 53 records, ECR repos, and much more.

---

## The Problem: Terraform Code That Grows With Every Request

We manage an S3 bucket with Terraform, and application teams regularly ask us to add new prefixes (the "folders") for their data. At the start, we created each one with its own resource block:

```hcl
resource "aws_s3_object" "application_data" {
  bucket = module.s3.s3_bucket_id
  key    = "application-data/"
  acl    = "private"
}

resource "aws_s3_object" "application_export" {
  bucket = module.s3.s3_bucket_id
  key    = "application-export/"
  acl    = "private"
}

resource "aws_s3_object" "application_archive" {
  bucket = module.s3.s3_bucket_id
  key    = "application-archive/"
  acl    = "private"
}
```

That is fine for three prefixes. But the requests kept coming, and each one meant:

- Another copy-pasted resource block
- A growing `.tf` file that is mostly repetition
- More code to review for something that is conceptually just *data*

A new prefix request is really a data change, not an infrastructure design change. It shouldn't require editing resource definitions.

> **Quick refresher:** S3 has no real folders. A prefix like `application-data/` can be represented by a zero-byte object whose key is `application-data/`. Files underneath it, like `application-data/file.csv`, are separate objects.

---

## The Idea: One `for_each` Resource, Prefixes in `.tfvars`

Instead of one block per prefix, define a single resource that loops over a map:

```hcl
resource "aws_s3_object" "objects" {
  for_each = var.s3_prefixes

  bucket = module.s3.s3_bucket_id
  key    = each.value.key
  acl    = each.value.acl
}
```

And keep the prefixes themselves in your `.tfvars` file:

```hcl
s3_prefixes = {
  "application-data" = {
    key = "application-data/"
    acl = "private"
  }

  "application-export" = {
    key = "application-export/"
    acl = "private"
  }

  "application-archive" = {
    key = "application-archive/"
    acl = "private"
  }
}
```

Now when an application team asks for a new prefix, the change is just:

```hcl
  "new-application-prefix" = {
    key = "new-application-prefix/"
    acl = "private"
  }
```

No new resource block. The Terraform code stops growing, and requests become small, easy-to-review variable changes.

The variable definition:

```hcl
variable "s3_prefixes" {
  type = map(object({
    key = string
    acl = string
  }))
}
```

(If you already have something like `type = map(any)` that works, you don't need to change it for this migration.)

---

## The Catch: What About the Prefixes That Already Exist?

Here is the part that makes this tricky. Our existing prefixes were already created and tracked in Terraform state under the *old* addresses:

```text
aws_s3_object.application_data
aws_s3_object.application_export
aws_s3_object.application_archive
```

With `for_each`, the same objects would be expected at:

```text
aws_s3_object.objects["application-data"]
aws_s3_object.objects["application-export"]
aws_s3_object.objects["application-archive"]
```

If you just delete the old blocks and add the `for_each` block, Terraform sees the old addresses vanish and new ones appear. The plan will say **destroy the old, create the new**. For an S3 prefix object that is a needless risk, and nobody wants that conversation about production data.

What we want is to tell Terraform:

> "These are the same resources. They just live at a new address now."

There are two ways to do that.

---

## Option 1: `terraform state mv`

The classic approach is to move each resource in state by hand:

```bash
terraform state mv \
  aws_s3_object.application_data \
  'aws_s3_object.objects["application-data"]'

terraform state mv \
  aws_s3_object.application_export \
  'aws_s3_object.objects["application-export"]'

terraform state mv \
  aws_s3_object.application_archive \
  'aws_s3_object.objects["application-archive"]'
```

It works. But it has real drawbacks in a team setting:

- It **edits the state directly and immediately**, before any plan or review.
- The command lives in someone's terminal, not in version control. There is no PR to review.
- It has to be run **once per environment**, by someone with the right credentials and access to each backend. With DEV, QUA, UAT, PRE and PRD, that is five manual state operations.
- Timing matters: you must run it *before* the new code is applied, or the plan will want to destroy and recreate.
- If someone forgets or runs it against the wrong state, the mistake is hard to spot.

---

## Option 2: The `moved` Block (What I Switched To)

Then I discovered the `moved` block (Terraform 1.1+). Instead of running commands against state, you **declare the move in code**:

```hcl
moved {
  from = aws_s3_object.application_data
  to   = aws_s3_object.objects["application-data"]
}

moved {
  from = aws_s3_object.application_export
  to   = aws_s3_object.objects["application-export"]
}

moved {
  from = aws_s3_object.application_archive
  to   = aws_s3_object.objects["application-archive"]
}
```

Conceptually:

```text
aws_s3_object.application_data
                 │
                 │ moved {}
                 ▼
aws_s3_object.objects["application-data"]
                 │
                 ▼
       Existing S3 object
       application-data/
```

The important thing to understand: **nothing happens to the S3 objects or the data in them.** We are not changing AWS resources at all. We are only telling Terraform where to look for them in its state. The real object `application-data/` stays exactly where it is.

You can put these blocks in `s3.tf` or a separate `moved.tf`. Terraform loads every `.tf` file in the module, so either works.

---

## `terraform state mv` vs `moved` Block

| | `terraform state mv` | `moved` block |
|---|---|---|
| **How it works** | Imperative command that edits state immediately | Declarative block in code; applied during the next plan/apply |
| **Reviewable in a PR** | ❌ No, it's a command in a terminal | ✅ Yes, it's part of the code change |
| **Preview before changing state** | ❌ No (it modifies state right away) | ✅ Yes, `terraform plan` shows "has moved to" |
| **Multiple environments** | Manual run per environment/state | Automatic: each environment applies it on its next apply |
| **Works with CI/CD** | Awkward, needs a separate manual step | ✅ Fits the normal pipeline |
| **Risk of human error** | Higher (typos, wrong state, wrong timing) | Lower (plan shows exactly what will happen) |
| **Self-documenting** | ❌ History lives in someone's shell | ✅ The refactor is recorded in version control |
| **Cross-state moves** | ✅ Supported (e.g. between different state files) | ❌ Only within the same state |
| **Terraform version** | Any | 1.1+ |
| **Cleanup afterwards** | Nothing to clean up | Remove blocks once all states have migrated |

### When to use which

**Use a `moved` block when:**

- You are renaming a resource or moving it into/out of `for_each` or `count`
- You are moving resources into or out of a module, or renaming a module
- You have multiple environments with separate state that all share the same code
- You want the change reviewed in a pull request and applied through CI/CD
- You want a plan that proves nothing will be destroyed before you apply

**Use `terraform state mv` when:**

- You need to move a resource **between different state files or backends**
- You are on a Terraform version older than 1.1
- It is a genuine one-off, such as a quick repair, and the code change isn't shared across environments

For our use case (same code across five environments, a shared repo, a PR-based workflow, and a refactor into `for_each`) the `moved` block was the clear winner.

---

## How We Did It, Step by Step

### 1. Back up the bucket (optional, but sensible)

Check the size first:

```bash
aws s3 ls s3://<bucket-name> \
  --recursive \
  --human-readable \
  --summarize \
  --profile <aws-profile> \
  --region <aws-region>
```

The output ends with something like:

```text
Total Objects: 15432
   Total Size: 18.7 GiB
```

Check whether versioning is enabled:

```bash
aws s3api get-bucket-versioning \
  --bucket <bucket-name> \
  --profile <aws-profile> \
  --region <aws-region>
```

```json
{
  "Status": "Enabled"
}
```

> **Heads up:** `aws s3 sync` downloads the *current* versions of objects. It does not back up historical versions or delete markers.

Then sync it locally:

```bash
mkdir -p s3-backup

aws s3 sync s3://<bucket-name> ./s3-backup/ \
  --profile <aws-profile> \
  --region <aws-region>

du -sh ./s3-backup
find ./s3-backup -type f | wc -l
```

### 2. Confirm the existing state

```bash
terraform state list | grep aws_s3_object
```

```text
aws_s3_object.application_data
aws_s3_object.application_export
aws_s3_object.application_archive
```

Do **not** run `terraform state rm`. These resources must stay managed by Terraform. Only their addresses change.

### 3. Make the code changes (all in one commit)

1. Add the existing prefixes to the `s3_prefixes` map in your `.tfvars`
2. Add the generic `aws_s3_object.objects` `for_each` resource
3. **Remove** the old individual resource blocks
4. Add a `moved` block for each old resource

Don't apply anything yet. Without the `moved` blocks, step 3 alone would cause a destroy/create plan.

### 4. Run `terraform plan`

```bash
terraform plan
# or
terraform plan -var-file=<environment>.tfvars
```

You want to see:

```text
# aws_s3_object.application_data has moved to
# aws_s3_object.objects["application-data"]
```

And ideally:

```text
Plan: 0 to add, 0 to change, 0 to destroy.
```

You may see unrelated changes, so look at the S3 resources specifically instead of relying only on the summary.

### 🛑 Stop if you see `destroy` or `-/+ replace`

If any migrated prefix shows as destroyed or replaced, **do not apply**. Find out why first. Typical causes are a typo in a `from` address, a mismatch with what's in state, or a changed `key` value.

### 5. Apply

```bash
terraform apply
```

Or let your normal CI/CD pipeline do it. Terraform renames the state entries and nothing else.

### 6. Verify

```bash
terraform state list | grep aws_s3_object
```

```text
aws_s3_object.objects["application-data"]
aws_s3_object.objects["application-export"]
aws_s3_object.objects["application-archive"]
```

The old addresses should be gone. Then confirm the data underneath is untouched:

```bash
aws s3 ls s3://<bucket-name>/application-data/ \
  --recursive \
  --profile <aws-profile> \
  --region <aws-region>
```

---

## Rolling Out Across Multiple Environments

If the same code is deployed to several environments, each with its own state, **every state has to process the `moved` blocks**:

```text
DEV  → Plan → Apply → Verify
              │
              ▼
QUA  → Plan → Apply → Verify
              │
              ▼
UAT  → Plan → Apply → Verify
              │
              ▼
PRE  → Plan → Apply → Verify
              │
              ▼
PRD  → Plan → Apply → Verify
```

This is where `moved` shines over `state mv`: you don't run a special command in each environment. You promote the same code through your normal pipeline, and each environment migrates itself on its next apply.

**Don't remove the `moved` blocks just because DEV succeeded.** Each state needs to see them.

---

## Cleaning Up

Once **every applicable state** has migrated, delete the `moved` blocks. They have done their job. What's left is the clean permanent setup: the generic `for_each` resource and the `.tfvars` map.

And for any genuinely new prefix going forward, you only touch `.tfvars`. No `moved` block is needed, because a brand-new prefix has no old address to migrate from.

---

## Other Use Cases for the Same Pattern

S3 prefixes were my example, but this "growing pile of near-identical resource blocks → `for_each` + `.tfvars`, with `moved` for the existing ones" pattern fits many situations. Anywhere application teams file repeated requests for the same *kind* of thing, it's a good candidate:

- **SSM Parameter Store parameters** (`aws_ssm_parameter`): teams ask for new config values
- **Secrets Manager secrets** (`aws_secretsmanager_secret`)
- **ECR repositories** (`aws_ecr_repository`): one per new microservice
- **SQS queues and SNS topics**: a new queue per integration
- **CloudWatch log groups** (`aws_cloudwatch_log_group`)
- **IAM roles, policies and users**: onboarding new applications or people
- **Route 53 records** (`aws_route53_record`): new DNS entries on request
- **Security group rules**: new ports/CIDRs requested by teams
- **KMS aliases, S3 buckets, DynamoDB tables, Lambda functions**, and so on

And `moved` blocks are useful well beyond `for_each` migrations:

- **Renaming a resource** without destroying it
- **`count` to `for_each`**: for example, moving `aws_x.foo[0]` to `aws_x.foo["name"]`. This avoids the classic problem where removing an item from the middle of a list shifts every index and triggers unwanted recreation
- **Moving resources into a module** (or out of one) during a refactor
- **Renaming a module**

Any time the Terraform *address* changes but the real infrastructure shouldn't, `moved` is the tool.

---

## Rules to Remember

1. Put the `.tfvars` entries, the `for_each` resource, the `moved` blocks, and the removal of old blocks in the **same change**.
2. **Don't use `terraform state rm`** when you want to keep managing the resource.
3. **Always read the plan** before applying. Migrated resources must not show as destroyed or replaced.
4. Keep `moved` blocks until **every environment's state** has applied them.
5. Remove them afterwards. New prefixes only ever need a `.tfvars` entry.
6. Reach for `terraform state mv` only for cross-state moves, old Terraform versions, or true one-offs.

---

## Wrapping Up

What started as "yet another prefix request" turned into a better way of working. New requests are now small `.tfvars` edits instead of new resource blocks, so the code stays flat. And thanks to `moved` blocks, we brought our existing prefixes along without touching AWS resources or data. We just told Terraform where to look.

If you've done a similar refactor, or found other good places to use this pattern, I'd love to hear about it in the comments.

---

## References

**Terraform**

- [Refactor modules: the `moved` block](https://developer.hashicorp.com/terraform/language/modules/develop/refactoring): official guide to renaming resources, enabling `count`/`for_each`, and moving into modules
- [`terraform state mv` command](https://developer.hashicorp.com/terraform/cli/commands/state/mv): command reference, including the warning about coordinating with teammates during a refactor
- [The `for_each` meta-argument](https://developer.hashicorp.com/terraform/language/meta-arguments/for_each): how `for_each` works with maps and sets
- [`aws_s3_object` resource](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/s3_object): AWS provider documentation on the Terraform Registry

**AWS**

- [Organizing objects using prefixes](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-prefixes.html): why prefixes are not real directories
- [Retaining multiple versions of objects with S3 Versioning](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Versioning.html): how versioning and delete markers work
- [`aws s3 sync` command reference](https://docs.aws.amazon.com/cli/latest/reference/s3/sync.html): AWS CLI documentation for the backup step

---

Thanks for reading! If this was helpful:

- ❤️ Like if it added value
- 💾 Save for later
- 🔄 Share with your team

**Let's connect and discuss Cloud:** 

- [LinkedIn : @venkatesh111](https://www.linkedin.com/in/venkatesh111/)
- [X        : @venkatesh111](https://x.com/venkatesh111) 
- [YouTube  : @LetUsCloud](https://www.youtube.com/@letuscloud)

 #Cloud #DevOps #AWS #S3 #Terraform #AWSCommunity #LetUsCloud
