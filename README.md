# 📘 Amazon S3 (Simple Storage Service) – AWS SAA-C03 Exam Notes

A complete exam-preparation guide for Amazon S3.

---

# 📦 What is Amazon S3?

Amazon S3 (Simple Storage Service) is AWS object storage.

It is designed to store and retrieve any amount of data from anywhere.

S3 is:

✅ Highly scalable  
✅ Highly durable  
✅ Highly available  
✅ Secure  
✅ Low-cost  
✅ Easy to integrate with AWS services  

---

# 🧠 Core Concept

Amazon S3 uses **Object Storage**.

That means data is stored as **objects inside buckets**.

Structure:

```text
Bucket → Object
```

Each object contains:

- 📄 Data (actual content)
- 🏷 Metadata (information about the object)
- 🔑 Object Key (unique identifier)

Example:

```text
my-photo-bucket → vacation.jpg
```

Where:

Bucket = my-photo-bucket  
Object key = vacation.jpg  

---

# ⚔ Storage Types Comparison

## 1️⃣ Object Storage (Amazon S3)

Data is stored as objects.

Structure:

```text
Bucket → Objects
```

Best for:

✅ Images  
✅ Videos  
✅ Backups  
✅ Static websites  
✅ Logs  
✅ Data lakes  

Key features:

- Metadata support
- Unlimited scalability
- HTTP/HTTPS access

---

## 2️⃣ Block Storage (Amazon EBS)

Data is split into fixed-size blocks.

Best for:

✅ Databases  
✅ Operating systems  
✅ Transactional workloads  

Used with:

🖥 Amazon EC2

Important:

EBS behaves like a hard drive.

---

## 3️⃣ File Storage (Amazon EFS)

Data is stored in folders and files.

Structure:

```text
Folder → Subfolder → Files
```

Best for:

✅ Shared file systems  
✅ Linux workloads  
✅ Multiple EC2 instances

Important:

EFS supports POSIX file systems.

---

# 🔥 Exam Tip

Remember:

| Storage Type | AWS Service |
|---|---|
| Object Storage | S3 |
| Block Storage | EBS |
| File Storage | EFS |

Memory Trick:

📦 S3 = Objects  
💽 EBS = Blocks  
📁 EFS = Files  

---

# ❓ When NOT to Use Amazon S3

Amazon S3 is NOT suitable for:

❌ Primary databases  
❌ Low-latency transactional workloads  
❌ Mounted OS file systems  

Why?

Because S3:

- is object storage
- does not support block-level access
- is not a traditional file system

Use instead:

Database → EBS  
Shared files → EFS  

---

# 🔐 S3 Access Control

AWS provides multiple ways to control access.

---

## 1. IAM Policies 👤

Controls user permissions.

Used for:

- Allow access
- Deny access

Best for:

Identity-based permissions

---

## 2. Bucket Policies 🪣

Controls access at bucket level.

Features:

✅ Allow/Deny  
✅ IP restriction  
✅ Encryption enforcement  
✅ Cross-account access  

Important:

Bucket policies use JSON.

Example:

```json
{
  "Version": "2012-10-17"
}
```

---

## 3. Access Control Lists (ACLs) 📋

Older permission system.

Can control:

- Bucket permissions
- Object permissions

Exam tip:

Bucket Policies are preferred over ACLs.

---

## 4. Pre-Signed URLs 🔗

Used for temporary object access.

Good for:

- Temporary downloads
- Sharing private files

Important:

You can set expiration time.

---

# 🚨 Protecting S3 Data from Deletion

If data is critical:

Use:

✅ Versioning  
✅ MFA Delete  

---

## Versioning 🕒

Keeps multiple versions of objects.

Protects against:

✅ Accidental deletion  
✅ Accidental overwrite  

Important:

Deleted objects can be restored.

---

## MFA Delete 🔐

Requires MFA before:

- deleting object versions
- disabling versioning

Protects against:

✅ Malicious deletion  
✅ Unauthorized deletion  

Exam tip:

Versioning + MFA Delete = strong protection

---

# ♻ S3 Lifecycle Rules

Lifecycle rules automatically move objects between storage classes.

Used for:

✅ Cost optimization  
✅ Archiving  

Example:

```text
Day 0 → S3 Standard
Day 30 → S3 Standard-IA
Day 90 → Glacier
```

---

# 💰 S3 Storage Classes

---

## S3 Standard 🚀

Best for:

Frequently accessed data

Features:

✅ Low latency  
✅ Multi-AZ  
✅ High throughput  

