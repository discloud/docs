---
description: >-
  Controle o tráfego do seu site na borda da Discloud com rules e redirects,
  antes de a requisição chegar na aplicação.
icon: shield-halved
tags:
  - novo
---

# Edge

## 🛡️ O que é o Edge?

O Edge controla o tráfego do seu site **antes** da requisição chegar na aplicação. Bloqueios, manutenção, headers, reescrita de URL e redirecionamentos acontecem na borda da Discloud, no [domínio personalizado](custom-domain.md) do app.

Ele **não** substitui o código do site. O que o Edge resolve, o app nem chega a processar.

Há duas ferramentas:

| Aba           | Para que serve                                                                                                            |
| ------------- | ------------------------------------------------------------------------------------------------------------------------- |
| **Redirects** | Redirecionamento simples: um caminho (ou o domínio inteiro) → outra URL                                                   |
| **Rules**     | Condições + ações. Bloquear, responder na borda, redirecionar com regra, reescrever URL, filtrar por IP, mexer em headers |

***

## 📍 Onde fica

[Painel da Discloud](https://discloud.com/dashboard) → aplicação (**site**) → **Edge**.

***

## 📋 Requisitos

{% hint style="success" %}
**Site** – A aplicação precisa ser um site (`TYPE=site`). Bots não têm Edge.
{% endhint %}

{% hint style="success" %}
[**Domínio personalizado**](custom-domain.md) – O Edge roda no seu domínio próprio. Subdomínio gratuito da Discloud (`*.discloud.app`, `*.discloud.dev` ou outros) **não** tem Edge.
{% endhint %}

{% hint style="success" %}
**Domínio no formato atual (CNAME)** – Domínios novos usam o sistema atual (apontamento CNAME). Se o domínio estiver no formato legado, abra **Domínios** no app, remova e adicione de novo para migrar.
{% endhint %}

{% hint style="success" %}
[**Plano Ruby ou superior**](https://discloud.com/plans) – Vale o plano do **dono** do site. Em app compartilhado por equipe, o plano do membro não conta.
{% endhint %}

{% hint style="info" %}
**Permissão** – Dono, admin ou developer. O Viewer só visualiza, se a tela abrir.
{% endhint %}

***

## 🔀 Ordem do tráfego

Cada visita passa nesta ordem (sistema atual):

```
pedido
  → domínio válido e ativo?
  → Redirects (ativos)
  → Rules (ativas, por prioridade)
  → aplicação (proxy)
```

1. **Redirects.** A plataforma testa os redirects **ativos**, na ordem da lista. O **primeiro** que bater no caminho é aplicado e a visita termina ali.
2. **Rules.** Se nenhum redirect bateu, as rules **ativas** são avaliadas da **maior prioridade** para a menor. A **primeira** cujas condições todas batem é a que vale; as de baixo não rodam nessa visita.
3. **Aplicação.** O que sobrou segue para o site normalmente (com eventual rewrite/headers definidos pela rule).

{% hint style="warning" %}
Redirects rodam **antes** das rules. Se um redirect `*` estiver ativo, ele captura o domínio inteiro e as rules abaixo não chegam a avaliar esse pedido.
{% endhint %}

***

## ↪️ Redirects

Use quando a regra é só: “este caminho deste domínio vai para esta URL”. Não precisa repetir o host de origem — o redirect vale para o domínio personalizado do app.

### Campos

| Campo                      | Como preencher                                                                                                                  |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| **URL de destino**         | Endereço completo, com `https://`                                                                                               |
| **Caminho de origem**      | `*` = domínio inteiro; ou um caminho. O `*` só pode ficar **no final** (`/docs*`). Tem de começar com `/`, exceto o `*` sozinho |
| **Tipo**                   | **301** permanente (mudança definitiva, bom para SEO) ou **302** temporário (campanha, teste)                                   |
| **Preservar caminho**      | O pedaço da URL depois do match segue para o destino                                                                            |
| **Preservar query string** | `?utm=...` e o resto continuam no destino                                                                                       |

Pausar um redirect **não** apaga a regra — só deixa de aplicar.

### Como criar

{% stepper %}
{% step %}
Abra o app (site) → **Edge** → aba **Redirects**.
{% endstep %}

{% step %}
Clique em criar / adicionar redirect.
{% endstep %}

{% step %}
Preencha destino, caminho de origem, tipo (301 ou 302) e se deve preservar path/query.
{% endstep %}

{% step %}
Salve. Teste abrindo o caminho no domínio personalizado.
{% endstep %}
{% endstepper %}

### Exemplos

| Origem                         | Destino                        | Efeito                                                                    |
| ------------------------------ | ------------------------------ | ------------------------------------------------------------------------- |
| `*` + preservar caminho        | `https://www.exemplo.com`      | `exemplo.com/preco?plano=pro` → `https://www.exemplo.com/preco?plano=pro` |
| `/docs*` sem preservar caminho | `https://docs.exemplo.com`     | Tudo em `/docs...` cai na home da documentação                            |
| `/promo*` tipo 302             | `https://campanha.exemplo.com` | Redirect temporário de campanha                                           |
| `/antiga` sem preservar path   | `https://exemplo.com/nova`     | Troca fixa de uma URL antiga                                              |

***

## 📜 Rules

Uma rule tem **nome**, status (**ativa** ou **pausada**), **prioridade**, uma ou mais **condições** e uma ou mais **ações**.

* **Condições são um E.** Todas precisam ser verdadeiras ao mesmo tempo.
* **Ações rodam na ordem** em que estão na rule.
* **Prioridade** é a ordem da lista. Subir a rule faz ela ser testada antes.

### Como criar uma rule

{% stepper %}
{% step %}
App (site) → **Edge** → aba **Rules** → criar rule.
{% endstep %}

{% step %}
(Opcional) Escolha um **modelo pronto** e ajuste. O modelo é só rascunho — revise antes de salvar.
{% endstep %}

{% step %}
Defina o **nome** e se a rule começa **ativa**.
{% endstep %}

{% step %}
Adicione as **condições** (o que precisa bater).
{% endstep %}

{% step %}
Adicione as **ações** (o que fazer quando bater).
{% endstep %}

{% step %}
Salve. Se precisar, **suba a prioridade** na lista para a rule ser testada antes das outras.
{% endstep %}
{% endstepper %}

### 🎯 Condições (matchers)

| Condição              | O que avalia            | Exemplo                                     |
| --------------------- | ----------------------- | ------------------------------------------- |
| **Caminho da URL**    | `pathname`              | começa com `/admin`                         |
| **Método HTTP**       | `GET`, `POST`, …        | é `POST`                                    |
| **Cabeçalho**         | header da request       | `User-Agent` contém `bot`                   |
| **Query string**      | parâmetros da URL       | a chave `debug` existe                      |
| **País do visitante** | país detectado na borda | é `BR`, ou não é `BR` nem `PT`              |
| **IP do visitante**   | IP (ou faixa CIDR)      | está em `203.0.113.10` ou `198.51.100.0/24` |

**Operadores comuns:** é, não é, começa com, termina com, contém, não contém, tem qualquer valor, é desconhecido.

**IP do visitante:** operadores **está na lista** / **não está na lista**, com um ou mais IPs ou CIDRs IPv4 (um por linha no formulário). Disponível no domínio no formato atual (CNAME).

{% hint style="info" %}
Várias condições na mesma rule = **todas** precisam bater (E lógico). Ex.: caminho começa com `/admin` **e** país é `BR`.
{% endhint %}

### ⚡ Ações (handlers)

| Ação                           | O que faz                                                                                    |
| ------------------------------ | -------------------------------------------------------------------------------------------- |
| **Responder na borda**         | Devolve um status e um corpo **sem** chamar o app. Ex.: `403` Forbidden, `503` manutenção    |
| **Redirecionar**               | Manda o visitante para uma URL (`301` permanente ou `302` temporário)                        |
| **Reescrever URL**             | Troca o caminho que o **app** recebe. O visitante continua vendo a URL original no navegador |
| **Definir header de resposta** | Acrescenta/define um header na resposta (ex.: `X-Frame-Options: DENY`)                       |
| **Remover header de resposta** | Tira headers da resposta (ex.: `Server`, `X-Powered-By`)                                     |

{% hint style="warning" %}
**Não existe** mais a ação “substituir texto na resposta”. Se uma rule antiga ainda listar isso, apague ou edite a rule e escolha outra ação suportada.
{% endhint %}

Ações como **responder** e **redirecionar** **interrompem** o pedido (o app não roda). **Rewrite** e **headers** podem deixar o pedido seguir para o app, já modificado.

### Placeholders em redirect / rewrite

Em URL de redirect (ação da rule) e em rewrite, dá para reaproveitar o pedido original:

| Placeholder                    | Valor                              |
| ------------------------------ | ---------------------------------- |
| `{http.request.uri.path}`      | Caminho (`/blog/post`)             |
| `{http.request.uri.query}`     | Query string, **sem** o `?`        |
| `{http.request.uri}`           | Caminho + query (`/blog/post?x=1`) |
| `{http.request.uri.path.dir}`  | Diretório do path (`/blog/`)       |
| `{http.request.uri.path.file}` | Arquivo final (`post`)             |

Exemplo de redirect que preserva o caminho:

```
https://novo.exemplo.com{http.request.uri.path}
```

### 🧩 Modelos prontos

Na criação dá para começar de um modelo e ajustar:

* Bloquear um path, um método, um User-Agent, um país ou um **IP / CIDR**
* Liberar só alguns países (bloqueia o resto)
* Página de manutenção (`503`)
* Redirect condicional e rewrite de URL
* Header de segurança / remoção de headers
* Bloqueio quando a query `debug` existir

{% hint style="warning" %}
O modelo é só um rascunho. Salve depois de revisar nome, condições e ações.
{% endhint %}

### Exemplos práticos

| Objetivo                  | Condição                        | Ação                            |
| ------------------------- | ------------------------------- | ------------------------------- |
| Bloquear `/admin`         | caminho começa com `/admin`     | responder `403`                 |
| Manutenção                | caminho `*` / qualquer          | responder `503` com mensagem    |
| Bloquear país             | país é `XX`                     | responder `403`                 |
| Bloquear IP               | IP está na lista `203.0.113.10` | responder `403`                 |
| Esconder debug            | query `debug` existe            | responder `404`                 |
| Forçar HTTPS-like path    | caminho começa com `/old`       | redirect `301` para a URL nova  |
| App interno vê outra rota | caminho começa com `/blog`      | rewrite para `/index.html`      |
| Header de segurança       | (sem condição ou path `*`)      | definir `X-Frame-Options: DENY` |

***

## ✅ Checklist rápido

1. Site com domínio personalizado no formato atual (CNAME) e plano Ruby+.
2. Abra **Edge** no app.
3. Prefira **Redirects** para “caminho A → URL B” simples.
4. Use **Rules** quando precisar de condições (país, IP, header, método, query) ou ações na borda.
5. Lembre: **redirects primeiro**, depois rules.
6. Teste no domínio personalizado (não no subdomínio gratuito).

***

## 🚫 O que o Edge não faz

* Não protege [bot](../getting-started/bots.md), [banco de dados](databases.md) nem [VPS](vps.md).
* Não funciona em [subdomínio](../faq/general-questions/how-to-create-a-subdomain.md) gratuito da Discloud.
* Não edita o código do app. Rewrite só muda a URL interna que o app recebe.
* Não é um WAF genérico: o controle é **só** o que você configurou em Redirects e Rules (incluindo bloqueio por IP/CIDR quando usar essa condição).
* O Viewer de uma equipe não cria nem edita.

***

## 🧭 Próximos passos

{% content-ref url="custom-domain.md" %}
[custom-domain.md](custom-domain.md)
{% endcontent-ref %}

{% content-ref url="../getting-started/websites-and-apis.md" %}
[websites-and-apis.md](../getting-started/websites-and-apis.md)
{% endcontent-ref %}
