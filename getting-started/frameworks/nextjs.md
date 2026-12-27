---
description: Practical guide to host Next.js applications on Discloud.
icon: 'n'
---

# Next.js

## 🧭 Introduction

This step-by-step guide shows how to prepare, configure, and deploy a **Next.js** application on Discloud.

There are two approaches:

* **Built-in Next.js server (recommended)** – use `next build` + `next start`. This option supports SSR, route handlers, and API routes.
* **Static export** – use `output: "export"` to generate files in `out/`, for sites without SSR or API routes.

{% hint style="info" %}
This guide assumes you already have a Next.js project running locally.
{% endhint %}

{% hint style="danger" %}
For Next.js on Discloud, set **`distDir: "dist"`**. When `discloud.config` has `BUILD`, Discloud expects the build output in `dist`. If the project keeps the default `.next` folder, startup fails with `Could not find a production build in the '.next' directory`.
{% endhint %}

***

## 📋 Requirements

{% hint style="success" %}
A [Platinum plan or higher](https://discloud.com/plans) is required to host websites or APIs.
{% endhint %}

{% hint style="success" %}
[A subdomain must be created](../../faq/general-questions/how-to-create-a-subdomain.md) before deployment.
{% endhint %}

{% hint style="danger" %}
Port `8080` is mandatory – applications must listen on this port.
{% endhint %}

***

## 🧱 Local prerequisites

Before continuing, you will need:

* **Node.js** installed on your machine.
* A **Next.js project** created (e.g. `npx create-next-app`).
* A **Discloud account** with a **configured subdomain**.
* Optionally: **Git**, **VSCode**, and/or the **Discloud CLI** to make the workflow easier.

If you are not yet familiar with the local environment, check:

{% content-ref url="../../development-environment/local-environment/nodejs.md" %}
[nodejs.md](../../development-environment/local-environment/nodejs.md)
{% endcontent-ref %}

***

## 🚀 Recommended deploy: built-in server

In this option, Discloud installs dependencies and builds the app on its own servers. Upload source files only.

{% stepper %}
{% step %}
**Set `distDir` to `dist`**

By default, Next.js writes the production build to `.next`. On Discloud, the build output must go to `dist`.

{% tabs %}
{% tab title="next.config.ts" %}
```ts
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  distDir: "dist",
};

export default nextConfig;
```
{% endtab %}

{% tab title="next.config.mjs" %}
```js
/** @type {import('next').NextConfig} */
const nextConfig = {
  distDir: "dist",
};

export default nextConfig;
```
{% endtab %}

{% tab title="next.config.js" %}
```js
/** @type {import('next').NextConfig} */
const nextConfig = {
  distDir: "dist",
};

module.exports = nextConfig;
```
{% endtab %}
{% endtabs %}

{% hint style="info" %}
When you run `next build`, Next.js may update `tsconfig.json` to include `dist/types/**/*.ts`. That is expected.
{% endhint %}
{% endstep %}

{% step %}
**Configure the scripts in `package.json`**

Inside your [`package.json`](../../development-environment/supported-languages/javascript/package.json.md), use port `8080` in the `start` script:

```json
{
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start -p 8080"
  }
}
```

`next start` reads `distDir` from the config, so you do not need an extra flag to start from `dist`.

{% hint style="danger" %}
The `start` script must use port `8080` (`next start -p 8080`). That is the port Discloud requires for websites.
{% endhint %}

If the project uses TypeScript, keep `typescript` in `dependencies`, not in `devDependencies`:

```json
{
  "dependencies": {
    "next": "16.5.3",
    "react": "19.3.1",
    "react-dom": "19.3.1",
    "typescript": "^5.9.3"
  }
}
```
{% endstep %}

{% step %}
**Test locally (optional)**

```bash
npm install
npm run build
npm run start
```

Open `http://localhost:8080` to confirm that the production build works. With `distDir: "dist"`, the local build creates `dist/`.
{% endstep %}

{% step %}
**Create `discloud.config`**

In the project root:

```properties
NAME=my-nextjs-app
TYPE=site
ID=my-nextjs-app
MAIN=next.config.ts
BUILD=npm run build
START=npm run start
RAM=512
AUTORESTART=true
VERSION=latest
```

* `MAIN` must point to the Next.js config file: `next.config.ts`, `next.config.mjs`, or `next.config.js`.
* `BUILD=npm run build` runs the Next.js build on Discloud and writes the result to `dist`.
* `ID` is the registered subdomain, without `.discloud.app` or `.discloud.dev`.
* `START=npm run start` runs `next start -p 8080`.

{% hint style="warning" %}
Do not use `MAIN=package.json`. For sites, `MAIN` needs a supported extension such as `.ts`, `.js`, or `.mjs`. Change `ID` to your registered subdomain.
{% endhint %}

For every option, see the [`discloud.config`](../../configurations/discloud.config/) guide.
{% endstep %}

{% step %}
**Zip source files only**

Because Discloud builds the app, do not upload `dist/`, `.next/`, or `node_modules/`. Create a [`.discloudignore`](../../configurations/.discloudignore.md) in the project root:

```
node_modules/
dist/
.next/
.env
.env.local
.git
```

{% hint style="info" %}
The `.discloudignore` file works similarly to `.gitignore`, but it is used by Discloud to ignore files at upload time.
{% endhint %}
{% endstep %}

{% step %}
**Upload the project**

Zip the project and upload it with any supported method. Discloud runs `BUILD=npm run build` and then `START=npm run start`.

{% content-ref url="../../deployment-methods/dashboard.md" %}
[dashboard.md](../../deployment-methods/dashboard.md)
{% endcontent-ref %}

{% content-ref url="../../deployment-methods/discord-bot/" %}
[discord-bot](../../deployment-methods/discord-bot/)
{% endcontent-ref %}

{% content-ref url="../../deployment-methods/visual-studio-code.md" %}
[visual-studio-code.md](../../deployment-methods/visual-studio-code.md)
{% endcontent-ref %}

{% content-ref url="../../deployment-methods/cli.md" %}
[cli.md](../../deployment-methods/cli.md)
{% endcontent-ref %}
{% endstep %}
{% endstepper %}

***

## 🔐 Environment variables

In Next.js, public variables must start with `NEXT_PUBLIC_` and are embedded in the bundle during `next build`.

Because the build runs on Discloud, add these values in the dashboard **before** deploying. Use the `BUILD_` prefix so the value exists during the build. Discloud removes the prefix automatically.

* Define variables via the **Discloud Dashboard**, **CLI**, or **API**.
* Secrets used only on the server can stay without the `BUILD_` prefix.

Example in the dashboard:

```env
BUILD_NEXT_PUBLIC_API_URL=https://my-backend.discloud.app
API_SECRET_TOKEN=do-not-put-in-frontend
```

In code, read the name without the prefix:

```js
const apiUrl = process.env.NEXT_PUBLIC_API_URL;
```

See the full [environment variables](../../platform-features/environment-variables.md) guide.

***

## 🔄 Updating the app

On each update, upload a new `.zip` with the changed files. Discloud runs `BUILD=npm run build` again, so you do not need to rebuild locally or manage build folders.

***

## 🗂️ Recommended final project structure

```
my-next-app/
├─ discloud.config
├─ .discloudignore
├─ package.json
├─ next.config.ts
├─ public/
└─ app/ or pages/
	 ├─ page.tsx
	 └─ api/
			└─ hello/
```

***

## 📦 Alternative: static export

If the project does not depend on SSR or API routes, you can generate a static site in the `out/` folder.

{% code title="next.config.js" %}
```javascript
/** @type {import('next').NextConfig} */
const nextConfig = {
  output: "export",
};

module.exports = nextConfig;
```
{% endcode %}

```json
{
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "npx serve -s out -l 8080"
  }
}
```

```properties
NAME=my-static-site
TYPE=site
ID=my-static-site
MAIN=out/index.html
START=npm run start
RAM=512
VERSION=latest
```

{% hint style="warning" %}
For static export, generate the `out/` folder locally with `npm run build` and include that folder in the `.zip`. Do not use `BUILD` in this flow: Discloud persists build output in `dist`, and `start` serves `out/`.
{% endhint %}

{% hint style="info" %}
Static sites usually consume **less RAM** and are ideal for blogs, landing pages, and simple documentation. Most Next.js apps should use the built-in server.
{% endhint %}

***

## 🛠️ Troubleshooting (common errors)

|                                                                |                                                                                                                                                                                   |
| -------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Could not find a production build in the `.next` directory** | The project is still writing the build to `.next`. Add `distDir: "dist"` to `next.config.ts`, `next.config.mjs`, or `next.config.js` and deploy again with `BUILD=npm run build`. |
| **Error in `discloud.config` / main file**                     | Check `MAIN`. Point it to `next.config.ts`, `next.config.mjs`, or `next.config.js`, and confirm `TYPE=site` and a valid registered `ID`.                                          |
| **The build fails with a TypeScript error**                    | Move `typescript` to `dependencies`.                                                                                                                                              |
| **App does not open / wrong port**                             | Confirm that the start script is `next start -p 8080`.                                                                                                                            |
| **Plan / permission error**                                    | Confirm that your account has the **correct plan** for websites/APIs.                                                                                                             |
| **Subdomain not configured**                                   | Make sure you followed the **subdomain** guide before deploying.                                                                                                                  |
| **Build errors**                                               | Run `npm run build` locally and fix any errors before uploading. Check that all **dependencies** are listed in `package.json`.                                                    |
| **Errors when starting (`START`)**                             | Verify that the `start` script is correct. Follow the **Discloud logs** to see the exact error message.                                                                           |
