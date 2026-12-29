---
description: Manage your applications' custom domains through the API.
icon: globe-www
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

# Custom Domain

{% openapi-operation spec="api-endpoints-en-v2" path="/customdomain/all" method="get" %}
[OpenAPI api-endpoints-en-v2](https://raw.githubusercontent.com/discloud/apidoc/refs/heads/main/api-endpoints-en-v2.openapi.yaml)
{% endopenapi-operation %}

{% openapi-operation spec="api-endpoints-en-v2" path="/customdomain/{domainName}" method="get" %}
[OpenAPI api-endpoints-en-v2](https://raw.githubusercontent.com/discloud/apidoc/refs/heads/main/api-endpoints-en-v2.openapi.yaml)
{% endopenapi-operation %}

{% openapi-operation spec="api-endpoints-en-v2" path="/customdomain/create" method="post" %}
[OpenAPI api-endpoints-en-v2](https://raw.githubusercontent.com/discloud/apidoc/refs/heads/main/api-endpoints-en-v2.openapi.yaml)
{% endopenapi-operation %}

{% openapi-operation spec="api-endpoints-en-v2" path="/customdomain/{domainName}/edit" method="put" %}
[OpenAPI api-endpoints-en-v2](https://raw.githubusercontent.com/discloud/apidoc/refs/heads/main/api-endpoints-en-v2.openapi.yaml)
{% endopenapi-operation %}

{% openapi-operation spec="api-endpoints-en-v2" path="/customdomain/{domainName}/remove" method="delete" %}
[OpenAPI api-endpoints-en-v2](https://raw.githubusercontent.com/discloud/apidoc/refs/heads/main/api-endpoints-en-v2.openapi.yaml)
{% endopenapi-operation %}

{% openapi-operation spec="api-endpoints-en-v2" path="/customdomain/{domainName}/verify" method="get" %}
[OpenAPI api-endpoints-en-v2](https://raw.githubusercontent.com/discloud/apidoc/refs/heads/main/api-endpoints-en-v2.openapi.yaml)
{% endopenapi-operation %}
