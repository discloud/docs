---
keywords:
  - bucket
  - s3
  - storage
  - armazenamento
  - arquivos
  - blob
description: >-
  Guarde arquivos em buckets compatíveis com S3 e gerencie tudo pelo Painel da
  Discloud.
icon: hard-drive
tags:
  - novo
---

# Object Storage

## 📦 O que é o Object Storage?

O Object Storage é um **armazenamento de arquivos compatível com S3**. Você cria **buckets** no painel, organiza seus arquivos e conecta sua aplicação usando as credenciais de um usuário S3.

Ele serve para uploads de usuários, documentos, imagens, backups da sua aplicação e qualquer arquivo que precise ficar fora do disco do app.

O tráfego de entrada e saída é ilimitado, sem cobrança por banda. Você paga só pelos **GB contratados**.

{% hint style="info" %}
Os buckets são **privados** por padrão. Só quem tem uma chave de acesso ou uma URL assinada consegue ler os arquivos.
{% endhint %}

### Object Storage ou CDN?

|             | Object Storage                    | [CDN](cdn.md)             |
| ----------- | --------------------------------- | ------------------------- |
| Acesso      | Privado por padrão                | Sempre público            |
| Organização | Vários buckets com espaço próprio | Uma área por conta        |
| Ideal para  | Arquivos da aplicação e backups   | Imagens e assets públicos |

***

## 📍 Onde fica

