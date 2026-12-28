---
description: >-
  Store files in S3-compatible buckets and manage everything from the Discloud
  Dashboard.
keywords:
  - bucket
  - s3
  - storage
  - files
  - blob
icon: hard-drive
tags:
  - new
---

# Object Storage

## 📦 What is Object Storage?

Object Storage is **S3-compatible file storage**. You create **buckets** in the dashboard, organize your files and connect your application with an access key.

It works for user uploads, documents, images, your application's backups and any file that should live outside the app's disk.

{% hint style="info" %}
Buckets are **private** by default. Only someone with an access key or a temporary link can read the files.
{% endhint %}

### Object Storage or CDN?

|              | Object Storage                        | [CDN](cdn.md)            |
| ------------ | ------------------------------------- | ------------------------ |
| Access       | Private by default                    | Always public            |
| Organization | Multiple buckets with their own space | One area per account     |
| Best for     | Application files and backups         | Public images and assets |

***

## 📍 Where to find it

[Discloud Dashboard](https://discloud.com/dashboard/object-storage) → **Object Storage**.

This is where you buy the add-on and manage your buckets, files and access keys.

***

## 📋 Requirements

{% hint style="success" %}
**Active Object Storage add-on** – Space is purchased in GB, separate from your plan and the CDN.
{% endhint %}

| Limit                    | Value |
| ------------------------ | ----- |
| Buckets per account      | 20    |
| Access keys per account  | 50    |
| Minimum space per bucket | 1 GB  |

Each bucket **reserves** part of your purchased space. The dashboard shows how much is reserved and how much is in use.

***

## 🚀 Getting started

{% stepper %}
{% step %}
**Buy the add-on**

Open [Object Storage](https://discloud.com/dashboard/object-storage) and buy the space you need.
{% endstep %}

{% step %}
**Create a bucket**

Choose a name and how much space to reserve for it.
{% endstep %}

{% step %}
**Save the access key**

Copy the access key and secret key generated for the bucket.

{% hint style="warning" %}
The secret key is shown **only once**. If you lose it, generate a new one.
{% endhint %}
{% endstep %}

{% step %}
**Upload your files**

Upload from the dashboard or connect your application with the S3 settings.
{% endstep %}
{% endstepper %}

***

## 🪣 Buckets

The bucket name must be 3 to 20 characters long, using lowercase letters, numbers and hyphens, with no leading, trailing or repeated hyphens.

| Option          | What it does                                                   |
| --------------- | -------------------------------------------------------------- |
| **Space**       | Storage limit reserved for the bucket                          |
| **Private**     | Files open only with an access key or temporary link (default) |
| **Public read** | Anyone with the file address can download it                   |
| **Versioning**  | Keeps old versions when a file is replaced or deleted          |

{% hint style="warning" %}
Old versions also take up space. If you enable versioning, add a lifecycle rule to clean them up.
{% endhint %}

***

## 📁 Files

Inside a bucket you can:

| Action         | Effect                                          |
| -------------- | ----------------------------------------------- |
| Browse         | View folders and files                          |
| Upload         | Upload files from the dashboard                 |
| Download       | Open or download a file                         |
| Delete         | Remove a file or a whole folder                 |
| Temporary link | Share a file for a limited time                 |
| Send to CDN    | Publish a copy of the file on the [CDN](cdn.md) |

Copying between Object Storage and the CDN requires both add-ons and works one file at a time.

***

## 🔑 Access keys

A key can access one or more buckets. Create one per application and grant only the permission it needs.

| Permission               | List | Download | Upload | Delete | Configure bucket |
| ------------------------ | ---- | -------- | ------ | ------ | ---------------- |
| Read                     | ✅    | ✅        | –      | –      | –                |
| Write                    | ✅    | –        | ✅      | –      | –                |
| Read and write (default) | ✅    | ✅        | ✅      | ✅      | –                |
| Full                     | ✅    | ✅        | ✅      | ✅      | ✅                |

You can disable, reset or revoke a key at any time. Resetting changes both parts of the key.

***

## 🔌 Connect your application

Use these settings in any S3-compatible client:

| Field      | Value                               |
| ---------- | ----------------------------------- |
| Endpoint   | `https://blob.discloud.com`         |
| Region     | `default`                           |
| Path-style | Enabled                             |
| Bucket     | Full S3 name shown in the dashboard |

{% tabs %}
{% tab title="Node.js" %}
```javascript
import { S3Client, PutObjectCommand } from "@aws-sdk/client-s3";

const s3 = new S3Client({
  endpoint: "https://blob.discloud.com",
  region: "default",
  forcePathStyle: true,
  credentials: {
    accessKeyId: process.env.S3_ACCESS_KEY,
    secretAccessKey: process.env.S3_SECRET_KEY,
  },
});

await s3.send(new PutObjectCommand({
  Bucket: process.env.S3_BUCKET,
  Key: "trips/beach.jpg",
  Body: file,
  ContentType: "image/jpeg",
}));
```
{% endtab %}

{% tab title="Python" %}
```python
import os, boto3
from botocore.config import Config

s3 = boto3.client(
    "s3",
    endpoint_url="https://blob.discloud.com",
    region_name="default",
    aws_access_key_id=os.environ["S3_ACCESS_KEY"],
    aws_secret_access_key=os.environ["S3_SECRET_KEY"],
    config=Config(s3={"addressing_style": "path"}),
)

s3.upload_file("beach.jpg", os.environ["S3_BUCKET"], "trips/beach.jpg")
```
{% endtab %}

{% tab title="AWS CLI" %}
```bash
aws configure set aws_access_key_id YOUR_ACCESS_KEY --profile discloud
aws configure set aws_secret_access_key YOUR_SECRET_KEY --profile discloud
aws configure set region default --profile discloud
aws configure set s3.addressing_style path --profile discloud

aws s3 cp beach.jpg s3://YOUR_BUCKET/trips/beach.jpg \
  --profile discloud --endpoint-url https://blob.discloud.com
```
{% endtab %}
{% endtabs %}

{% hint style="danger" %}
Store the secret key in [environment variables](environment-variables.md). Never put the key in browser code or public repositories.
{% endhint %}

***

## ⚙️ Bucket settings

### 🌐 CORS

If your website uploads or downloads files directly from the browser, add its domain to the bucket CORS settings, for example `https://mystore.com`.

* Use HTTPS. HTTP is only accepted for testing on `localhost`.
* Up to 20 domains per bucket.
* In advanced mode, you choose methods, headers and cache time.
* CORS does not grant access to files. The browser still needs a temporary link.

### ♻️ Lifecycle

Lifecycle rules automatically delete files after a number of days. You can apply a rule to the whole bucket or to a single folder.

| Rule                     | What it does                                           |
| ------------------------ | ------------------------------------------------------ |
| Expire files             | Removes files after the set period                     |
| Clean up old versions    | Deletes old versions and can keep the most recent ones |
| Abort incomplete uploads | Discards uploads that never finished                   |
| Remove delete markers    | Cleans up leftovers from versioning                    |

{% hint style="warning" %}
Files already past the limit are deleted too. Cleanup runs periodically and may be delayed by about a day.
{% endhint %}

With versioning, combine file expiration with old version cleanup to free up space.

***

## 🗑️ Delete a bucket

The bucket must be completely empty. With versioning, old versions may remain even when the file list looks empty.

{% stepper %}
{% step %}
**Empty the bucket**

Confirm by typing the bucket name. All files and versions are removed.
{% endstep %}

{% step %}
**Delete the bucket**

Once it is empty, delete the bucket.
{% endstep %}
{% endstepper %}

{% hint style="danger" %}
Emptying the bucket permanently deletes all files and versions.
{% endhint %}

***

## 🩺 Common issues

<details>

<summary>The S3 client cannot connect</summary>

Check the `https://blob.discloud.com` endpoint, the `default` region and that path-style is enabled. Use the full S3 bucket name.

</details>

<details>

<summary>Access denied when uploading or downloading</summary>

Check that the key is active, has access to that bucket and that its permission allows the operation.

</details>

<details>

<summary>The browser blocks uploads on my website</summary>

Add your website's exact domain to the bucket CORS settings and use a temporary link that is still valid.

</details>

<details>

<summary>I cannot delete the bucket</summary>

Files or versions are still stored. Empty the bucket first.

</details>

***

## 🧭 Next steps

To automate bucket management, use the API:

{% content-ref url="../api-and-sdks/api-overview/object-storage.md" %}
[object-storage.md](../api-and-sdks/api-overview/object-storage.md)
{% endcontent-ref %}

{% content-ref url="cdn.md" %}
[cdn.md](cdn.md)
{% endcontent-ref %}
