---
keywords:
  - bucket
  - s3
  - storage
  - files
  - blob
description: >-
  Store files in S3-compatible buckets and manage everything from the Discloud
  Dashboard.
icon: hard-drive
tags:
  - new
---

# Object Storage

## 📦 What is Object Storage?

Object Storage is **S3-compatible file storage**. You create **buckets** in the dashboard, organize your files and connect your application with an S3 user's credentials.

It works for user uploads, documents, images, your application's backups and any file that should live outside the app's disk.

Ingress and egress traffic is unlimited, with no bandwidth fees. You pay only for the **GB you purchase**.

{% hint style="info" %}
Buckets are **private** by default. Only someone with an access key or a signed URL can read the files.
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

This is where you buy the add-on, track your quota and manage your buckets and S3 users.

<figure><img src="https://content.gitbook.com/content/ETNoAt35DpCBhinHpaRx/blobs/rwUN3VnlLqd0YioDWg2f/object-storage-overview.png" alt="Object Storage page showing the quota, the bucket list and the user list"><figcaption></figcaption></figure>

***

## 📋 Requirements and limits

{% hint style="success" %}
**Active Object Storage add-on** – Space is purchased in GB, separate from your plan and the CDN. See also [Add-ons](addons.md).
{% endhint %}

| Item                     | Value            |
| ------------------------ | ---------------- |
| Minimum purchase         | **250 GB**       |
| Increment                | **250 GB** steps |
| Bandwidth                | Unlimited        |
| Buckets per account      | 50               |
| S3 users per account     | 50               |
| Minimum space per bucket | 1 GB             |

Each bucket **reserves** part of your purchased quota. At the top of the page, **Allocated quota** shows how much your buckets have reserved, and **Files** shows what is actually stored.

To change the quota later, click **Manage quota**, choose the new amount and click **Change quantity**. The dashboard shows the new monthly total before you confirm. The quota cannot be lower than the space already reserved by your buckets.

***

## 🚀 Getting started

{% stepper %}
{% step %}
**Buy the add-on**

