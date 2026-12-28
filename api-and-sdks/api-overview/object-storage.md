---
description: Gerencie buckets, chaves S3 e arquivos do Object Storage pela API.
keywords:
  - bucket
  - s3
  - storage
  - api
icon: hard-drive
---

# Object Storage

{% hint style="info" %}
Esta API gerencia buckets e chaves. Para enviar e baixar arquivos, use um cliente S3 em `https://blob.discloud.com` ou uma URL assinada. Veja o guia de [Object Storage](../../platform-features/object-storage.md).
{% endhint %}

{% openapi-operation spec="api-endpoints-pt-v2" path="/object-storage/usage" method="get" %}
[OpenAPI api-endpoints-pt-v2](https://raw.githubusercontent.com/discloud/apidoc/refs/heads/main/api-endpoints-pt-v2.openapi.yaml)
{% endopenapi-operation %}

{% openapi-operation spec="api-endpoints-pt-v2" path="/object-storage/buckets" method="get" %}
[OpenAPI api-endpoints-pt-v2](https://raw.githubusercontent.com/discloud/apidoc/refs/heads/main/api-endpoints-pt-v2.openapi.yaml)
{% endopenapi-operation %}

{% openapi-operation spec="api-endpoints-pt-v2" path="/object-storage/buckets" method="post" %}
[OpenAPI api-endpoints-pt-v2](https://raw.githubusercontent.com/discloud/apidoc/refs/heads/main/api-endpoints-pt-v2.openapi.yaml)
{% endopenapi-operation %}

{% openapi-operation spec="api-endpoints-pt-v2" path="/object-storage/buckets/{slug}" method="get" %}
[OpenAPI api-endpoints-pt-v2](https://raw.githubusercontent.com/discloud/apidoc/refs/heads/main/api-endpoints-pt-v2.openapi.yaml)
{% endopenapi-operation %}

{% openapi-operation spec="api-endpoints-pt-v2" path="/object-storage/buckets/{slug}" method="patch" %}
[OpenAPI api-endpoints-pt-v2](https://raw.githubusercontent.com/discloud/apidoc/refs/heads/main/api-endpoints-pt-v2.openapi.yaml)
{% endopenapi-operation %}

{% openapi-operation spec="api-endpoints-pt-v2" path="/object-storage/buckets/{slug}" method="delete" %}
[OpenAPI api-endpoints-pt-v2](https://raw.githubusercontent.com/discloud/apidoc/refs/heads/main/api-endpoints-pt-v2.openapi.yaml)
{% endopenapi-operation %}

{% openapi-operation spec="api-endpoints-pt-v2" path="/object-storage/buckets/{slug}/purge" method="post" %}
[OpenAPI api-endpoints-pt-v2](https://raw.githubusercontent.com/discloud/apidoc/refs/heads/main/api-endpoints-pt-v2.openapi.yaml)
{% endopenapi-operation %}

{% openapi-operation spec="api-endpoints-pt-v2" path="/object-storage/keys" method="get" %}
[OpenAPI api-endpoints-pt-v2](https://raw.githubusercontent.com/discloud/apidoc/refs/heads/main/api-endpoints-pt-v2.openapi.yaml)
{% endopenapi-operation %}

{% openapi-operation spec="api-endpoints-pt-v2" path="/object-storage/keys" method="post" %}
[OpenAPI api-endpoints-pt-v2](https://raw.githubusercontent.com/discloud/apidoc/refs/heads/main/api-endpoints-pt-v2.openapi.yaml)
{% endopenapi-operation %}

{% openapi-operation spec="api-endpoints-pt-v2" path="/object-storage/keys/{accessKey}" method="patch" %}
[OpenAPI api-endpoints-pt-v2](https://raw.githubusercontent.com/discloud/apidoc/refs/heads/main/api-endpoints-pt-v2.openapi.yaml)
{% endopenapi-operation %}

{% openapi-operation spec="api-endpoints-pt-v2" path="/object-storage/keys/{accessKey}/toggle" method="post" %}
[OpenAPI api-endpoints-pt-v2](https://raw.githubusercontent.com/discloud/apidoc/refs/heads/main/api-endpoints-pt-v2.openapi.yaml)
{% endopenapi-operation %}

{% openapi-operation spec="api-endpoints-pt-v2" path="/object-storage/keys/{accessKey}/reset" method="post" %}
[OpenAPI api-endpoints-pt-v2](https://raw.githubusercontent.com/discloud/apidoc/refs/heads/main/api-endpoints-pt-v2.openapi.yaml)
{% endopenapi-operation %}

{% openapi-operation spec="api-endpoints-pt-v2" path="/object-storage/keys/{accessKey}" method="delete" %}
[OpenAPI api-endpoints-pt-v2](https://raw.githubusercontent.com/discloud/apidoc/refs/heads/main/api-endpoints-pt-v2.openapi.yaml)
{% endopenapi-operation %}

{% openapi-operation spec="api-endpoints-pt-v2" path="/object-storage/buckets/{slug}/objects" method="get" %}
[OpenAPI api-endpoints-pt-v2](https://raw.githubusercontent.com/discloud/apidoc/refs/heads/main/api-endpoints-pt-v2.openapi.yaml)
{% endopenapi-operation %}

{% openapi-operation spec="api-endpoints-pt-v2" path="/object-storage/buckets/{slug}/objects" method="delete" %}
[OpenAPI api-endpoints-pt-v2](https://raw.githubusercontent.com/discloud/apidoc/refs/heads/main/api-endpoints-pt-v2.openapi.yaml)
{% endopenapi-operation %}

{% openapi-operation spec="api-endpoints-pt-v2" path="/object-storage/buckets/{slug}/presign" method="post" %}
[OpenAPI api-endpoints-pt-v2](https://raw.githubusercontent.com/discloud/apidoc/refs/heads/main/api-endpoints-pt-v2.openapi.yaml)
{% endopenapi-operation %}

{% openapi-operation spec="api-endpoints-pt-v2" path="/object-storage/buckets/{slug}/cors" method="get" %}
[OpenAPI api-endpoints-pt-v2](https://raw.githubusercontent.com/discloud/apidoc/refs/heads/main/api-endpoints-pt-v2.openapi.yaml)
{% endopenapi-operation %}

{% openapi-operation spec="api-endpoints-pt-v2" path="/object-storage/buckets/{slug}/cors" method="put" %}
[OpenAPI api-endpoints-pt-v2](https://raw.githubusercontent.com/discloud/apidoc/refs/heads/main/api-endpoints-pt-v2.openapi.yaml)
{% endopenapi-operation %}

{% openapi-operation spec="api-endpoints-pt-v2" path="/object-storage/buckets/{slug}/lifecycle" method="get" %}
[OpenAPI api-endpoints-pt-v2](https://raw.githubusercontent.com/discloud/apidoc/refs/heads/main/api-endpoints-pt-v2.openapi.yaml)
{% endopenapi-operation %}

{% openapi-operation spec="api-endpoints-pt-v2" path="/object-storage/buckets/{slug}/lifecycle" method="put" %}
[OpenAPI api-endpoints-pt-v2](https://raw.githubusercontent.com/discloud/apidoc/refs/heads/main/api-endpoints-pt-v2.openapi.yaml)
{% endopenapi-operation %}

{% openapi-operation spec="api-endpoints-pt-v2" path="/object-storage/buckets/{slug}/copy-to-cdn" method="post" %}
[OpenAPI api-endpoints-pt-v2](https://raw.githubusercontent.com/discloud/apidoc/refs/heads/main/api-endpoints-pt-v2.openapi.yaml)
{% endopenapi-operation %}