Examples:

- Website assets
- Application data

Availability:

99.99%

---

## S3 Intelligent-Tiering 🧠

Best for:

Unknown access patterns

Features:

✅ Automatic movement between tiers  
✅ Cost optimization  

Important:

Small monitoring fee

---

## S3 Standard-IA 📉

Best for:

Infrequently accessed data

Features:

✅ Lower cost  
✅ Fast retrieval  

Important:

⚠ Retrieval fee  
⚠ 30-day minimum storage  

Best exam use case:

Used frequently for first 30 days, less after.

---

## S3 One Zone-IA 🏠

Stored in one Availability Zone.

Cheaper than Standard-IA.

Risk:

⚠ Data loss if AZ fails

Best for:

Secondary backups

---

## S3 Glacier Instant Retrieval ⚡

Archive storage with fast retrieval.

Retrieval:

Milliseconds

Best for:

Rarely accessed but quickly needed.

---

## S3 Glacier Flexible Retrieval 🧊

Long-term archive.

Retrieval times:

- Expedited: 1–5 minutes
- Standard: 3–5 hours
- Bulk: 5–12 hours

Best for:

Archives

---

## S3 Glacier Deep Archive 🏛

Lowest cost archive.

Retrieval:

12–48 hours

Best for:

Long-term retention

Examples:

- Compliance
- Government records

---

# 📊 S3 Storage Class Comparison

| Storage Class | Best For | Retrieval Speed |
|---|---|---|
| Standard | Frequent access | Milliseconds |
| Intelligent-Tiering | Unknown patterns | Milliseconds |
| Standard-IA | Infrequent access | Milliseconds |
| One Zone-IA | Secondary backup | Milliseconds |
| Glacier Instant | Archive + fast retrieval | Milliseconds |
| Glacier Flexible | Long archive | Minutes to hours |
| Deep Archive | Cheapest archive | Hours |

---

# 🛡 S3 Durability

All S3 storage classes provide:

```text
99.999999999%
```

That is called:

**11 nines durability**

Meaning:

If you store 10 million objects, you may lose 1 object in 10,000 years.

Important:

Durability ≠ Availability

Durability = data is not lost  
Availability = data can be accessed

---

# 🏢 How S3 Provides High Durability

AWS automatically stores object copies across multiple Availability Zones inside the same Region.

This happens automatically.

You do not configure this.

Exam keyword:

High durability

Remember:

S3 is multi-AZ by default.

---

# 🌐 S3 Object URL

Every object can be accessed using a URL.

Format:

```text
https://bucket-name.s3.amazonaws.com/object-key
```

Example:

```text
https://mybucket.s3.amazonaws.com/image.jpg
```

Important:

Not all objects are public.

Default:

🔒 Private

---

# 🎯 Common Exam Questions

---

## Which storage for databases?

✅ EBS

Reason:

Block storage

---

## Which storage for static website?

✅ S3

Reason:

Object storage

---

## Which storage for shared Linux files?

✅ EFS

Reason:

File storage

---

## Which storage for unknown access patterns?

✅ Intelligent-Tiering

Reason:

Automatic optimization

---

## Which storage for archive + fast retrieval?

✅ Glacier Instant Retrieval

---

## Which storage for cheapest long-term archive?

✅ Glacier Deep Archive

---

# 🧠 Quick Memory Tricks

S3 = 📦 Objects  
EBS = 💽 Blocks  
EFS = 📁 Files  

Versioning = Recovery  
MFA Delete = Protection  

Standard = Frequent  
IA = Infrequent  
Glacier = Archive  

S3 = Durable  
EBS = Fast database storage  
EFS = Shared file system  

---

# ⚡ Important Exam Facts

✅ Default bucket access = Private  
✅ Bucket policies use JSON  
✅ S3 object max size = 5 TB  
✅ Versioning protects data  
✅ MFA Delete protects deletion  
✅ S3 is object storage  
✅ EBS is block storage  
✅ EFS is file storage  
✅ S3 supports static website hosting  
✅ S3 durability = 11 nines  

---

# 🏁 Final Exam Strategy

When solving S3 questions:

1. Identify the storage type.
2. Identify access pattern.
3. Identify retrieval speed requirement.
4. Identify cost requirement.
5. Match to storage class.

Golden Rule:

📦 S3 = Object Storage  
💽 EBS = Block Storage  
📁 EFS = File Storage  

Master this and many storage questions become easy.

---

⭐ Good luck with AWS SAA-C03!