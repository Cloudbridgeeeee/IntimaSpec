# IntimaSpec — proposed AWS architecture

IntimaSpec is designed on AWS to read packaging artwork and inserts accurately, compare wording against a brand's approved copy, and keep every brand's unreleased artwork private and traceable.

## Request flow

1. Artwork upload
2. Amazon S3
3. Textract
4. Approved copy
5. Bedrock compare
6. Lambda workflow
7. Reviewer decision
8. DynamoDB history

## Services

### Amazon Textract

**Role:** Extract packaging text

Extracts wording from artwork proofs, instruction inserts and listing exports, keeping the panel and section each line came from so reviewers can find it.

### Amazon Bedrock

**Role:** Compare wording

Compares draft and translated wording with approved product information and flags changed claims, materials, missing instructions and inconsistencies for review.

### Amazon S3

**Role:** Store artwork and proofs

Holds artwork, inserts and listing files encrypted at rest with versioning, so every revision and its review can be traced back to the exact file.

### Amazon DynamoDB

**Role:** Keep approved copy and decisions

Stores the approved copy library by SKU and market, plus every flag and reviewer decision by packaging revision.

### AWS Lambda

**Role:** Run review workflows

Orchestrates each upload: triggers extraction and comparison, assigns flags to the right reviewer and records sign-off when a revision is approved.

## Principles

- **Approved copy is the reference** — Comparisons only ever point back to wording your team has approved.
- **Unreleased artwork stays private** — Each brand's files are isolated and encrypted, and never used to train shared models.
- **Traceable to the file** — Every flag links to the panel, revision and file it came from.

## Safeguards

- **Reviewers decide** — IntimaSpec flags differences. Brand and quality teams decide whether each one needs an edit.
- **No invented claims** — The assistant never writes health or medical claims or states regulatory approvals that are not in your approved copy.
- **Side-by-side evidence** — Every flag shows the approved sentence and the draft sentence together, so reviewers can judge quickly.
- **Discreet and secure** — Encrypted storage, role-based access and a full log of who viewed and approved each revision.

## MVP scope

We start with one product line and its approved specification. Your team uploads draft packaging, inserts and distributor copy; IntimaSpec extracts and compares the wording; reviewers decide every flag and sign off each revision.

- Approved copy library for one product line
- Artwork and insert text extraction
- Claim, material and instruction comparison
- Translation consistency checks
- Review history by SKU and revision
