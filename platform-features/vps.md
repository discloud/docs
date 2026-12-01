---
description: >-
  Servidores Linux com root por SSH. Primeiro compre a cota de RAM e SSD, depois
  crie a máquina com Nova VPS.
icon: server
tags:
  - novo
---

# VPS

## 🖥️ O que é uma VPS na Discloud?

A VPS é um computador na nuvem só seu, com acesso **root** por SSH. Você instala e roda o que precisar nele.

Ela **não** usa a RAM nem o disco do plano de bots e sites. A cota é um [add-on](addons.md) à parte.

{% hint style="success" %}
São **dois passos separados**. Comprar cota **não** cria a máquina. Criar a máquina **só funciona** se já existir cota livre.
{% endhint %}

| Ordem  | O que fazer                               | Botão no painel      |
| ------ | ----------------------------------------- | -------------------- |
| **1º** | Comprar (ou aumentar) a cota de RAM + SSD | **Comprar recursos** |
| **2º** | Criar a máquina que usa essa cota         | **Nova VPS**         |

***

## 📍 Onde fica

No [Painel da Discloud](https://discloud.com/dashboard), abra **VPS** na barra lateral.

No topo da página você vê:

* **Comprar recursos**, que abre a compra da cota (RAM + SSD).
* **Nova VPS**, que abre o formulário da máquina. Use só depois de ter cota paga e livre.

A mesma cota também aparece em **Assinatura → Add-ons**.

***

## 💾 Passo 1: comprar a cota (RAM + SSD)

Sem cota, a lista de VPS fica vazia e o painel pede para **comprar recursos** antes de criar uma máquina.

{% stepper %}
{% step %}
**Abrir VPS**

Painel → **VPS**.
{% endstep %}

{% step %}
**Clicar em Comprar recursos**

O botão fica no topo da página. Com a lista vazia, ele também aparece no meio da tela.
{% endstep %}

{% step %}
**Escolher GB de RAM e de SSD**

Os dois são comprados **juntos** no mesmo pagamento. Você vê o total mensal antes de pagar.

| Recurso  | Mínimo    | Degrau         |
| -------- | --------- | -------------- |
| RAM      | **4 GB**  | de 4 em 4 GB   |
| SSD NVMe | **50 GB** | de 50 em 50 GB |
{% endstep %}

{% step %}
**Pagar e voltar para VPS**

Depois do pagamento, a cota entra na conta. O painel mostra quanto está **em uso**, **livre** e o **total**. Com cota livre, você já pode criar a máquina.
{% endstep %}
{% endstepper %}

### 💡 O que a cota é (e não é)

A cota é uma **reserva da conta**, não "uma máquina pronta". Exemplo: 16 GB de RAM e 200 GB de SSD podem virar uma máquina 16/200 ou duas 8/100, desde que a soma caiba no que foi comprado.

<figure><img src="../.gitbook/assets/vps-quota-pool.png" alt="Diagrama da cota de RAM e SSD dividida entre duas VPS"><figcaption></figcaption></figure>

* Dá para **aumentar** a cota depois, de novo em **Comprar recursos**.
* Dá para **reduzir** só até o que as máquinas já usam.
* IPv4, IPv6 e tráfego ilimitado vêm **com a máquina**, não com a compra da cota.

{% hint style="danger" %}
**Cancelar a assinatura da cota de VPS destrói todas as máquinas da conta.** Apagar uma máquina não cancela a cobrança da cota.
{% endhint %}

***

## 🚀 Passo 2: criar a máquina

Só continue aqui se a conta já tiver **cota livre** suficiente. O mínimo para uma máquina é 4 GB de RAM e 50 GB de SSD livres.

{% stepper %}
{% step %}
**Clicar em Nova VPS**

Em **VPS**, no canto superior direito, clique em **Nova VPS**, ao lado de **Comprar recursos**. É este botão que abre a criação da máquina, não o de comprar cota.

<figure><img src="../.gitbook/assets/vps-1-nova-btn.png" alt="Lista de VPS com o botão Nova VPS destacado"><figcaption></figcaption></figure>
{% endstep %}

{% step %}
**Preencher o formulário Nova VPS**

O painel lateral **Nova VPS** se abre. No topo aparece a **Cota da conta**, com quanto está livre e quanto esta máquina vai reservar. Depois preencha:

| Campo               | O que é                                                                                       |
| ------------------- | --------------------------------------------------------------------------------------------- |
| Nome e descrição    | Rótulos seus. Não mudam o preço.                                                              |
| RAM (GB)            | Quanto da cota **livre** esta máquina reserva. Mínimo **4 GB**, máximo **32 GB** por máquina. |
| Disco (GB)          | SSD reservado. Mínimo **50 GB**, máximo **500 GB** por máquina.                               |
| vCPU                | Calculado pela RAM. Você **não** escolhe, mas a tela mostra a prévia.                         |
| Região              | Hoje: **América do Norte**. A criação precisa de um IP livre nessa região.                    |
| Sistema operacional | Ubuntu e outros disponíveis no momento.                                                       |

<figure><img src="../.gitbook/assets/vps-2-create-sheet.png" alt="Formulário Nova VPS com cota, nome, RAM, disco, região e sistema"><figcaption></figcaption></figure>
{% endstep %}

{% step %}
**Confirmar em Criar VPS**

No rodapé do formulário, clique em **Criar VPS**. Isso **não** abre um plano novo: só reserva GB que você já comprou. O status inicial é **Provisionando** (cerca de 45 segundos). Depois passa para **Online**, já com IP.
{% endstep %}

{% step %}
**Copiar o acesso SSH**

Na visão geral da máquina estão o IPv4/IPv6, o usuário `root`, a senha e o comando SSH. Guarde a senha. Ela também é enviada para o e-mail da conta.
{% endstep %}
{% endstepper %}

{% hint style="warning" %}
Se **Nova VPS** pedir para comprar recursos ou a criação falhar por falta de cota, volte ao **Passo 1** e aumente a cota. Sem GB livres, a máquina não sobe.
{% endhint %}

### 🧮 vCPU (pela RAM da máquina)

| RAM da máquina   | vCPU     |
| ---------------- | -------- |
| Menos de 4 GB    | Não cria |
| 4 GB até < 8 GB  | 2 vCPU   |
| 8 GB até < 16 GB | 4 vCPU   |
| 16 GB ou mais    | 8 vCPU   |

### 🚦 Status

| Status               | Significado                       |
| -------------------- | --------------------------------- |
| Aguardando pagamento | Cota ainda não paga               |
| Provisionando        | Criando o servidor                |
| Online               | No ar                             |
| Suspensa             | Fora do ar (cobrança ou bloqueio) |
| Erro                 | Falha na criação ou numa operação |

***

## 🔑 Acesso SSH

Na visão geral da máquina: **IPv4**, **IPv6**, usuário **root**, **senha** e comando **SSH**.

{% hint style="warning" %}
A senha **não fica guardada no faturamento**. Copie assim que aparecer. A Discloud também envia IP, usuário e senha por e-mail. Se perder a senha, recrie a máquina (isso apaga o disco) ou troque a senha por dentro do SSH.
{% endhint %}

***

## 🛠️ Depois de criada

| Ação                         | Dados                                       | Cota e IP                                                               |
| ---------------------------- | ------------------------------------------- | ----------------------------------------------------------------------- |
| Ligar / desligar / reiniciar | O disco permanece                           | Permanecem                                                              |
| Aumentar RAM ou disco        | O disco permanece. Só sobe até a cota livre | A máquina ocupa mais da cota                                            |
| Recriar                      | **Apaga o disco** e reinstala o sistema     | Cota e IP ficam                                                         |
| Excluir a máquina            | A máquina deixa de existir                  | A cota **continua na conta** e volta a ficar livre. A cobrança continua |
| Cancelar a cota de VPS       | **Todas as VPS são destruídas**             | A assinatura de RAM/SSD acaba                                           |

{% hint style="warning" %}
Não dá para diminuir a RAM ou o disco de uma máquina que já existe. Para ter uma menor, exclua esta (ou libere cota de outras) e crie de novo.
{% endhint %}

***

## 🔀 VPS e aplicações

|          | Plano de aplicações    | VPS                     |
| -------- | ---------------------- | ----------------------- |
| Produto  | Bot ou site gerenciado | Linux com root          |
| Cobrança | Plano Discloud         | Add-on RAM + SSD        |
| Limite   | RAM do plano           | A cota que você comprou |
| Acesso   | Painel                 | SSH                     |

A VPS **não** aparece na lista de aplicações. Um site da Discloud **não** vira VPS.

***

## 🧭 Próximos passos

{% content-ref url="addons.md" %}
[addons.md](addons.md)
{% endcontent-ref %}

{% content-ref url="../faq/troubleshooting-solutions/where-to-find-things-in-the-dashboard.md" %}
[where-to-find-things-in-the-dashboard.md](../faq/troubleshooting-solutions/where-to-find-things-in-the-dashboard.md)
{% endcontent-ref %}
