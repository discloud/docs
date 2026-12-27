---
description: Guia prático para hospedar aplicações Next.js na Discloud.
icon: 'n'
---

# Next.js

## 🧭 Introdução

Este guia passo a passo mostra como preparar, configurar e fazer o deploy de uma aplicação **Next.js** na Discloud.

Existem duas abordagens:

* **Servidor interno do Next.js (recomendada)** – use `next build` + `next start`. Essa opção suporta SSR, route handlers e rotas de API.
* **Export estático** – use `output: "export"` para gerar arquivos em `out/`, em sites sem SSR nem rotas de API.

{% hint style="info" %}
Este guia assume que você já tem um projeto Next.js funcionando localmente.
{% endhint %}

{% hint style="danger" %}
No Next.js na Discloud, defina **`distDir: "dist"`**. Quando o `discloud.config` tem `BUILD`, a Discloud espera a saída do build em `dist`. Se o projeto mantiver a pasta padrão `.next`, o start falha com `Could not find a production build in the '.next' directory`.
{% endhint %}

***

## 📋 Requisitos

{% hint style="success" %}
[Plano Platinum ou superior](https://discloud.com/plans) é necessário para hospedar websites ou APIs.
{% endhint %}

{% hint style="success" %}
[Um subdomínio deve ser criado](../../faq/general-questions/how-to-create-a-subdomain.md) antes do deploy.
{% endhint %}

{% hint style="danger" %}
Porta `8080` é obrigatória – As aplicações devem escutar nesta porta.
{% endhint %}

***

## 🧱 Pré-requisitos locais

Antes de continuar, você vai precisar:

* **Node.js** instalado na sua máquina.
* Um **projeto Next.js** criado (ex.: `npx create-next-app`).
* Uma **conta na Discloud** com **subdomínio configurado**.
* Opcionalmente: **Git**, **VSCode** e/ou **CLI da Discloud** para facilitar o fluxo.

Se ainda não tiver familiaridade com o ambiente, confira:

{% content-ref url="../../development-environment/local-environment/nodejs.md" %}
[nodejs.md](../../development-environment/local-environment/nodejs.md)
{% endcontent-ref %}

***

## 🚀 Deploy recomendado: servidor interno

Nesta opção, a Discloud instala as dependências e faz o build nos próprios servidores. Envie apenas o código-fonte.

{% stepper %}
{% step %}
**Defina `distDir` como `dist`**

Por padrão, o Next.js grava o build de produção em `.next`. Na Discloud, a saída do build precisa ir para `dist`.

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
Quando você roda `next build`, o Next.js pode atualizar o `tsconfig.json` para incluir `dist/types/**/*.ts`. Isso é esperado.
{% endhint %}
{% endstep %}

{% step %}
**Configure os scripts no `package.json`**

Dentro do seu [`package.json`](../../development-environment/supported-languages/javascript/package.json.md), use a porta `8080` no script `start`:

```json
{
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start -p 8080"
  }
}
```

O `next start` lê o `distDir` da configuração, então não é preciso nenhuma flag extra para iniciar a partir de `dist`.

{% hint style="danger" %}
O comando `start` precisa usar a porta `8080` (`next start -p 8080`). Essa é a porta exigida pela Discloud para websites.
{% endhint %}

Se o projeto usa TypeScript, mantenha o `typescript` em `dependencies`, e não em `devDependencies`:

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
**Teste localmente (opcional)**

```bash
npm install
npm run build
npm run start
```

Abra `http://localhost:8080` para confirmar que o build de produção funciona. Com `distDir: "dist"`, o build local cria `dist/`.
{% endstep %}

{% step %}
**Crie o `discloud.config`**

Na raiz do projeto:

```properties
NAME=meu-nextjs-app
TYPE=site
ID=meu-nextjs-app
MAIN=next.config.ts
BUILD=npm run build
START=npm run start
RAM=512
AUTORESTART=true
VERSION=latest
```

* `MAIN` deve apontar para o arquivo de configuração do Next.js: `next.config.ts`, `next.config.mjs` ou `next.config.js`.
* `BUILD=npm run build` executa o build do Next.js no servidor da Discloud e grava o resultado em `dist`.
* `ID` é o subdomínio registrado, sem `.discloud.app` ou `.discloud.dev`.
* `START=npm run start` executa `next start -p 8080`.

{% hint style="warning" %}
Não use `MAIN=package.json`. Em sites, o `MAIN` precisa ter uma extensão suportada, como `.ts`, `.js` ou `.mjs`. Ajuste o `ID` para o seu subdomínio registrado.
{% endhint %}

Para todas as opções, veja o guia do [`discloud.config`](../../configurations/discloud.config/).
{% endstep %}

{% step %}
**Compacte apenas o código-fonte**

Como a Discloud faz o build, não envie `dist/`, `.next/` nem `node_modules/`. Crie um [`.discloudignore`](../../configurations/.discloudignore.md) na raiz:

```
node_modules/
dist/
.next/
.env
.env.local
.git
```

{% hint style="info" %}
O arquivo `.discloudignore` funciona de forma semelhante a um `.gitignore`, mas é usado pela Discloud para ignorar arquivos no momento do upload.
{% endhint %}
{% endstep %}

{% step %}
**Envie o projeto**

Compacte o projeto e faça o upload por qualquer um dos métodos suportados. A Discloud executa `BUILD=npm run build` e depois `START=npm run start`.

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

## 🔐 Variáveis de ambiente

No Next.js, variáveis públicas devem começar com `NEXT_PUBLIC_` e são embutidas no bundle durante o `next build`.

Como o build roda na Discloud, cadastre esses valores no painel **antes** do deploy. Use o prefixo `BUILD_` para que o valor exista durante o build. A Discloud remove o prefixo automaticamente.

* Defina variáveis pelo **Painel da Discloud**, **CLI** ou **API**.
* Segredos usados só no servidor podem ficar sem o prefixo `BUILD_`.

Exemplo no painel:

```env
BUILD_NEXT_PUBLIC_API_URL=https://meu-backend.discloud.app
API_SECRET_TOKEN=nao-colocar-no-front
```

No código, leia o nome sem o prefixo:

```js
const apiUrl = process.env.NEXT_PUBLIC_API_URL;
```

Veja o guia completo de [variáveis de ambiente](../../platform-features/environment-variables.md).

***

## 🔄 Atualizando o app

A cada atualização, envie o novo `.zip` com os arquivos alterados. A Discloud executa `BUILD=npm run build` de novo, então você não precisa recompilar localmente nem gerenciar pastas de build.

***

## 🗂️ Estrutura final recomendada do projeto

```
my-next-app/
├─ discloud.config
├─ .discloudignore
├─ package.json
├─ next.config.ts
├─ public/
└─ app/ ou pages/
	 ├─ page.tsx
	 └─ api/
			└─ hello/
```

***

## 📦 Alternativa: export estático

Se o projeto não depende de SSR nem de rotas de API, você pode gerar um site estático na pasta `out/`.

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
NAME=meu-site-estatico
TYPE=site
ID=meu-site-estatico
MAIN=out/index.html
START=npm run start
RAM=512
VERSION=latest
```

{% hint style="warning" %}
No export estático, gere a pasta `out/` localmente com `npm run build` e inclua essa pasta no `.zip`. Não use `BUILD` neste fluxo: a Discloud persiste a saída do build em `dist`, e o `start` serve `out/`.
{% endhint %}

{% hint style="info" %}
Sites estáticos costumam consumir **menos RAM** e são ideais para blogs, landing pages e documentações simples. A maioria dos apps Next.js deve usar o servidor interno.
{% endhint %}

***

## 🛠️ Troubleshooting (erros comuns)

|                                                                |                                                                                                                                                                                   |
| -------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Could not find a production build in the `.next` directory** | O projeto ainda gera o build em `.next`. Adicione `distDir: "dist"` ao `next.config.ts`, `next.config.mjs` ou `next.config.js` e faça o deploy de novo com `BUILD=npm run build`. |
| **Erro no `discloud.config` / arquivo principal**              | Confira o `MAIN`. Aponte para `next.config.ts`, `next.config.mjs` ou `next.config.js`, e confirme `TYPE=site` e um `ID` registrado válido.                                        |
| **O build falha com erro de TypeScript**                       | Mova o `typescript` para `dependencies`.                                                                                                                                          |
| **Aplicação não abre / porta errada**                          | Confirme que o script de start é `next start -p 8080`.                                                                                                                            |
| **Erro de plano / permissão**                                  | Confirme se sua conta possui o **plano correto** para websites/APIs.                                                                                                              |
| **Subdomínio não configurado**                                 | Certifique-se de ter seguido o guia de **subdomínio** antes do deploy.                                                                                                            |
| **Erros de build**                                             | Execute localmente `npm run build` e corrija qualquer erro antes de enviar. Confira se todas as **dependências** estão listadas no `package.json`.                                |
| **Erros ao iniciar (`START`)**                                 | Verifique se o script `start` está correto. Acompanhe os **logs da Discloud** para ver a mensagem de erro exata.                                                                  |
