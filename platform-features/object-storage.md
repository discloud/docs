---
description: >-
  Guarde arquivos em buckets compatíveis com S3 e gerencie tudo pelo Painel da
  Discloud.
keywords:
  - bucket
  - s3
  - storage
  - armazenamento
  - arquivos
  - blob
icon: hard-drive
tags:
  - novo
---

# Object Storage

## 📦 O que é o Object Storage?

O Object Storage é um **armazenamento de arquivos compatível com S3**. Você cria **buckets** no painel, organiza seus arquivos e conecta sua aplicação usando uma chave de acesso.

Ele serve para uploads de usuários, documentos, imagens, backups da sua aplicação e qualquer arquivo que precise ficar fora do disco do app.

{% hint style="info" %}
Os buckets são **privados** por padrão. Só quem tem uma chave de acesso ou um link temporário consegue ler os arquivos.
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

Nessa página você contrata o add-on e gerencia seus buckets, arquivos e chaves de acesso.

***

## 📋 Requisitos

{% hint style="success" %}
**Add-on Object Storage ativo** – O espaço é contratado em GB, separado do plano e da CDN.
{% endhint %}

| Limite                     | Valor |
| -------------------------- | ----- |
| Buckets por conta          | 20    |
| Chaves de acesso por conta | 50    |
| Espaço mínimo por bucket   | 1 GB  |

Cada bucket **reserva** uma parte do espaço contratado. O painel mostra quanto está reservado e quanto está sendo usado.

***

## 🚀 Primeiros passos

{% stepper %}
{% step %}
**Contrate o add-on**

Abra [Object Storage](https://discloud.com/dashboard/object-storage) e contrate o espaço que você precisa.
{% endstep %}

{% step %}
**Crie um bucket**

Escolha um nome e quanto espaço reservar para ele.
{% endstep %}

{% step %}
**Guarde a chave de acesso**

Copie a chave de acesso e a chave secreta geradas para o bucket.

{% hint style="warning" %}
A chave secreta aparece **uma única vez**. Se perder, gere uma nova.
{% endhint %}
{% endstep %}

{% step %}
**Envie seus arquivos**

Envie pelo próprio painel ou conecte sua aplicação com os dados S3.
{% endstep %}
{% endstepper %}

***

## 🪣 Buckets

O nome do bucket deve ter de 3 a 20 caracteres, com letras minúsculas, números e hífen, sem hífen no início, no fim ou repetido.

| Opção               | O que faz                                                         |
| ------------------- | ----------------------------------------------------------------- |
| **Espaço**          | Limite de armazenamento reservado para o bucket                   |
| **Privado**         | Só abre arquivos com chave de acesso ou link temporário (padrão)  |
| **Leitura pública** | Qualquer pessoa com o endereço do arquivo pode baixá-lo           |
| **Versionamento**   | Guarda versões antigas quando um arquivo é substituído ou apagado |

{% hint style="warning" %}
Versões antigas também ocupam espaço. Se ativar o versionamento, crie uma regra de ciclo de vida para limpá-las.
{% endhint %}

***

## 📁 Arquivos

Dentro do bucket você pode:

| Ação              | Efeito                                         |
| ----------------- | ---------------------------------------------- |
| Navegar           | Ver pastas e arquivos                          |
| Enviar            | Subir arquivos pelo painel                     |
| Baixar            | Abrir ou baixar um arquivo                     |
| Apagar            | Remover um arquivo ou uma pasta inteira        |
| Link temporário   | Compartilhar um arquivo por tempo limitado     |
| Enviar para a CDN | Publicar uma cópia do arquivo na [CDN](cdn.md) |

A cópia entre Object Storage e CDN exige os dois add-ons ativos e funciona com um arquivo por vez.

***

## 🔑 Chaves de acesso

Uma chave pode acessar um ou vários buckets. Crie uma para cada aplicação e dê só a permissão necessária.

| Permissão                  | Listar | Baixar | Enviar | Apagar | Configurar bucket |
| -------------------------- | ------ | ------ | ------ | ------ | ----------------- |
| Leitura                    | ✅      | ✅      | –      | –      | –                 |
| Escrita                    | ✅      | –      | ✅      | –      | –                 |
| Leitura e escrita (padrão) | ✅      | ✅      | ✅      | ✅      | –                 |
| Total                      | ✅      | ✅      | ✅      | ✅      | ✅                 |

Você pode desativar, trocar ou revogar uma chave a qualquer momento. Ao trocar, as duas partes da chave mudam.

***

## 🔌 Conectar sua aplicação

Use estes dados em qualquer cliente compatível com S3:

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

***

## ⚙️ Configurações do bucket

### 🌐 CORS

Se o seu site envia ou baixa arquivos direto pelo navegador, adicione o domínio dele no CORS do bucket, por exemplo `https://minhaloja.com`.

* Use HTTPS. HTTP só é aceito para testes em `localhost`.
* Até 20 domínios por bucket.
* No modo avançado, você escolhe métodos, headers e tempo de cache.
* CORS não libera o acesso aos arquivos. O navegador ainda precisa de um link temporário.

### ♻️ Ciclo de vida

Regras de ciclo de vida apagam arquivos automaticamente depois de um número de dias. Você pode aplicar a regra ao bucket inteiro ou só a uma pasta.

| Regra                          | O que faz                                            |
| ------------------------------ | ---------------------------------------------------- |
| Expirar arquivos               | Remove arquivos depois do prazo                      |
| Limpar versões antigas         | Apaga versões antigas e pode manter as mais recentes |
| Cancelar envios incompletos    | Descarta uploads que não terminaram                  |
| Remover marcadores de exclusão | Limpa restos deixados pelo versionamento             |

{% hint style="warning" %}
Arquivos que já passaram do prazo também são apagados. A limpeza roda periodicamente e pode atrasar cerca de um dia.
{% endhint %}

Com versionamento, combine a expiração de arquivos com a limpeza de versões antigas para liberar espaço.

***

## 🗑️ Excluir um bucket

O bucket precisa estar totalmente vazio. Com versionamento, versões antigas podem continuar guardadas mesmo quando a lista parece vazia.

{% stepper %}
{% step %}
**Esvazie o bucket**

Confirme digitando o nome do bucket. Todos os arquivos e versões são removidos.
{% endstep %}

{% step %}
**Exclua o bucket**

Depois que ele estiver vazio, exclua o bucket.
{% endstep %}
{% endstepper %}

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

Verifique se a chave está ativa, se tem acesso a esse bucket e se a permissão dela permite a operação.

</details>

<details>

<summary>O navegador bloqueia o envio no meu site</summary>

Adicione o domínio exato do seu site no CORS do bucket e use um link temporário ainda válido.

</details>

<details>

<summary>Não consigo excluir o bucket</summary>

Ainda há arquivos ou versões guardadas. Esvazie o bucket antes.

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
