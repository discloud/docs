---
description: >-
  Armazene e sirva arquivos públicos pela CDN da Discloud. A cota é um add-on
  independente do plano de bots e sites.
icon: cloud
tags:
  - novo
---

# CDN

## 📦 O que é a CDN?

A CDN da Discloud é um **armazenamento de arquivos públicos** da sua conta. Você sobe imagens, assets, documentos ou qualquer arquivo estático e recebe uma URL pública em `cdn.discloud.com`.

Ela **não** usa a RAM nem o disco do plano de bots e sites. A cota vem do [add-on CDN](addons.md): você paga pelos **GB armazenados**. Tráfego de entrada e saída é ilimitado, sem cobrança por banda.

{% hint style="info" %}
A leitura dos arquivos é pública. Qualquer pessoa com a URL consegue baixar. Não guarde segredos, tokens nem backups privados na CDN.
{% endhint %}

***

## 📍 Onde fica

[Painel da Discloud](https://discloud.com/dashboard) → **CDN**.

* Lista arquivos e pastas da conta
* Upload (simples ou em partes para arquivos grandes)
* Criar / apagar pastas
* Ver o uso e a cota do add-on

A compra e o ajuste da cota ficam em **Assinatura → Add-ons** (tipo **CDN**). Detalhes em [Add-ons](addons.md).

Para automatizar uploads e gestão, veja a [API de CDN](../api-and-sdks/api-overview/cdn.md).

***

## 📋 Requisitos

{% hint style="success" %}
**Add-on CDN ativo** – Sem o add-on (ou com 0 GB), o painel e a API recusam escrita. A leitura pública de URLs já existentes continua possível enquanto o arquivo existir.
{% endhint %}

Não há plano mínimo de bots/sites para usar a CDN. Free ou qualquer plano pode contratar o add-on.

***

## 💾 Cota

| Item             | Valor                                |
| ---------------- | ------------------------------------ |
| Unidade          | GB armazenados                       |
| Mínimo na compra | **50 GB**                            |
| Degrau           | de **50 em 50 GB**                   |
| Banda            | Ilimitada (sem cobrança por tráfego) |

O painel mostra o espaço **usado**, a **cota** e o que **resta**. Se o arquivo não couber no espaço livre, o upload falha.

{% hint style="warning" %}
Cancelar o add-on CDN remove a cota de escrita. Planeje o que fazer com os arquivos antes de cancelar.
{% endhint %}

***

## 🔗 URLs públicas

Cada arquivo recebe uma URL pública neste formato:

```
https://cdn.discloud.com/{id}/{caminho/relativo}
```

Exemplos:

| Path no painel / API | URL pública                                       |
| -------------------- | ------------------------------------------------- |
| `images/logo.png`    | `https://cdn.discloud.com/{id}/images/logo.png`   |
| `brand/favicon.ico`  | `https://cdn.discloud.com/{id}/brand/favicon.ico` |

No upload você envia **só** o caminho relativo. O `{id}` faz parte da URL que o painel ou a API devolvem. **Copie essa URL** em vez de montar o prefixo à mão.

***

## 📁 Regras de path

| Regra     | Detalhe                                                 |
| --------- | ------------------------------------------------------- |
| Formato   | Relativo, **sem** `/` no início                         |
| Segmentos | Letras, números, `.`, `_`, `-`                          |
| Proibido  | `..`, `//`, espaços, acentos, caracteres especiais      |
| Pastas    | No máximo **8** níveis, path com até **512** caracteres |

Válidos: `logo.png`, `images/goto.png`, `a/b/c/file.webp`

Inválidos: `/logo.png`, `../x`, `minha pasta/a.png`

***

## ⬆️ Upload

O upload pode ser feito de **duas formas**. As duas usam a mesma cota e as mesmas regras de path. Só muda a interface.

| Forma      | Onde                                                               | Quando usar                                                                                                  |
| ---------- | ------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ |
| **Painel** | [discloud.com/dashboard](https://discloud.com/dashboard) → **CDN** | Uso manual: escolher arquivo, pastas e copiar a URL na interface                                             |
| **API**    | `https://api.discloud.app/v2/cdn/...` com header `api-token`       | Automação, scripts, CI/CD ou integração no seu app. Veja a [API de CDN](../api-and-sdks/api-overview/cdn.md) |

{% tabs %}
{% tab title="Pelo painel" %}
1. Abra o [Painel](https://discloud.com/dashboard) → **CDN**.
2. Crie pastas se quiser organizar (`images/`, `docs/`, …).
3. Faça o upload do arquivo no path desejado.
4. Copie a URL pública que a interface mostra e use no site, bot ou app.

Arquivos **≤ \~100 MB**: upload simples na própria tela.

Arquivos **> \~100 MB**: o painel trata o fluxo em partes (multipart) pela interface.
{% endtab %}

{% tab title="Pela API" %}
Use a [API pública de CDN](../api-and-sdks/api-overview/cdn.md) com o seu `api-token`.

* Arquivo **≤ \~100 MB**: `PUT /cdn/upload`, informando `path`, `size` (bytes) e o arquivo.
* Arquivo **> \~100 MB**: fluxo **multipart** (`POST /cdn/multipart` → partes → `complete`). Cada parte intermediária tem no mínimo \~5 MB, e o corpo de cada request HTTP fica limitado a \~100 MB.

A plataforma valida a cota antes de aceitar o envio. A resposta devolve a URL pública. Use essa URL, sem montar o prefixo `{id}` à mão.
{% endtab %}
{% endtabs %}

{% stepper %}
{% step %}
**Contratar a cota**

Em Assinatura → Add-ons (ou a partir da própria CDN), ative o add-on **CDN** com pelo menos 50 GB.
{% endstep %}

{% step %}
**Escolher como enviar**

**Painel:** Painel → **CDN**, upload na interface.

**API:** endpoints em `/v2/cdn` documentados na [API de CDN](../api-and-sdks/api-overview/cdn.md).
{% endstep %}

{% step %}
**Usar a URL pública**

Depois do envio, copie a URL retornada (painel ou API) e use no site, bot ou app.
{% endstep %}
{% endstepper %}

***

## 🛠️ O que dá para fazer

| Ação           | Efeito                               |
| -------------- | ------------------------------------ |
| Listar         | Navega pastas e arquivos da conta    |
| Upload         | Publica o arquivo na URL da CDN      |
| Sobrescrever   | Pode substituir um path já existente |
| Criar pasta    | Cria marcador de pasta vazia         |
| Apagar arquivo | Remove um path                       |
| Apagar pasta   | Remove tudo sob um prefixo           |

***

## 🚫 O que a CDN não é

* Não é o disco das suas aplicações nem da [VPS](../getting-started/vps.md).
* Não é um armazenamento privado. Não use para backups nem arquivos sensíveis.
* Não autentica download: a URL é pública.
* Não substitui [domínio personalizado](custom-domain.md) nem o [Edge](edge.md) do site.

***

## 🧭 Próximos passos

{% content-ref url="addons.md" %}
[addons.md](addons.md)
{% endcontent-ref %}

{% content-ref url="../api-and-sdks/api-overview/cdn.md" %}
[cdn.md](../api-and-sdks/api-overview/cdn.md)
{% endcontent-ref %}
