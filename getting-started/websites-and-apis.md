---
description: Learn how to host websites, APIs, and dashboards on Discloud using subdomains.
icon: globe-pointer
---

# Websites & APIs

## 🌐 What is a "Site" on Discloud?

On **Discloud**, any application that uses a **network port** and requires **external access** is considered a **Site**. This includes:

* 🖥️ **Websites** (Static or Dynamic)
* 🔌 **APIs** (REST, GraphQL, etc.)
* 📊 **Dashboards** (for Bots or standalone)
* 🤖 **Bots with Web Interfaces**

To allow external access, Discloud routes traffic through a proxy to **port 8080** and **host 0.0.0.0** of your application using a **subdomain** (e.g., `myapp.discloud.app`, `myapp.discloud.dev`, or another domain assigned by Discloud).

***

## ✅ Requirements

To host a website or API, you must meet these criteria:

{% hint style="success" %}
[**Platinum Plan or Higher**](https://discloud.com/plans) – Required for all `TYPE=site` applications.
{% endhint %}

{% hint style="success" %}
[**Subdomain**](../faq/general-questions/how-to-create-a-subdomain.md) – You must register a unique subdomain on Discloud. That free address stays available on Platinum, Diamond and higher.
{% endhint %}

{% hint style="info" %}
**Custom domain (optional).** It does not replace the Discloud subdomain. If you want to point _your_ domain at the site, that is only available from [Diamond](https://discloud.com/plans) — see [Custom Domain](../platform-features/custom-domain.md).
{% endhint %}

{% hint style="danger" %}
**Port 8080 & Host 0.0.0.0** – Your application **must** listen on port `8080` and host `0.0.0.0` to be accessible externally.
{% endhint %}

{% hint style="info" %}
[**`discloud.config`**](../configurations/discloud.config/) – Required for most deployment methods. If using the Discord Bot's [**Quick Setup**](../deployment-methods/discord-bot/#quick-setup-step-by-step-guide), the bot will guide you through the configuration.
{% endhint %}

{% hint style="info" %}
**RAM** – A minimum of **512MB** is recommended for web applications.
{% endhint %}

***

## 🚀 Step-by-Step Hosting Guide

{% stepper %}
{% step %}
**📡 Register a Subdomain**

Before deploying, you need to reserve your unique address by creating a Discloud subdomain. The domain is not fixed to `.discloud.app`: it can be `.discloud.app`, `.discloud.dev`, or other domains in the future, chosen automatically by Discloud when the subdomain is created.
{% endstep %}

{% step %}
**📝 Configure `discloud.config`**

Your [`discloud.config`](../configurations/discloud.config/) file tells Discloud how to handle your site. You must set `TYPE=site` and include your `ID`.

{% hint style="info" %}
If you are using the Discord Bot's **Quick Setup**, you don't need to create this file manually, the bot will ask for the subdomain and other details during the process.
{% endhint %}

```ini
NAME=MyAwesomeAPI
TYPE=site
ID=my-unique-subdomain
MAIN=src/index.js
RAM=512
VERSION=latest
```

* **`TYPE=site`**: Identifies the app as a web service.
* **`ID`**: Your registered subdomain name. **Do not** include the domain suffix such as `.discloud.app` or `.discloud.dev` (e.g., use `my-app`, not `my-app.discloud.app`).
* **`MAIN`**: The entry point of your application.
* **`RAM`**: Allocated memory (min. 512MB for sites).
{% endstep %}

{% step %}
**🏗️ Handling Build Processes**

If your application requires a build step (like React, Next.js, or TypeScript), you have two options:

{% tabs %}
{% tab title="Discloud Build (Recommended)" %}
Let Discloud handle the build process during deployment. Add the `BUILD` command to your `discloud.config`.

```ini
BUILD=npm run build
START=npm run start
```
{% endtab %}

{% tab title="Local Build" %}
Build your project locally and upload the resulting files.

{% hint style="danger" %}
**Do not use a folder named `dist`** for your local build output. Discloud reserves the `dist` directory for its internal build process. Use a different name like `build`, `out`, or `output`.
{% endhint %}

In this case, ensure your `MAIN` or `START` points to the correct entry point within your build folder.
{% endtab %}
{% endtabs %}

{% hint style="info" %}
For Java applications, you **must** build locally and upload the `.jar` file. [See the Java build guide](../faq/general-questions/how-to-build-and-package-a-java-application.md).
{% endhint %}
{% endstep %}

{% step %}
**🚀 Upload and Deploy**

You can upload your project using any of our supported methods:

* 🖥️ [**Dashboard**](../deployment-methods/dashboard.md)
* ⌨️ [**CLI**](../deployment-methods/cli.md)
* 🟦 [**VS Code Extension**](../deployment-methods/visual-studio-code.md)
* 🤖 [**Discord Bot**](../deployment-methods/discord-bot/)
* 🐙 [**GitHub Integration**](../deployment-methods/github-integration.md)

{% hint style="info" %}
Before uploading, make sure to [compress your project correctly](../faq/general-questions/how-to-compress.md) and exclude unnecessary files using a [`.discloudignore`](../configurations/.discloudignore.md) file.
{% endhint %}
{% endstep %}
{% endstepper %}
