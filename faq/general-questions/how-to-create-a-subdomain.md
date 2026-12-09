---
description: >-
  Aprenda como registrar e gerenciar subdomínios personalizados da Discloud para
  suas aplicações.
---

# Como criar um subdomínio?

## 🌐 O que é um Subdomínio da Discloud?

Na **Discloud**, qualquer app que utiliza uma **porta** e precisa de **acesso externo** através dela para ser acessado é considerada um site. Isso inclui bots com dashboards, dashboards, APIs, sites estáticos e dinâmicos, entre muitos outros…

Para permitir acesso externo ao seu app, a Discloud oferece a opção de criar um **subdomínio personalizado**. Esse subdomínio redireciona o tráfego através do proxy da Discloud para a **porta 8080** do seu app, permitindo que você e os usuários acessem o seu site de forma **segura e confiável**.

### 📡 Como funciona

<figure><img src="../../.gitbook/assets/subdomain-flow.png" alt="Fluxo do subdomínio da Discloud"><figcaption></figcaption></figure>

{% hint style="info" %}
#### **Qual domínio o subdomínio usa? (`.discloud.app`, `.discloud.dev` e outros)**

O domínio não é fixo em `.discloud.app`: o seu subdomínio pode ficar em `.discloud.app`, `.discloud.dev` ou em outros domínios que a Discloud vier a adicionar no futuro. Não é você que escolhe: a Discloud define o domínio automaticamente no momento da criação do subdomínio, conforme a demanda. No `discloud.config`, você usa sempre só o nome do subdomínio.
{% endhint %}

***

## ✅ Requisitos

Para registrar e usar um subdomínio da Discloud, você precisa atender aos seguintes requisitos:

{% hint style="success" %}
[Plano Platinum ou superior](https://discloud.com/plans) é necessário para hospedar sites ou APIs. O subdomínio Discloud está incluso em Platinum, Diamond e planos superiores.
{% endhint %}

{% hint style="success" %}
**Porta 8080 e host 0.0.0.0** – Sua aplicação deve escutar na porta 8080 e no host `0.0.0.0` para receber tráfego externo.
{% endhint %}

{% hint style="success" %}
**Discloud Config** – Seu app deve incluir um arquivo [discloud.config](../../configurations/discloud.config/) devidamente configurado.
{% endhint %}

***

## 🚀 Registre o seu Subdomínio

{% stepper %}
{% step %}
Abra o [Discloud Dashboard](https://discloud.com/dashboard).
{% endstep %}

{% step %}
Clique na aba `Domínios` no menu lateral da página da sua conta.

<figure><img src="../../.gitbook/assets/subdomain-create-tab.png" alt="Dashboard Subdomain tab"><figcaption></figcaption></figure>
{% endstep %}

{% step %}
Clique no botão `+ Criar subdomínio` para criar um novo subdomínio.

<figure><img src="../../.gitbook/assets/subdomain-create-button.png" alt="Add Subdomain button"><figcaption></figcaption></figure>
{% endstep %}

{% step %}
Insira o nome desejado para o subdomínio (ex.: `meuapp`, `dashboard`, `api`).

{% hint style="info" %}
#### **Regras para nomear o subdomínio**

* Entre **2 e 20 caracteres**
* Apenas letras minúsculas (a–z), números (0–9) e hífens (-)
* Não são permitidos espaços, underscores ou caracteres especiais
{% endhint %}
{% endstep %}

{% step %}
Seu subdomínio agora está registrado e seu estado aparecerá como **Livre**.
{% endstep %}
{% endstepper %}

***

## 📝 Configure seu [discloud.config](../../configurations/discloud.config/)

Depois que o seu subdomínio estiver registrado, você deve adicioná-lo ao arquivo `discloud.config` para que a Discloud possa direcionar o tráfego para o aplicativo correto.

Abra o arquivo `discloud.config` e localize o campo `ID`:

```ini
ID=seusubdominio
```

{% hint style="warning" %}
#### **Como especificar o subdomínio no arquivo `discloud.config`?**

Use apenas o nome do subdomínio, não o domínio completo (por exemplo, use `meuapp`, e não `meuapp.discloud.app`, `meuapp.discloud.dev` ou outro sufixo de domínio).

Exemplo:

<pre class="language-ini" data-title="discloud.config"><code class="lang-ini"><strong>ID=meuapp
</strong>TYPE=site
<a data-footnote-ref href="#user-content-fn-1"># ...</a>
</code></pre>
{% endhint %}

Após atualizar o `discloud.config`, **faça o deploy da sua aplicação** para que as alterações entrem em vigor.

{% content-ref url="https://app.gitbook.com/s/vUqkKIFudeQ2TQOirm35/deployment-methods" %}
[Formas de Deploy](https://app.gitbook.com/s/vUqkKIFudeQ2TQOirm35/deployment-methods)
{% endcontent-ref %}

***

## 🔄 Estados do Subdomínio

Seu subdomínio registrado pode ter dois estados:

{% hint style="info" %}
#### **🔵 Em uso**

* O subdomínio está **registrado e em uso**.
* Uma aplicação está atualmente em deploy e acessível no endereço atribuído na criação do subdomínio (ex.: `https://seusubdominio.discloud.app`, `https://seusubdominio.discloud.dev` ou outro domínio da Discloud).
* O tráfego está sendo roteado para a sua aplicação na porta 8080.
{% endhint %}

{% hint style="info" %}
#### **🟢 Livre**

* O subdomínio está **registrado e disponível**.
* Nenhuma aplicação está usando ele no momento.
* Você pode fazer o deploy de um app para ativá-lo a qualquer momento.
{% endhint %}

***

## 🌍 Acesse Seu Site

Quando seu subdomínio estiver **Em uso**, acesse-o pelo endereço exibido no painel (por exemplo, em `.discloud.app`, `.discloud.dev` ou outro domínio atribuído pela Discloud na criação):

```
https://seusubdominio.discloud.app
https://seusubdominio.discloud.dev
```

***

## ⚙️ Domínio Personalizado

Se quiser **também** apontar o seu próprio domínio (ex.: `seudominio.com`) para a aplicação — **opcional**, a partir do Diamond —, veja:

{% content-ref url="../../platform-features/custom-domain.md" %}
[custom-domain.md](../../platform-features/custom-domain.md)
{% endcontent-ref %}

O subdomínio Discloud **não é removido** quando você adiciona um domínio personalizado.

[^1]: **Nota:** Os **`...`** apenas indicam a continuação de outras opções anteriores ou subsequentes que não são relevantes para mencionar nesta página.
