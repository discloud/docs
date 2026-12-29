---
description: Create and organize your projects and their applications through the API.
icon: cabinet-filing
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

# Project

{% openapi-operation spec="api-endpoints-en-v2" path="/projects" method="get" %}
[OpenAPI api-endpoints-en-v2](https://raw.githubusercontent.com/discloud/apidoc/refs/heads/main/api-endpoints-en-v2.openapi.yaml)
{% endopenapi-operation %}

{% openapi-operation spec="api-endpoints-en-v2" path="/projects" method="post" %}
[OpenAPI api-endpoints-en-v2](https://raw.githubusercontent.com/discloud/apidoc/refs/heads/main/api-endpoints-en-v2.openapi.yaml)
{% endopenapi-operation %}

{% openapi-operation spec="api-endpoints-en-v2" path="/projects/{projectID}" method="get" %}
[OpenAPI api-endpoints-en-v2](https://raw.githubusercontent.com/discloud/apidoc/refs/heads/main/api-endpoints-en-v2.openapi.yaml)
{% endopenapi-operation %}

{% openapi-operation spec="api-endpoints-en-v2" path="/projects/{projectID}" method="delete" %}
[OpenAPI api-endpoints-en-v2](https://raw.githubusercontent.com/discloud/apidoc/refs/heads/main/api-endpoints-en-v2.openapi.yaml)
{% endopenapi-operation %}

{% openapi-operation spec="api-endpoints-en-v2" path="/projects/{projectID}" method="patch" %}
[OpenAPI api-endpoints-en-v2](https://raw.githubusercontent.com/discloud/apidoc/refs/heads/main/api-endpoints-en-v2.openapi.yaml)
{% endopenapi-operation %}

{% openapi-operation spec="api-endpoints-en-v2" path="/projects/{projectID}/team" method="patch" %}
[OpenAPI api-endpoints-en-v2](https://raw.githubusercontent.com/discloud/apidoc/refs/heads/main/api-endpoints-en-v2.openapi.yaml)
{% endopenapi-operation %}

{% openapi-operation spec="api-endpoints-en-v2" path="/projects/{projectID}/apps" method="get" %}
[OpenAPI api-endpoints-en-v2](https://raw.githubusercontent.com/discloud/apidoc/refs/heads/main/api-endpoints-en-v2.openapi.yaml)
{% endopenapi-operation %}

{% openapi-operation spec="api-endpoints-en-v2" path="/projects/{projectID}/apps/{appID}" method="put" %}
[OpenAPI api-endpoints-en-v2](https://raw.githubusercontent.com/discloud/apidoc/refs/heads/main/api-endpoints-en-v2.openapi.yaml)
{% endopenapi-operation %}

{% openapi-operation spec="api-endpoints-en-v2" path="/projects/{projectID}/apps/{appID}" method="delete" %}
[OpenAPI api-endpoints-en-v2](https://raw.githubusercontent.com/discloud/apidoc/refs/heads/main/api-endpoints-en-v2.openapi.yaml)
{% endopenapi-operation %}
