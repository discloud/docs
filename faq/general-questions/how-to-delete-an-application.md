---
description: >-
  Exclua uma ou várias aplicações pelo painel: selecione na lista, clique em
  Excluir e confirme digitando excluir.
icon: trash
---

# Como excluir uma aplicação?

## 🗑️ Visão geral

No [Painel da Discloud](https://discloud.com/dashboard), a exclusão é feita pela **lista de aplicações**. Você marca a aplicação e usa **Excluir** na barra de ações.

Dá para excluir **uma ou várias** aplicações de uma vez.

{% hint style="danger" %}
A exclusão é **permanente e irreversível**. Para confirmar, o painel exige digitar a palavra **`excluir`**.

Em alguns casos ainda pode haver [Snapshots](../../platform-features/snapshots.md) na conta. Eles não são um backup completo dos arquivos.
{% endhint %}

***

## 🚀 Passo a passo

{% stepper %}
{% step %}
**Abrir a lista de aplicações**

Abra o [Painel](https://discloud.com/dashboard). A lista de aplicações tem busca, filtros (Status, Tipo, Linguagem e Projeto) e o botão **Upload**.
{% endstep %}

{% step %}
**Selecionar a aplicação**

Marque a **caixa de seleção** à esquerda da aplicação. Aparece uma barra com "1 selecionado" e as ações **Iniciar**, **Parar**, **Reiniciar** e **Excluir**.

<figure><img src="../../.gitbook/assets/delete-app-select.png" alt="Lista de aplicações com MeuBot selecionado e a barra de ações"><figcaption></figcaption></figure>
{% endstep %}

{% step %}
**Clicar em Excluir**

Na barra de ações, clique em **Excluir** (ícone de lixeira).

<figure><img src="../../.gitbook/assets/delete-app-action.png" alt="Barra de ações com o botão Excluir destacado"><figcaption></figcaption></figure>
{% endstep %}

{% step %}
**Confirmar digitando excluir**

A janela de confirmação mostra o nome e o ID de cada aplicação. Digite **`excluir`** no campo e clique em **Excluir**, ou em **Cancelar** para desistir.

<figure><img src="../../.gitbook/assets/delete-app-confirm.png" alt="Janela de confirmação pedindo para digitar excluir"><figcaption></figcaption></figure>
{% endstep %}
{% endstepper %}

***

## ✅ O que acontece depois

* O painel exclui cada aplicação selecionada.
* As aplicações excluídas somem da lista.
* Se alguma falhar, aparece um aviso. As outras podem ter sido excluídas mesmo assim.

***

## ⚠️ Antes de excluir

| Situação                | O que fazer                                                                 |
| ----------------------- | --------------------------------------------------------------------------- |
| Precisa dos arquivos    | Faça um [backup](../../platform-features/backups.md) ou baixe o que importa |
| Domínio ou subdomínio   | São liberados depois. O subdomínio pode voltar a aparecer como **Livre**    |
| Aplicação de uma equipe | Só quem tem permissão consegue excluir                                      |
| Quer o histórico depois | Veja [Snapshots](../../platform-features/snapshots.md)                      |

{% hint style="info" %}
Também dá para excluir pela visão geral da aplicação. Nesse caso, a confirmação pede o **nome** da aplicação.
{% endhint %}