[Painel da Discloud](https://discloud.com/dashboard/object-storage) → **Object Storage**.

Nessa página você contrata o add-on, acompanha a cota e gerencia seus buckets e usuários S3.

<figure><img src="https://content.gitbook.com/content/vUqkKIFudeQ2TQOirm35/blobs/z8eOP1uNLEV6o5JdJ6Q4/object-storage-overview.png" alt="Página do Object Storage com a cota, a lista de buckets e a lista de usuários"><figcaption></figcaption></figure>

***

## 📋 Requisitos e limites

{% hint style="success" %}
**Add-on Object Storage ativo** – O espaço é contratado em GB, separado do plano e da CDN. Veja também [Add-ons](addons.md).
{% endhint %}

| Item                     | Valor                |
| ------------------------ | -------------------- |
| Mínimo na compra         | **250 GB**           |
| Degrau                   | de **250 em 250 GB** |
| Banda                    | Ilimitada            |
| Buckets por conta        | 50                   |
| Usuários S3 por conta    | 50                   |
| Espaço mínimo por bucket | 1 GB                 |

Cada bucket **reserva** uma parte da cota contratada. No topo da página, **Cota alocada** mostra quanto já foi reservado pelos buckets, e **Arquivos** mostra o que está realmente guardado.

Para mudar a cota depois, clique em **Gerenciar cota**, escolha a nova quantidade e clique em **Alterar quantidade**. O painel mostra o novo valor mensal antes de você confirmar. A cota não pode ficar menor que o espaço já reservado pelos buckets.

***

## 🚀 Primeiros passos

{% stepper %}
{% step %}
**Contrate o add-on**

Abra [Object Storage](https://discloud.com/dashboard/object-storage), clique em **Contratar Object Storage**, escolha a quantidade de GB e conclua em **Ativar**.
{% endstep %}

{% step %}
**Crie um bucket**

Clique em **Criar bucket**, informe um nome e quanto espaço reservar. Deixe **Criar usuário padrão** ligado para já receber as credenciais S3 desse bucket.

<figure><img src="https://content.gitbook.com/content/vUqkKIFudeQ2TQOirm35/blobs/8prkqbU4gnHvTlttAwzD/object-storage-create-bucket.png" alt="Formulário Criar bucket com nome, espaço reservado, política de acesso e usuário padrão"><figcaption></figcaption></figure>
{% endstep %}

{% step %}
**Guarde as credenciais**

Copie a chave de acesso e a chave secreta, ou use **Baixar CSV** para salvar tudo de uma vez. Depois clique em **Já guardei**.

<figure><img src="https://content.gitbook.com/content/vUqkKIFudeQ2TQOirm35/blobs/K6a3Pg56bnZnJq0Ykhvm/object-storage-secret.png" alt="Janela com a chave de acesso, a chave secreta, o endpoint e o bucket S3"><figcaption></figcaption></figure>

{% hint style="warning" %}
A chave secreta aparece **uma única vez**. Se perder, use **Redefinir** no usuário para gerar credenciais novas.
{% endhint %}
{% endstep %}

{% step %}
**Envie seus arquivos**

Abra o bucket e use **Enviar arquivos**, ou conecte sua aplicação com os dados S3.
{% endstep %}
{% endstepper %}

***

## 🪣 Buckets

O nome do bucket deve ter de 3 a 20 caracteres, com letras minúsculas, números e hífen, sem hífen no início, no fim ou repetido. Na conexão S3, o nome completo começa com o ID da sua conta, por exemplo `1234567890-fotos`.

| Opção                | O que faz                                                         |
| -------------------- | ----------------------------------------------------------------- |
| **Espaço reservado** | Limite de armazenamento reservado para o bucket                   |
| **Privado**          | Só abre arquivos com chave de acesso ou URL assinada (padrão)     |
| **Leitura pública**  | Qualquer pessoa com o endereço do arquivo pode baixá-lo           |
| **Versionamento**    | Guarda versões antigas quando um arquivo é substituído ou apagado |

Essas opções podem ser alteradas depois em **Configurações** do bucket. O nome do bucket não muda.

{% hint style="warning" %}
Versões antigas também ocupam espaço. Se ativar o versionamento, crie uma regra de ciclo de vida para limpá-las.
{% endhint %}

***

## 📁 Arquivos

Clique em **Abrir** em um bucket para ver o explorador de arquivos.

<figure><img src="https://content.gitbook.com/content/vUqkKIFudeQ2TQOirm35/blobs/QpwXlfFaOGuuiS8f0IWD/object-storage-files.png" alt="Explorador de arquivos de um bucket com pastas, arquivos e ações"><figcaption></figcaption></figure>

| Ação              | Como fazer no painel                                                         |
| ----------------- | ---------------------------------------------------------------------------- |
| Navegar           | Clique em uma pasta para entrar e use o caminho no topo para voltar          |
| Criar pasta       | **Nova pasta**                                                               |
| Enviar            | **Enviar arquivos** ou arraste os arquivos para a lista                      |
| Filtrar e ordenar | Use o campo de filtro ou clique no título de uma coluna                      |
| Ver detalhes      | Clique no nome do arquivo                                                    |
| Baixar            | Ícone de download na linha do arquivo                                        |
| Excluir           | Ícone de lixeira. Excluir uma pasta remove tudo o que está dentro dela       |
| Ações em lote     | Marque vários itens para excluí-los de uma vez ou copiar arquivos para a CDN |

Se já existir um arquivo com o mesmo nome na pasta, o painel pergunta antes de substituir. Pastas não podem ser enviadas arrastando: crie a pasta e envie os arquivos dentro dela.

### Copiar entre Object Storage e CDN

Com os dois add-ons ativos, use **Enviar para a CDN** em um arquivo ou em uma seleção para publicar uma cópia na [CDN](cdn.md). Pastas selecionadas ficam de fora. No sentido contrário, use **Copiar para o Object Storage** em um arquivo da CDN.

{% hint style="warning" %}
Todo arquivo copiado para a CDN fica público. Qualquer pessoa com o link consegue acessá-lo.
{% endhint %}

***

## 🔑 Usuários e chaves de acesso

Cada **usuário** é um par de credenciais S3 com uma permissão e acesso a um ou vários buckets. Crie um para cada aplicação e dê só a permissão necessária.

Para criar, clique em **Novo usuário**, informe um nome, escolha a permissão e marque os buckets.

<figure><img src="https://content.gitbook.com/content/vUqkKIFudeQ2TQOirm35/blobs/02uOZgC97YG0j14xWNUK/object-storage-new-user.png" alt="Formulário Novo usuário com nome, permissão e seleção de buckets"><figcaption></figcaption></figure>

| Permissão                  | Listar | Baixar | Enviar | Apagar | Configurar bucket |
| -------------------------- | ------ | ------ | ------ | ------ | ----------------- |
| Leitura                    | ✅      | ✅      | –      | –      | –                 |
| Escrita                    | ✅      | –      | ✅      | –      | –                 |
| Leitura e escrita (padrão) | ✅      | ✅      | ✅      | ✅      | –                 |
| Total                      | ✅      | ✅      | ✅      | ✅      | ✅                 |

Na lista de usuários você pode:

* **Desativar** ou **Ativar** o acesso sem apagar o usuário.
* **Redefinir** as credenciais. A chave de acesso e a chave secreta mudam, e as antigas param de funcionar. Se o usuário estava desativado, ele volta a ficar ativo.
* **Remover** o usuário de forma permanente.

***

## 🔌 Conectar sua aplicação

Os dados de conexão ficam em **Configurações** do bucket, no card **Conexão S3**.

<figure><img src="https://content.gitbook.com/content/vUqkKIFudeQ2TQOirm35/blobs/A7mMNzWNlfF0czbHsKo2/object-storage-connection.png" alt="Card Conexão S3 com endpoint, região, bucket S3 e forcePathStyle"><figcaption></figcaption></figure>

| Campo      | Valor                               |
| ---------- | ----------------------------------- |
| Endpoint   | `https://blob.discloud.com`         |
| Região     | `default`                           |
| Path-style | Ativado                             |
| Bucket     | Nome S3 completo mostrado no painel |

{% tabs %}
{% tab title="Node.js" %}
```javascript
import { S3Client, PutObjectCommand } from "@aws-sdk/client-s3";

const s3 = new S3Client({
  endpoint: "https://blob.discloud.com",
  region: "default",
  forcePathStyle: true,
  credentials: {
    accessKeyId: process.env.S3_ACCESS_KEY,
    secretAccessKey: process.env.S3_SECRET_KEY,
  },
});

await s3.send(new PutObjectCommand({
  Bucket: process.env.S3_BUCKET,
  Key: "viagens/praia.jpg",
  Body: arquivo,
  ContentType: "image/jpeg",
}));
```
{% endtab %}

{% tab title="Python" %}
```python
import os, boto3
from botocore.config import Config

s3 = boto3.client(
    "s3",
    endpoint_url="https://blob.discloud.com",
    region_name="default",
    aws_access_key_id=os.environ["S3_ACCESS_KEY"],
    aws_secret_access_key=os.environ["S3_SECRET_KEY"],
    config=Config(s3={"addressing_style": "path"}),
)

s3.upload_file("praia.jpg", os.environ["S3_BUCKET"], "viagens/praia.jpg")
```
{% endtab %}

{% tab title="AWS CLI" %}
```bash
aws configure set aws_access_key_id SUA_ACCESS_KEY --profile discloud
aws configure set aws_secret_access_key SUA_SECRET_KEY --profile discloud
aws configure set region default --profile discloud
aws configure set s3.addressing_style path --profile discloud

aws s3 cp praia.jpg s3://SEU_BUCKET/viagens/praia.jpg \
  --profile discloud --endpoint-url https://blob.discloud.com
```
{% endtab %}
{% endtabs %}

{% hint style="danger" %}
Guarde a chave secreta em [variáveis de ambiente](environment-variables.md). Nunca coloque a chave no código do navegador nem em repositórios públicos.
{% endhint %}

### Compartilhar um arquivo por tempo limitado

Gere uma **URL assinada** no seu backend com o SDK S3 ou pela [API de Object Storage](../api-and-sdks/api-overview/object-storage.md). Quem tiver essa URL consegue acessar o arquivo até ela expirar.

***

## ⚙️ Configurações do bucket

Abra o bucket e clique em **Configurações** no menu lateral, ou no ícone de engrenagem na lista de buckets.

### 🌐 CORS

Se o seu site envia ou baixa arquivos direto pelo navegador, libere o endereço dele no card **CORS**. O endereço do painel da Discloud já vem liberado.

<figure><img src="https://content.gitbook.com/content/vUqkKIFudeQ2TQOirm35/blobs/0yoHtzZnw0gq3jxz7MpL/object-storage-cors.png" alt="Card CORS com a lista de origens permitidas"><figcaption></figcaption></figure>

1. Clique em **Adicionar site**.
2. Informe o endereço, por exemplo `https://app.minhaloja.com`, e clique em **Adicionar à lista**. Você pode incluir vários sites com as mesmas permissões.
3. Escolha o que o site pode fazer: **Ler arquivos**, **Enviar arquivos** ou **Excluir arquivos**.
4. Clique em **Salvar**.

<figure><img src="https://content.gitbook.com/content/vUqkKIFudeQ2TQOirm35/blobs/ola37iYpiswis9Pownz9/object-storage-cors-add.png" alt="Formulário Adicionar site com o endereço e as permissões de CORS"><figcaption></figcaption></figure>

* Use HTTPS e só o domínio, sem caminho nem curinga. HTTP só é aceito para testes em `localhost`.
* Até 20 sites por bucket.
* Em **Opções avançadas**, você ajusta os headers e o tempo de cache da permissão.
* O CORS não substitui a autenticação. Um bucket privado continua exigindo URL assinada ou chave de acesso.

### ♻️ Ciclo de vida

Regras de ciclo de vida apagam arquivos automaticamente depois de um número de dias. Cada bucket aceita até 10 regras.

<figure><img src="https://content.gitbook.com/content/vUqkKIFudeQ2TQOirm35/blobs/N3Edg15tcN5mZELnoSKy/object-storage-lifecycle.png" alt="Card Ciclo de vida com uma regra ativa"><figcaption></figcaption></figure>

1. Clique em **Nova regra**.
2. Em **Onde aplicar**, escolha o bucket inteiro ou só uma pasta ou prefixo, como `tmp/`.
3. Marque o que a regra deve fazer e o prazo em dias.
4. Clique em **Revisar** e depois em **Salvar regra**.

<figure><img src="https://content.gitbook.com/content/vUqkKIFudeQ2TQOirm35/blobs/aWit12mgYz0n7azhSYlv/object-storage-lifecycle-rule.png" alt="Formulário de regra de ciclo de vida com escopo e prazos"><figcaption></figcaption></figure>

| Ação                         | O que faz                                                                                        |
| ---------------------------- | ------------------------------------------------------------------------------------------------ |
| Apagar arquivos antigos      | Remove arquivos depois do prazo, contado a partir do envio                                       |
| Apagar versões antigas       | Apaga versões antigas e pode manter as mais recentes                                             |
| Limpar envios interrompidos  | Descarta partes de uploads grandes que não terminaram                                            |
| Limpar registros de exclusão | Remove restos deixados pelo versionamento. Só funciona em regras que não apagam arquivos antigos |

**Limpar envios interrompidos** e **Limpar registros de exclusão** ficam em **Opções avançadas**, onde você também pode dar um nome à regra. Em buckets sem versionamento, **Apagar versões antigas** também aparece ali. O prazo pode ir de 1 a 3650 dias. Depois de criada, a regra pode ser editada, pausada ou excluída.

{% hint style="warning" %}
Arquivos que já passaram do prazo também são apagados. A limpeza automática pode levar até um dia depois do prazo.
{% endhint %}

Com versionamento, combine **Apagar arquivos antigos** com **Apagar versões antigas** para liberar espaço.

***

## 🗑️ Esvaziar ou excluir um bucket

As duas ações ficam na **Zona de perigo**, no fim das **Configurações** do bucket.

<figure><img src="https://content.gitbook.com/content/vUqkKIFudeQ2TQOirm35/blobs/KhSapGS1wQk2v7JivLTz/object-storage-danger.png" alt="Zona de perigo com os botões Esvaziar bucket e Excluir bucket"><figcaption></figcaption></figure>

* **Esvaziar bucket** apaga todos os arquivos, versões anteriores e envios pendentes. O bucket continua existindo.
* **Excluir bucket** remove o bucket. Se ele ainda tiver conteúdo, o painel oferece **Esvaziar e excluir**.

Nos dois casos, confirme digitando o nome do bucket. Usuários que tinham acesso só a esse bucket também são removidos quando ele é excluído.

{% hint style="danger" %}
Esvaziar o bucket apaga todos os arquivos e versões de forma permanente.
{% endhint %}

***

## 🩺 Problemas comuns

<details>

<summary>O cliente S3 não conecta</summary>

Confira o endpoint `https://blob.discloud.com`, a região `default` e o path-style ativado. Use o nome S3 completo do bucket.

</details>

<details>

<summary>Acesso negado ao enviar ou baixar</summary>

Verifique se o usuário está ativo, se tem acesso a esse bucket e se a permissão dele permite a operação.

</details>

<details>

<summary>O navegador bloqueia o envio no meu site</summary>

Adicione o domínio exato do seu site no CORS do bucket e use uma URL assinada ainda válida.

</details>

<details>

<summary>Não consigo criar outro bucket</summary>

Toda a cota pode já estar reservada. Aumente a cota em **Gerenciar cota** ou reduza o espaço reservado de outro bucket. Confira também se você já chegou ao limite de 50 buckets.

</details>

<details>

<summary>O bucket parece vazio, mas ainda ocupa espaço</summary>

Com versionamento, versões antigas continuam guardadas. Use **Esvaziar bucket** ou uma regra de ciclo de vida para removê-las.

</details>

***

## 🧭 Próximos passos

Para automatizar a gestão dos buckets, use a API:

{% content-ref url="../api-and-sdks/api-overview/object-storage.md" %}
[object-storage.md](../api-and-sdks/api-overview/object-storage.md)
{% endcontent-ref %}

{% content-ref url="cdn.md" %}
[cdn.md](cdn.md)
{% endcontent-ref %}
