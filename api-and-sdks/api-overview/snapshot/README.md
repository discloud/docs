---
description: Liste, crie, baixe e exclua snapshots das suas aplicações pela API.
icon: floppy-disk
layout:
  width: wide
  title:
    visible: true
  description:
    visible: true
  tableOfContents:
    visible: true
  outline:
    visible: true
  pagination:
    visible: true
  metadata:
    visible: true
  tags:
    visible: true
  actions:
    visible: true
  anchors:
    visible: true
---

# Snapshot

{% openapi-operation spec="api-endpoints-pt-v2" path="/snapshot" method="get" %}
[OpenAPI api-endpoints-pt-v2](https://raw.githubusercontent.com/discloud/apidoc/refs/heads/main/api-endpoints-pt-v2.openapi.yaml)
{% endopenapi-operation %}

{% openapi-operation spec="api-endpoints-pt-v2" path="/snapshot/{appID}/versions/{version}" method="get" %}
[OpenAPI api-endpoints-pt-v2](https://raw.githubusercontent.com/discloud/apidoc/refs/heads/main/api-endpoints-pt-v2.openapi.yaml)
{% endopenapi-operation %}

{% openapi-operation spec="api-endpoints-pt-v2" path="/snapshot/{appID}/versions/{version}" method="delete" %}
[OpenAPI api-endpoints-pt-v2](https://raw.githubusercontent.com/discloud/apidoc/refs/heads/main/api-endpoints-pt-v2.openapi.yaml)
{% endopenapi-operation %}

{% openapi-operation spec="api-endpoints-pt-v2" path="/snapshot/{appID}" method="get" %}
[OpenAPI api-endpoints-pt-v2](https://raw.githubusercontent.com/discloud/apidoc/refs/heads/main/api-endpoints-pt-v2.openapi.yaml)
{% endopenapi-operation %}

{% openapi-operation spec="api-endpoints-pt-v2" path="/snapshot/{appID}" method="post" %}
[OpenAPI api-endpoints-pt-v2](https://raw.githubusercontent.com/discloud/apidoc/refs/heads/main/api-endpoints-pt-v2.openapi.yaml)
{% endopenapi-operation %}
