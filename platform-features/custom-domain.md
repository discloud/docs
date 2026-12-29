---
description: Configure seu domínio para sua aplicação hospedada na Discloud.
icon: globe
---

# Domínio Personalizado

## 🧭 Visão Geral

Você pode mapear seu próprio domínio (ex. `seudominio.com`) ou um subdomínio (ex. `dash.seudominio.com`) para uma aplicação hospedada na Discloud.

O padrão atual é um único registro **CNAME** apontando para o destino que o painel mostra (em geral `hosting.discloud.app`). Não use mais registros **A** / IPs.

{% hint style="info" %}
**Subdomínio e domínio personalizado.** Em [Platinum, Diamond e superiores](https://discloud.com/plans), o site já fica acessível pelo [subdomínio](../faq/general-questions/how-to-create-a-subdomain.md) que a Discloud fornece (`.discloud.app`, `.discloud.dev` e outros no futuro). Esse subdomínio **continua disponível** e não é trocado pelo domínio próprio.

O **domínio personalizado** é **opcional**: só quem quiser apontar o _seu_ domínio para a aplicação precisa dele, e isso exige [Diamond ou superior](https://discloud.com/plans).
{% endhint %}

***

## 📋 Requisitos

{% hint style="success" %}
[Plano Platinum ou superior](https://discloud.com/plans) – necessário para hospedar websites ou APIs (via subdomínio Discloud, incluso no plano).
{% endhint %}

{% hint style="success" %}
[Plano Diamond ou superior](https://discloud.com/plans) – necessário **somente** se você for adicionar um **domínio personalizado** (opcional) à aplicação.
{% endhint %}

{% hint style="success" %}
[Aplicação já hospedada](../getting-started/websites-and-apis.md) usando um subdomínio da Discloud (ex. `exemplo.discloud.app`)
{% endhint %}

{% hint style="success" %}
Um domínio registrado que você controla (Cloudflare, Hostinger, GoDaddy, Namecheap, etc.)
{% endhint %}

{% hint style="success" %}
Capacidade de criar um registro **CNAME** (ou ALIAS / CNAME flattening no apex)
{% endhint %}

***

## 🏗️ Adicione Seu Domínio (Painel)

{% stepper %}
{% step %}
Abra o [Painel da Discloud](https://discloud.com/dashboard) → seção [`Domínios`](https://discloud.com/dashboard/domains).
{% endstep %}

{% step %}
Clique em **+ Adicionar domínio** e digite seu domínio (ex. `seudominio.com`). Opcionalmente, especifique um subdomínio (ex. `dash`).
{% endstep %}

{% step %}
Clique em **Ver DNS** (ou equivalente) e copie o **destino CNAME** exibido no painel. Use exatamente esse valor.
{% endstep %}
{% endstepper %}

<figure><img src="../.gitbook/assets/custom-domain-settings.png" alt="Painel Domínios na Discloud"><figcaption></figcaption></figure>

***

## ✅ Configurar DNS (CNAME)

Crie **um** CNAME. O **Valor / Destino** é o que o painel mostra (exemplo comum: `hosting.discloud.app`).

{% tabs %}
{% tab title="Subdomínio" %}
**Exemplo: `dash.seudominio.com`**

| Tipo  | Nome   | Valor (exemplo)        |
| ----- | ------ | ---------------------- |
| CNAME | `dash` | `hosting.discloud.app` |

Repita o padrão para outros subdomínios (`api`, `app`, etc.), cada um com o destino indicado no painel.
{% endtab %}

{% tab title="Domínio raiz (apex)" %}
**Exemplo: `seudominio.com`**

| Tipo  | Nome                      | Valor (exemplo)        |
| ----- | ------------------------- | ---------------------- |
| CNAME | `@` (ou raiz do provedor) | `hosting.discloud.app` |

{% hint style="info" %}
Nem todo provedor aceita CNAME na raiz. Na **Cloudflare**, use CNAME em `@` (CNAME flattening). Em outros DNS, use **ALIAS** / **ANAME** para o mesmo destino, se disponível. Outra opção é apontar um subdomínio (`www`) e redirecionar o apex.
{% endhint %}
{% endtab %}
{% endtabs %}

{% hint style="success" %}
#### **Cloudflare: proxy (nuvem laranja)**

Se o DNS do seu domínio estiver na **Cloudflare**, você **pode deixar o proxy ativado** (nuvem **laranja**). Isso é compatível com o domínio personalizado da Discloud.

Também funciona em **DNS only** (nuvem cinza), se preferir.
{% endhint %}

{% hint style="warning" %}
Não misture CNAME com registros **A** antigos no mesmo nome. Remova IPs legados (`75.x` / `99.x` etc.) desse hostname antes de publicar o CNAME.
{% endhint %}

***

## 🔄 Reconstruir a Aplicação

Após o DNS propagar, abra a aplicação vinculada e acione a **Reconstrução** para que a vinculação se torne ativa.

<div data-full-width="false"><figure><img src="../.gitbook/assets/custom-domain-subdomain.png" alt="Lista de aplicações mostrando domínio personalizado"><figcaption></figcaption></figure> <figure><img src="../.gitbook/assets/custom-domain-rebuild.png" alt=""><figcaption></figcaption></figure></div>

***

### 📡 **Propagação DNS**

* Mudanças de DNS normalmente se propagam em alguns minutos.
* **TTL** e cache do resolvedor podem atrasar a atualização.
* Para verificar no mundo todo: [dnschecker.org](https://dnschecker.org/) (tipo **CNAME**).
* Se alguns locais ainda mostrarem registros antigos, aguarde e confira de novo.

<figure><img src="../.gitbook/assets/custom-domain-dns-propagation.png" alt="Verificação de propagação DNS"><figcaption></figcaption></figure>

***

## 🛡️ Controlar o tráfego com o Edge

Com o domínio ativo, você pode bloquear caminhos, colocar o site em manutenção, mexer em headers e criar redirecionamentos na borda da Discloud, antes de o pedido chegar na aplicação.

{% content-ref url="edge.md" %}
[edge.md](edge.md)
{% endcontent-ref %}
