---
description: Configure your domain for your Discloud hosted application.
icon: globe
---

# Custom Domain

## 🧭 Overview

You can map your own domain (e.g. `yourdomain.com`) or a subdomain (e.g. `dash.yourdomain.com`) to an application hosted on Discloud.

The current standard is a single **CNAME** record pointing to the target shown in the dashboard (usually `hosting.discloud.app`). Do **not** use **A** records / IPs anymore.

{% hint style="info" %}
**Subdomain and custom domain.** On [Platinum, Diamond and higher](https://discloud.com/plans), the site is already reachable on the [subdomain](../faq/general-questions/how-to-create-a-subdomain.md) Discloud provides (`.discloud.app`, `.discloud.dev`, and others in the future). That subdomain **stays available** and is not replaced by your own domain.

A **custom domain** is **optional**: only if you want to point _your_ domain at the application, and that requires [Diamond or higher](https://discloud.com/plans).
{% endhint %}

***

## 📋 Requirements

{% hint style="success" %}
[Platinum plan or higher](https://discloud.com/plans) – required to host websites or APIs (via a Discloud subdomain included with the plan).
{% endhint %}

{% hint style="success" %}
[Diamond plan or higher](https://discloud.com/plans) – required **only** if you add a **custom domain** (optional) to the application.
{% endhint %}

{% hint style="success" %}
[App already hosted](../getting-started/websites-and-apis.md) using a Discloud subdomain (e.g. `example.discloud.app`)
{% endhint %}

{% hint style="success" %}
A registered domain you control (Cloudflare, Hostinger, GoDaddy, Namecheap, etc.)
{% endhint %}

{% hint style="success" %}
Ability to create a **CNAME** record (or ALIAS / CNAME flattening at the apex)
{% endhint %}

***

## 🏗️ Add Your Domain (Dashboard)

{% stepper %}
{% step %}
Open the [Discloud Dashboard](https://discloud.com/dashboard) → [`Domains`](https://discloud.com/dashboard/domains) section.
{% endstep %}

{% step %}
Click **+ Add domain** and enter your domain (e.g. `yourdomain.com`). Optionally specify a subdomain (e.g. `dash`).
{% endstep %}

{% step %}
Open **See DNS** (or equivalent) and copy the **CNAME target** shown in the panel. Use that exact value.
{% endstep %}
{% endstepper %}

<figure><img src="../.gitbook/assets/custom-domain-settings.png" alt="Discloud Domains dashboard"><figcaption></figcaption></figure>

***

## ✅ Configure DNS (CNAME)

Create **one** CNAME. The **Value / Target** is what the dashboard shows (common example: `hosting.discloud.app`).

{% tabs %}
{% tab title="Subdomain" %}
**Example: `dash.yourdomain.com`**

| Type  | Name   | Value (example)        |
| ----- | ------ | ---------------------- |
| CNAME | `dash` | `hosting.discloud.app` |

Repeat for other subdomains (`api`, `app`, etc.), each with the target shown in the panel.
{% endtab %}

{% tab title="Root domain (apex)" %}
**Example: `yourdomain.com`**

| Type  | Name                   | Value (example)        |
| ----- | ---------------------- | ---------------------- |
| CNAME | `@` (or provider root) | `hosting.discloud.app` |

{% hint style="info" %}
Not every provider allows a CNAME at the apex. On **Cloudflare**, use a CNAME on `@` (CNAME flattening). Elsewhere, use **ALIAS** / **ANAME** to the same target when available. Another option is to point `www` and redirect the apex.
{% endhint %}
{% endtab %}
{% endtabs %}

{% hint style="success" %}
#### **Cloudflare: proxy (orange cloud)**

If your domain’s DNS is on **Cloudflare**, you **can leave the proxy enabled** (**orange** cloud). That is compatible with Discloud custom domains.

**DNS only** (grey cloud) also works if you prefer.
{% endhint %}

{% hint style="warning" %}
Do not mix a CNAME with old **A** records on the same name. Remove legacy IPs for that hostname before publishing the CNAME.
{% endhint %}

***

## 🔄 Rebuild the App

After DNS propagates, open the linked app and trigger **Rebuild** so the binding becomes active.

<div data-full-width="false"><figure><img src="../.gitbook/assets/custom-domain-subdomain.png" alt="App list showing custom domain"><figcaption></figcaption></figure> <figure><img src="../.gitbook/assets/custom-domain-rebuild.png" alt=""><figcaption></figcaption></figure></div>

***

### 📡 **DNS Propagation**

* DNS changes typically propagate within a few minutes.
* **TTL** and resolver cache may delay the update.
* To verify worldwide: [dnschecker.org](https://dnschecker.org/) (record type **CNAME**).
* If some locations still show old records, wait and check again.

<figure><img src="../.gitbook/assets/custom-domain-dns-propagation.png" alt="DNS propagation check"><figcaption></figcaption></figure>

***

## 🛡️ Control traffic with Edge

With the domain active, you can block paths, put the site in maintenance, change headers and create redirects at the Discloud edge, before the request reaches the application.

{% content-ref url="edge.md" %}
[edge.md](edge.md)
{% endcontent-ref %}
