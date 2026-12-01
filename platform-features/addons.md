---
description: >-
  Add-ons são cobranças à parte do plano: cota extra que você contrata quando
  precisa, sem trocar de plano.
icon: puzzle-piece
tags:
  - novo
---

# Add-ons

## ➕ O que é um add-on?

Um **add-on** na Discloud é um recurso **adicional** e **independente do plano**.

* O **plano** define o que a conta pode fazer com bots, sites, RAM das aplicações, bancos gerenciados, etc.
* O **add-on** é uma assinatura à parte: você escolhe quantos GB quer e paga por isso, além do plano que já tem.

Trocar de plano **não** inclui automaticamente a CDN nem a cota de VPS. Contratar um add-on **não** muda o plano.

{% hint style="info" %}
Hoje os add-ons disponíveis são a **CDN** (armazenamento público) e a **cota de VPS** (RAM + SSD para máquinas).
{% endhint %}

***

## 📍 Onde fica

[Painel da Discloud](https://discloud.com/dashboard) → **Assinatura** → seção **Add-ons**.

* A **CDN** aparece na lista de add-ons, onde você compra e ajusta os GB.
* A **cota de VPS** (RAM + SSD) é comprada e ajustada em **VPS → Comprar recursos**. A RAM e o SSD entram juntos no mesmo pagamento.

***

## 📦 Add-ons disponíveis

### ☁️ CDN

|                 |                                                          |
| --------------- | -------------------------------------------------------- |
| Para que serve  | Guardar e servir arquivos públicos em `cdn.discloud.com` |
| Unidade         | GB armazenados                                           |
| Mínimo / degrau | 50 GB / de 50 em 50 GB                                   |
| Banda           | Ilimitada                                                |

Detalhes de uso: [CDN](cdn.md).

### 🖥️ Cota de VPS (RAM + SSD)

|                 |                                                                                 |
| --------------- | ------------------------------------------------------------------------------- |
| Para que serve  | Reserva de memória e disco para criar [máquinas VPS](../getting-started/vps.md) |
| Unidade         | GB de RAM e GB de SSD NVMe                                                      |
| Mínimo / degrau | RAM 4 GB (de 4 em 4) · SSD 50 GB (de 50 em 50)                                  |
| Cobrança        | Os dois são contratados **juntos**                                              |

Comprar a cota **não** cria a máquina. Criar a máquina **não** abre um plano novo: só reserva GB que você já tem na cota.

{% hint style="danger" %}
Cancelar a assinatura da cota de VPS **destrói todas as máquinas VPS** da conta.
{% endhint %}

Detalhes de uso: [VPS](../getting-started/vps.md).

***

## 💳 Como funciona a cobrança

| Conceito     | Plano                                         | Add-on                                               |
| ------------ | --------------------------------------------- | ---------------------------------------------------- |
| O que limita | Aplicações, sites, bancos e recursos do plano | Só a cota daquele produto                            |
| Assinatura   | Uma (o plano)                                 | Outra, separada do plano                             |
| Aumentar     | Upgrade de plano                              | Contratar mais GB                                    |
| Reduzir      | Downgrade (regras do plano)                   | Só até o que já está **em uso**                      |
| Cancelar     | Afeta aplicações e sites conforme o plano     | Afeta só aquele add-on (na VPS, destrói as máquinas) |

A renovação e os valores proporcionais seguem o fluxo de **Assinatura** do painel, com os métodos de pagamento disponíveis para a sua conta.

***

## 🧭 Plano ou add-on: exemplos

| Situação                                      | O que fazer                                                                                                                                   |
| --------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| Quer hospedar um site                         | Plano **Platinum** ou superior, que já inclui o [subdomínio](../faq/general-questions/how-to-create-a-subdomain.md) da Discloud. Não é add-on |
| Quer também um domínio próprio no site        | **Opcional.** Plano **Diamond** ou superior + [domínio personalizado](custom-domain.md)                                                       |
| Quer servir imagens estáticas com URL pública | Add-on **CDN**                                                                                                                                |
| Quer um Linux com root por SSH                | Add-on **cota de VPS** + criar a máquina                                                                                                      |

***

## 🚫 O que um add-on não faz

* Não substitui o plano. Sozinho, não libera sites, bancos gerenciados, Edge, etc.
* Não mistura cotas. Os GB da CDN não viram RAM de bot, e a RAM da VPS não vira RAM de aplicação.
* Não é um crédito genérico. Cada add-on tem tipo e regras próprias.
