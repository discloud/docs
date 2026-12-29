---
description: >-
  List, create, download and delete your applications' snapshots through the
  API.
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

{% openapi-operation spec="api-endpoints-en-v2" path="/snapshot" method="get" %}
[OpenAPI api-endpoints-en-v2](https://raw.githubusercontent.com/discloud/apidoc/refs/heads/main/api-endpoints-en-v2.openapi.yaml)
{% endopenapi-operation %}

{% openapi-operation spec="api-endpoints-en-v2" path="/snapshot/{appID}/versions/{version}" method="get" %}
[OpenAPI api-endpoints-en-v2](https://raw.githubusercontent.com/discloud/apidoc/refs/heads/main/api-endpoints-en-v2.openapi.yaml)
{% endopenapi-operation %}

{% openapi-operation spec="api-endpoints-en-v2" path="/snapshot/{appID}/versions/{version}" method="delete" %}
[OpenAPI api-endpoints-en-v2](https://raw.githubusercontent.com/discloud/apidoc/refs/heads/main/api-endpoints-en-v2.openapi.yaml)
{% endopenapi-operation %}

{% openapi-operation spec="api-endpoints-en-v2" path="/snapshot/{appID}" method="get" %}
[OpenAPI api-endpoints-en-v2](https://raw.githubusercontent.com/discloud/apidoc/refs/heads/main/api-endpoints-en-v2.openapi.yaml)
{% endopenapi-operation %}

{% openapi-operation spec="api-endpoints-en-v2" path="/snapshot/{appID}" method="post" %}
[OpenAPI api-endpoints-en-v2](https://raw.githubusercontent.com/discloud/apidoc/refs/heads/main/api-endpoints-en-v2.openapi.yaml)
{% endopenapi-operation %}
