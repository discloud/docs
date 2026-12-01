---
description: >-
  Store and serve public files through Discloud CDN. Quota is an add-on
  independent from the bots and sites plan.
icon: cloud
tags:
  - new
---

# CDN

## 📦 What is the CDN?

Discloud CDN is **public file storage** for your account. You upload images, assets, documents or any static file and get a public URL on `cdn.discloud.com`.

It does **not** use the RAM or disk of the bots and sites plan. Quota comes from the [CDN add-on](addons.md): you pay for **stored GB**. Ingress and egress are unlimited, with no bandwidth charge.

{% hint style="info" %}
File reads are public. Anyone with the URL can download. Do not store secrets, tokens or private backups on the CDN.
{% endhint %}

***

## 📍 Where to find it

[Discloud Dashboard](https://discloud.com/dashboard) → **CDN**.

* Browse account files and folders
* Upload (simple or multipart for large files)
* Create / delete folders
* See add-on usage and quota

Buying and resizing quota is under **Subscription → Add-ons** (**CDN** type). Details: [Add-ons](addons.md).

To automate uploads and management, see the [CDN API](../api-and-sdks/api-overview/cdn.md).

***

## 📋 Requirements

{% hint style="success" %}
**Active CDN add-on** – Without the add-on (or with 0 GB), the dashboard and API reject writes. Public reads of existing URLs can still work while the object exists.
{% endhint %}

There is no minimum bots/sites plan to use CDN. Free or any plan can buy the add-on.

***

## 💾 Quota

| Item             | Value                         |
| ---------------- | ----------------------------- |
| Unit             | Stored GB                     |
| Purchase minimum | **50 GB**                     |
| Step             | **50 GB**                     |
| Bandwidth        | Unlimited (no traffic charge) |

The dashboard shows the **used** space, the **quota** and what **remains**. If the file does not fit in free space, upload fails.

{% hint style="warning" %}
Canceling the CDN add-on removes write quota. Plan what to do with files before canceling.
{% endhint %}

***

## 🔗 Public URLs

Every file gets a public URL in this format:

```
https://cdn.discloud.com/{id}/{relative/path}
```

Examples:

| Path in dashboard / API | Public URL                                        |
| ----------------------- | ------------------------------------------------- |
| `images/logo.png`       | `https://cdn.discloud.com/{id}/images/logo.png`   |
| `brand/favicon.ico`     | `https://cdn.discloud.com/{id}/brand/favicon.ico` |

On upload you send **only** the relative path. The `{id}` segment is part of the URL returned by the dashboard or API. **Copy that URL** instead of building the prefix yourself.

***

## 📁 Path rules

| Rule      | Detail                                          |
| --------- | ----------------------------------------------- |
| Format    | Relative, **no** leading `/`                    |
| Segments  | Letters, numbers, `.`, `_`, `-`                 |
| Forbidden | `..`, `//`, spaces, accents, special characters |
| Folders   | Max **8** levels, path up to **512** characters |

Valid: `logo.png`, `images/goto.png`, `a/b/c/file.webp`

Invalid: `/logo.png`, `../x`, `my folder/a.png`

***

## ⬆️ Upload

You can upload in **two ways**. Both use the same quota and path rules. Only the interface changes.

| Way           | Where                                                              | When to use                                                                                     |
| ------------- | ------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------- |
| **Dashboard** | [discloud.com/dashboard](https://discloud.com/dashboard) → **CDN** | Manual use: pick a file, folders, and copy the URL in the UI                                    |
| **API**       | `https://api.discloud.app/v2/cdn/...` with the `api-token` header  | Automation, scripts, CI/CD, or your app. See the [CDN API](../api-and-sdks/api-overview/cdn.md) |

{% tabs %}
{% tab title="Via dashboard" %}
1. Open the [Dashboard](https://discloud.com/dashboard) → **CDN**.
2. Create folders if you want structure (`images/`, `docs/`, …).
3. Upload the file to the desired path.
4. Copy the public URL shown in the UI and use it in your site, bot or app.

Files **≤ \~100 MB**: simple upload on the same screen.

Files **> \~100 MB**: the dashboard handles the multipart flow in the UI.
{% endtab %}

{% tab title="Via API" %}
Use the [public CDN API](../api-and-sdks/api-overview/cdn.md) with your `api-token`.

* File **≤ \~100 MB**: `PUT /cdn/upload`, sending `path`, `size` (bytes) and the file.
* File **> \~100 MB**: **multipart** flow (`POST /cdn/multipart` → parts → `complete`). Intermediate parts are at least \~5 MB, and each HTTP body is capped around \~100 MB.

The platform checks quota before accepting the upload. The response returns the public URL. Use that URL instead of building the `{id}` prefix yourself.
{% endtab %}
{% endtabs %}

{% stepper %}
{% step %}
**Buy quota**

In Subscription → Add-ons (or from CDN itself), enable the **CDN** add-on with at least 50 GB.
{% endstep %}

{% step %}
**Choose how to upload**

**Dashboard:** Dashboard → **CDN**, upload in the interface.

**API:** `/v2/cdn` endpoints documented in the [CDN API](../api-and-sdks/api-overview/cdn.md).
{% endstep %}

{% step %}
**Use the public URL**

After upload, copy the URL returned (dashboard or API) and use it in your site, bot or app.
{% endstep %}
{% endstepper %}

***

## 🛠️ What you can do

| Action        | Effect                            |
| ------------- | --------------------------------- |
| List          | Browse folders and files          |
| Upload        | Publish the file on the CDN URL   |
| Overwrite     | May replace an existing path      |
| Create folder | Empty folder marker               |
| Delete file   | Removes one path                  |
| Delete folder | Removes everything under a prefix |

***

## 🚫 What CDN is not

* Not the disk of your applications or [VPS](../getting-started/vps.md).
* Not private storage. Don't use it for backups or sensitive files.
* Does not authenticate downloads: the URL is public.
* Does not replace [custom domain](custom-domain.md) or site [Edge](edge.md).

***

## 🧭 Next steps

{% content-ref url="addons.md" %}
[addons.md](addons.md)
{% endcontent-ref %}

{% content-ref url="../api-and-sdks/api-overview/cdn.md" %}
[cdn.md](../api-and-sdks/api-overview/cdn.md)
{% endcontent-ref %}
