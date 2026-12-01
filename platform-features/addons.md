---
description: >-
  Add-ons are billed separately from your plan: extra quota you buy when you
  need it, without changing plans.
icon: puzzle-piece
tags:
  - new
---

# Add-ons

## ➕ What is an add-on?

An **add-on** on Discloud is an **extra** resource, **independent from the plan**.

* The **plan** defines what the account can do with bots, sites, application RAM, managed databases, and so on.
* The **add-on** is a separate subscription: you pick how many GB you want and pay for that, on top of the plan you already have.

Changing plans does **not** automatically include CDN or VPS quota. Buying an add-on does **not** change the plan.

{% hint style="info" %}
The add-ons available today are **CDN** (public storage) and **VPS quota** (RAM + SSD for machines).
{% endhint %}

***

## 📍 Where to find it

[Discloud Dashboard](https://discloud.com/dashboard) → **Subscription** → **Add-ons** section.

* **CDN** shows up in the add-ons list, where you buy and adjust the GB.
* **VPS quota** (RAM + SSD) is bought and adjusted under **VPS → Buy resources**. RAM and SSD go into the same payment.

***

## 📦 Available add-ons

### ☁️ CDN

|                |                                                    |
| -------------- | -------------------------------------------------- |
| Purpose        | Store and serve public files on `cdn.discloud.com` |
| Unit           | Stored GB                                          |
| Minimum / step | 50 GB / in steps of 50 GB                          |
| Bandwidth      | Unlimited                                          |

Usage details: [CDN](cdn.md).

### 🖥️ VPS quota (RAM + SSD)

|                |                                                                             |
| -------------- | --------------------------------------------------------------------------- |
| Purpose        | Memory and disk reserve to create [VPS machines](../getting-started/vps.md) |
| Unit           | GB of RAM and GB of NVMe SSD                                                |
| Minimum / step | RAM 4 GB (steps of 4) · SSD 50 GB (steps of 50)                             |
| Billing        | Both are bought **together**                                                |

Buying quota does **not** create a machine. Creating a machine does **not** open a new plan: it only reserves GB you already have in your quota.

{% hint style="danger" %}
Canceling the VPS quota subscription **destroys every VPS machine** on the account.
{% endhint %}

Usage details: [VPS](../getting-started/vps.md).

***

## 💳 How billing works

| Concept      | Plan                                             | Add-on                                                    |
| ------------ | ------------------------------------------------ | --------------------------------------------------------- |
| What it caps | Applications, sites, databases and plan features | Only that product's quota                                 |
| Subscription | One (the plan)                                   | Another one, separate from the plan                       |
| Increase     | Plan upgrade                                     | Buy more GB                                               |
| Decrease     | Downgrade (plan rules)                           | Only down to what is already **in use**                   |
| Cancel       | Affects applications and sites per plan rules    | Affects only that add-on (for VPS, destroys the machines) |

Renewal and prorated amounts follow the dashboard's **Subscription** flow, with the payment methods available for your account.

***

## 🧭 Plan or add-on: examples

| Situation                              | What to do                                                                                                                                         |
| -------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| Host a site                            | **Platinum** plan or higher, which already includes the Discloud [subdomain](../faq/general-questions/how-to-create-a-subdomain.md). Not an add-on |
| Also want your own domain on the site  | **Optional.** **Diamond** plan or higher + [custom domain](custom-domain.md)                                                                       |
| Serve static images with a public URL  | **CDN** add-on                                                                                                                                     |
| Get a Linux machine with root over SSH | **VPS quota** add-on + create the machine                                                                                                          |

***

## 🚫 What an add-on doesn't do

* It doesn't replace the plan. On its own, it doesn't unlock sites, managed databases, Edge, etc.
* It doesn't mix quotas. CDN GB don't become bot RAM, and VPS RAM doesn't become application RAM.
* It isn't generic credit. Each add-on has its own type and rules.
