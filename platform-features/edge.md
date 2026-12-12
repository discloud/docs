---
description: >-
  Control your site's traffic at the Discloud edge with rules and redirects,
  before the request reaches the application.
icon: shield-halved
tags:
  - new
---

# Edge

## 🛡️ What is Edge?

Edge controls your site's traffic **before** the request reaches the application. Blocks, maintenance, headers, URL rewrites and redirects happen at the Discloud edge, on the app's [custom domain](custom-domain.md).

It does **not** replace the site's code. Whatever Edge handles, the app never even processes.

There are two tools:

| Tab           | What it is for                                                                                                |
| ------------- | ------------------------------------------------------------------------------------------------------------- |
| **Redirects** | Simple redirect: one path (or the whole domain) → another URL                                                 |
| **Rules**     | Conditions + actions. Block, respond at the edge, redirect by rule, rewrite URL, filter by IP, change headers |

***

## 📍 Where to find it

[Discloud Dashboard](https://discloud.com/dashboard) → application (**site**) → **Edge**.

***

## 📋 Requirements

{% hint style="success" %}
**Site** – The application must be a site (`TYPE=site`). Bots don't have Edge.
{% endhint %}

{% hint style="success" %}
[**Custom domain**](custom-domain.md) – Edge runs on your own domain. A free Discloud subdomain (`*.discloud.app`, `*.discloud.dev`, or others) does **not** have Edge.
{% endhint %}

{% hint style="success" %}
**Domain on the current format (CNAME)** – New domains use the current system (CNAME pointing). If the domain is still in the legacy format, open **Domains** on the app, remove it and add it again to migrate.
{% endhint %}

{% hint style="success" %}
[**Ruby plan or higher**](https://discloud.com/plans) – The site **owner's** plan is what counts. For an app shared through a Team, the member's plan doesn't count.
{% endhint %}

{% hint style="info" %}
**Permission** – Owner, admin or developer. A viewer can only look, if the screen opens.
{% endhint %}

***

## 🔀 Traffic order

Every visit goes through this order (current system):

```
request
  → domain valid and active?
  → Redirects (active)
  → Rules (active, by priority)
  → application (proxy)
```

1. **Redirects.** The platform checks **active** redirects, in list order. The **first** path match is applied and the visit stops there.
2. **Rules.** If no redirect matched, **active** rules are evaluated from **highest priority** to lowest. The **first** rule whose conditions all match is the one that applies; the ones below it don't run for that visit.
3. **Application.** Whatever is left goes on to the site as usual (with any rewrite/headers set by the rule).

{% hint style="warning" %}
Redirects run **before** rules. If an active `*` redirect exists, it catches the whole domain and rules never see that request.
{% endhint %}

***

## ↪️ Redirects

Use them when the rule is just: “this path on this domain goes to this URL”. You don't need to repeat the source host — the redirect applies to the app's custom domain.

### Fields

| Field                     | How to fill it in                                                                                                               |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| **Destination URL**       | Full address, with `https://`                                                                                                   |
| **Source path**           | `*` = whole domain; or a path. The `*` can only be **at the end** (`/docs*`). It must start with `/`, except for `*` on its own |
| **Type**                  | **301** permanent (definitive move, good for SEO) or **302** temporary (campaign, test)                                         |
| **Preserve path**         | The part of the URL after the match is passed on to the destination                                                             |
| **Preserve query string** | `?utm=...` and the rest are kept on the destination                                                                             |

Pausing a redirect does **not** delete it — it just stops applying.

### How to create

{% stepper %}
{% step %}
Open the app (site) → **Edge** → **Redirects** tab.
{% endstep %}

{% step %}
Click create / add redirect.
{% endstep %}

{% step %}
Fill in destination, source path, type (301 or 302) and whether to preserve path/query.
{% endstep %}

{% step %}
Save. Test by opening the path on the custom domain.
{% endstep %}
{% endstepper %}

### Examples

| Source                           | Destination                    | Effect                                                                      |
| -------------------------------- | ------------------------------ | --------------------------------------------------------------------------- |
| `*` + preserve path              | `https://www.example.com`      | `example.com/pricing?plan=pro` → `https://www.example.com/pricing?plan=pro` |
| `/docs*` without preserving path | `https://docs.example.com`     | Everything under `/docs...` lands on the docs home                          |
| `/promo*` type 302               | `https://campaign.example.com` | Temporary campaign redirect                                                 |
| `/old` without preserving path   | `https://example.com/new`      | Fixed swap of an old URL                                                    |

***

## 📜 Rules

A rule has a **name**, status (**active** or **paused**), **priority**, one or more **conditions** and one or more **actions**.

* **Conditions are an AND.** All of them must be true at the same time.
* **Actions run in the order** they appear in the rule.
* **Priority** is the order of the list. Moving a rule up makes it be checked earlier.

### How to create a rule

{% stepper %}
{% step %}
App (site) → **Edge** → **Rules** tab → create rule.
{% endstep %}

{% step %}
(Optional) Pick a **ready-made template** and adjust it. A template is only a draft — review before saving.
{% endstep %}

{% step %}
Set the **name** and whether the rule starts **active**.
{% endstep %}

{% step %}
Add the **conditions** (what must match).
{% endstep %}

{% step %}
Add the **actions** (what to do when it matches).
{% endstep %}

{% step %}
Save. If needed, **raise the priority** in the list so the rule is checked before the others.
{% endstep %}
{% endstepper %}

### 🎯 Conditions (matchers)

| Condition           | What it checks               | Example                                   |
| ------------------- | ---------------------------- | ----------------------------------------- |
| **URL path**        | `pathname`                   | starts with `/admin`                      |
| **HTTP method**     | `GET`, `POST`, …             | is `POST`                                 |
| **Header**          | request header               | `User-Agent` contains `bot`               |
| **Query string**    | URL parameters               | the `debug` key exists                    |
| **Visitor country** | country detected at the edge | is `BR`, or is not `BR` nor `PT`          |
| **Visitor IP**      | IP (or CIDR range)           | is in `203.0.113.10` or `198.51.100.0/24` |

**Common operators:** is, is not, starts with, ends with, contains, does not contain, has any value, is unknown.

**Visitor IP:** operators **is in the list** / **is not in the list**, with one or more IPv4 addresses or CIDRs (one per line in the form). Available on domains in the current format (CNAME).

{% hint style="info" %}
Several conditions in the same rule = **all** must match (logical AND). Example: path starts with `/admin` **and** country is `BR`.
{% endhint %}

### ⚡ Actions (handlers)

| Action                     | What it does                                                                                     |
| -------------------------- | ------------------------------------------------------------------------------------------------ |
| **Respond at the edge**    | Returns a status and a body **without** calling the app. E.g. `403` Forbidden, `503` maintenance |
| **Redirect**               | Sends the visitor to a URL (`301` permanent or `302` temporary)                                  |
| **Rewrite URL**            | Changes the path the **app** receives. The visitor still sees the original URL in the browser    |
| **Set response header**    | Adds/sets a response header (e.g. `X-Frame-Options: DENY`)                                       |
| **Remove response header** | Removes response headers (e.g. `Server`, `X-Powered-By`)                                         |

{% hint style="warning" %}
The **“replace text in response”** action **no longer exists**. If an old rule still lists it, delete or edit the rule and pick a supported action.
{% endhint %}

Actions like **respond** and **redirect** **stop** the request (the app does not run). **Rewrite** and **headers** can let the request continue to the app, already modified.

### Placeholders in redirect / rewrite

In redirect URLs (rule action) and rewrites, you can reuse the original request:

| Placeholder                    | Value                             |
| ------------------------------ | --------------------------------- |
| `{http.request.uri.path}`      | Path (`/blog/post`)               |
| `{http.request.uri.query}`     | Query string, **without** the `?` |
| `{http.request.uri}`           | Path + query (`/blog/post?x=1`)   |
| `{http.request.uri.path.dir}`  | Path directory (`/blog/`)         |
| `{http.request.uri.path.file}` | Final file segment (`post`)       |

Example of a redirect that keeps the path:

```
https://new.example.com{http.request.uri.path}
```

### 🧩 Ready-made templates

When creating a rule you can start from a template and adjust it:

* Block a path, a method, a User-Agent, a country or an **IP / CIDR**
* Allow only some countries (blocks the rest)
* Maintenance page (`503`)
* Conditional redirect and URL rewrite
* Security header / header removal
* Block when the `debug` query exists

{% hint style="warning" %}
A template is just a draft. Save after reviewing the name, conditions and actions.
{% endhint %}

### Practical examples

| Goal                   | Condition                  | Action                        |
| ---------------------- | -------------------------- | ----------------------------- |
| Block `/admin`         | path starts with `/admin`  | respond `403`                 |
| Maintenance            | path `*` / any             | respond `503` with a message  |
| Block a country        | country is `XX`            | respond `403`                 |
| Block an IP            | IP is in `203.0.113.10`    | respond `403`                 |
| Hide debug             | query `debug` exists       | respond `404`                 |
| Move an old path       | path starts with `/old`    | redirect `301` to the new URL |
| App sees another route | path starts with `/blog`   | rewrite to `/index.html`      |
| Security header        | (no condition or path `*`) | set `X-Frame-Options: DENY`   |

***

## ✅ Quick checklist

1. Site with a custom domain on the current format (CNAME) and Ruby+ plan.
2. Open **Edge** on the app.
3. Prefer **Redirects** for simple “path A → URL B”.
4. Use **Rules** when you need conditions (country, IP, header, method, query) or edge actions.
5. Remember: **redirects first**, then rules.
6. Test on the custom domain (not on the free subdomain).

***

## 🚫 What Edge doesn't do

* It doesn't protect [bots](../getting-started/bots.md), [databases](databases.md) or [VPS](vps.md).
* It doesn't work on a free Discloud [subdomain](../faq/general-questions/how-to-create-a-subdomain.md).
* It doesn't edit the app's code. A rewrite only changes the internal URL the app receives.
* It isn't a generic WAF: control is **only** what you configured in Redirects and Rules (including IP/CIDR blocking when you use that condition).
* A Team viewer can't create or edit.

***

## 🧭 Next steps

{% content-ref url="custom-domain.md" %}
[custom-domain.md](custom-domain.md)
{% endcontent-ref %}

{% content-ref url="../getting-started/websites-and-apis.md" %}
[websites-and-apis.md](../getting-started/websites-and-apis.md)
{% endcontent-ref %}