Open [Object Storage](https://discloud.com/dashboard/object-storage), click **Get Object Storage**, choose how many GB you need and finish with **Activate**.
{% endstep %}

{% step %}
**Create a bucket**

Click **Create bucket**, enter a name and how much space to reserve. Keep **Create a default user** on to get S3 credentials for this bucket right away.

<figure><img src="https://content.gitbook.com/content/ETNoAt35DpCBhinHpaRx/blobs/MKBzcaH2O0KtDesOsSrd/object-storage-create-bucket.png" alt="Create bucket form with name, reserved space, access policy and default user"><figcaption></figcaption></figure>
{% endstep %}

{% step %}
**Save the credentials**

Copy the access key and the secret key, or use **Download CSV** to save everything at once. Then click **I saved it**.

<figure><img src="https://content.gitbook.com/content/ETNoAt35DpCBhinHpaRx/blobs/Vm59jNZQzuR97rm8vdvu/object-storage-secret.png" alt="Dialog showing the access key, secret key, endpoint and S3 bucket"><figcaption></figcaption></figure>

{% hint style="warning" %}
The secret key is shown **only once**. If you lose it, use **Reset** on the user to generate new credentials.
{% endhint %}
{% endstep %}

{% step %}
**Upload your files**

Open the bucket and use **Upload files**, or connect your application with the S3 settings.
{% endstep %}
{% endstepper %}

***

## 🪣 Buckets

The bucket name must be 3 to 20 characters long, using lowercase letters, numbers and hyphens, with no leading, trailing or repeated hyphens. On the S3 connection, the full name starts with your account ID, for example `1234567890-photos`.

| Option             | What it does                                               |
| ------------------ | ---------------------------------------------------------- |
| **Reserved space** | Storage limit reserved for the bucket                      |
| **Private**        | Files open only with an access key or signed URL (default) |
| **Public read**    | Anyone with the file address can download it               |
| **Versioning**     | Keeps old versions when a file is replaced or deleted      |

You can change these options later in the bucket **Settings**. The bucket name cannot be changed.

{% hint style="warning" %}
Old versions also take up space. If you enable versioning, add a lifecycle rule to clean them up.
{% endhint %}

***

## 📁 Files

Click **Open** on a bucket to see the file explorer.

<figure><img src="https://content.gitbook.com/content/ETNoAt35DpCBhinHpaRx/blobs/rbZKPje0fwxoGWlxY5q8/object-storage-files.png" alt="Bucket file explorer with folders, files and actions"><figcaption></figcaption></figure>

| Action          | How to do it in the dashboard                                        |
| --------------- | -------------------------------------------------------------------- |
| Browse          | Click a folder to open it and use the path at the top to go back     |
| Create a folder | **New folder**                                                       |
| Upload          | **Upload files** or drag files onto the list                         |
| Filter and sort | Use the filter field or click a column header                        |
| View details    | Click the file name                                                  |
| Download        | Download icon on the file row                                        |
| Delete          | Trash icon. Deleting a folder removes everything inside it           |
| Bulk actions    | Select several items to delete them at once or copy files to the CDN |

If a file with the same name already exists in the folder, the dashboard asks before replacing it. Folders can't be uploaded by dragging: create the folder and upload the files into it.

### Copy between Object Storage and the CDN

With both add-ons active, use **Send to CDN** on a file or a selection to publish a copy on the [CDN](cdn.md). Selected folders are left out. To go the other way, use **Copy to Object Storage** on a CDN file.

{% hint style="warning" %}
Every file copied to the CDN becomes public. Anyone with the link can access it.
{% endhint %}

***

## 🔑 Users and access keys

Each **user** is a pair of S3 credentials with a permission and access to one or more buckets. Create one per application and grant only the permission it needs.

To create one, click **New user**, enter a name, choose the permission and select the buckets.

<figure><img src="https://content.gitbook.com/content/ETNoAt35DpCBhinHpaRx/blobs/P5LHQ8PMztuU9Dndiyhd/object-storage-new-user.png" alt="New user form with name, permission and bucket selection"><figcaption></figcaption></figure>

| Permission               | List | Download | Upload | Delete | Configure bucket |
| ------------------------ | ---- | -------- | ------ | ------ | ---------------- |
| Read                     | ✅    | ✅        | –      | –      | –                |
| Write                    | ✅    | –        | ✅      | –      | –                |
| Read and write (default) | ✅    | ✅        | ✅      | ✅      | –                |
| Full                     | ✅    | ✅        | ✅      | ✅      | ✅                |

From the user list you can:

* **Disable** or **Enable** access without deleting the user.
* **Reset** the credentials. Both the access key and the secret key change, and the old ones stop working. A disabled user becomes active again.
* **Remove** the user permanently.

***

## 🔌 Connect your application

The connection settings are in the bucket **Settings**, on the **S3 connection** card.

<figure><img src="https://content.gitbook.com/content/ETNoAt35DpCBhinHpaRx/blobs/OPalCb03pu1FukwtNHB9/object-storage-connection.png" alt="S3 connection card with endpoint, region, S3 bucket and forcePathStyle"><figcaption></figcaption></figure>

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

### Share a file for a limited time

Generate a **signed URL** in your backend with the S3 SDK or through the [Object Storage API](../api-and-sdks/api-overview/object-storage.md). Anyone with that URL can access the file until it expires.

***

## ⚙️ Bucket settings

Open the bucket and click **Settings** in the side menu, or click the gear icon in the bucket list.

### 🌐 CORS

If your website uploads or downloads files directly from the browser, allow its address on the **CORS** card. The Discloud dashboard address is already allowed.

<figure><img src="https://content.gitbook.com/content/ETNoAt35DpCBhinHpaRx/blobs/mkmWRKhaxBlVwgwYUJqs/object-storage-cors.png" alt="CORS card with the list of allowed origins"><figcaption></figcaption></figure>

1. Click **Add website**.
2. Enter the address, for example `https://app.mystore.com`, and click **Add to list**. You can add several websites with the same permissions.
3. Choose what the website can do: **Read files**, **Upload files** or **Delete files**.
4. Click **Save**.

<figure><img src="https://content.gitbook.com/content/ETNoAt35DpCBhinHpaRx/blobs/aGrGbVZElBwJ9jA1ussO/object-storage-cors-add.png" alt="Add website form with the address and CORS permissions"><figcaption></figcaption></figure>

* Use HTTPS and only the domain, with no path or wildcard. HTTP is only accepted for testing on `localhost`.
* Up to 20 websites per bucket.
* In **Advanced options**, you can adjust headers and the permission cache time.
* CORS doesn't replace authentication. A private bucket still requires a signed URL or an access key.

### ♻️ Lifecycle

Lifecycle rules automatically delete files after a number of days. Each bucket accepts up to 10 rules.

<figure><img src="https://content.gitbook.com/content/ETNoAt35DpCBhinHpaRx/blobs/ZKK3VIwuJgrwBjVPfBmm/object-storage-lifecycle.png" alt="Lifecycle card with an active rule"><figcaption></figcaption></figure>

1. Click **New rule**.
2. Under **Where to apply**, choose the whole bucket or only a folder or prefix, such as `tmp/`.
3. Select what the rule should do and the number of days.
4. Click **Review** and then **Save rule**.

<figure><img src="https://content.gitbook.com/content/ETNoAt35DpCBhinHpaRx/blobs/s3o7VC7Sl3OYL0Yv5Q5z/object-storage-lifecycle-rule.png" alt="Lifecycle rule form with scope and deadlines"><figcaption></figcaption></figure>

| Action                       | What it does                                                                       |
| ---------------------------- | ---------------------------------------------------------------------------------- |
| Delete old files             | Removes files after the deadline, counted from upload                              |
| Delete old versions          | Deletes old versions and can keep the most recent ones                             |
| Clean up interrupted uploads | Discards parts of large uploads that never finished                                |
| Clean up deletion records    | Removes leftovers from versioning. Only works on rules that don't delete old files |

**Clean up interrupted uploads** and **Clean up deletion records** are under **Advanced options**, where you can also name the rule. On buckets without versioning, **Delete old versions** is there too. Deadlines range from 1 to 3650 days. Once created, a rule can be edited, paused or deleted.

{% hint style="warning" %}
Files already past the deadline are deleted too. Automatic cleanup may happen up to a day after the deadline.
{% endhint %}

With versioning, combine **Delete old files** with **Delete old versions** to free up space.

***

## 🗑️ Empty or delete a bucket

Both actions are in the **Danger zone**, at the bottom of the bucket **Settings**.

<figure><img src="https://content.gitbook.com/content/ETNoAt35DpCBhinHpaRx/blobs/czD4jidtEqr0vEmddngD/object-storage-danger.png" alt="Danger zone with the Empty bucket and Delete bucket buttons"><figcaption></figcaption></figure>

* **Empty bucket** deletes all files, previous versions and pending uploads. The bucket itself stays.
* **Delete bucket** removes the bucket. If it still has content, the dashboard offers **Empty and delete**.

In both cases, confirm by typing the bucket name. Users with access only to that bucket are also removed when it is deleted.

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

Check that the user is active, has access to that bucket and that its permission allows the operation.

</details>

<details>

<summary>The browser blocks uploads on my website</summary>

Add your website's exact domain to the bucket CORS settings and use a signed URL that is still valid.

</details>

<details>

<summary>I cannot create another bucket</summary>

Your whole quota may already be reserved. Increase it in **Manage quota** or reduce another bucket's reserved space. Also check whether you have reached the limit of 50 buckets.

</details>

<details>

<summary>The bucket looks empty but still uses space</summary>

With versioning, old versions are kept. Use **Empty bucket** or a lifecycle rule to remove them.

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
