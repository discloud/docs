---
description: Crie e gerencie equipes, membros e permissões pela API.
icon: user-group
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

# Equipe

{% openapi-operation spec="api-endpoints-pt-v2" path="/teams" method="get" %}
[OpenAPI api-endpoints-pt-v2](https://raw.githubusercontent.com/discloud/apidoc/refs/heads/main/api-endpoints-pt-v2.openapi.yaml)
{% endopenapi-operation %}

{% openapi-operation spec="api-endpoints-pt-v2" path="/teams" method="post" %}
[OpenAPI api-endpoints-pt-v2](https://raw.githubusercontent.com/discloud/apidoc/refs/heads/main/api-endpoints-pt-v2.openapi.yaml)
{% endopenapi-operation %}

{% openapi-operation spec="api-endpoints-pt-v2" path="/teams/apps" method="get" %}
[OpenAPI api-endpoints-pt-v2](https://raw.githubusercontent.com/discloud/apidoc/refs/heads/main/api-endpoints-pt-v2.openapi.yaml)
{% endopenapi-operation %}

{% openapi-operation spec="api-endpoints-pt-v2" path="/teams/roles/{role}/permissions" method="get" %}
[OpenAPI api-endpoints-pt-v2](https://raw.githubusercontent.com/discloud/apidoc/refs/heads/main/api-endpoints-pt-v2.openapi.yaml)
{% endopenapi-operation %}

{% openapi-operation spec="api-endpoints-pt-v2" path="/teams/{teamID}" method="get" %}
[OpenAPI api-endpoints-pt-v2](https://raw.githubusercontent.com/discloud/apidoc/refs/heads/main/api-endpoints-pt-v2.openapi.yaml)
{% endopenapi-operation %}

{% openapi-operation spec="api-endpoints-pt-v2" path="/teams/{teamID}" method="delete" %}
[OpenAPI api-endpoints-pt-v2](https://raw.githubusercontent.com/discloud/apidoc/refs/heads/main/api-endpoints-pt-v2.openapi.yaml)
{% endopenapi-operation %}

{% openapi-operation spec="api-endpoints-pt-v2" path="/teams/{teamID}" method="patch" %}
[OpenAPI api-endpoints-pt-v2](https://raw.githubusercontent.com/discloud/apidoc/refs/heads/main/api-endpoints-pt-v2.openapi.yaml)
{% endopenapi-operation %}

{% openapi-operation spec="api-endpoints-pt-v2" path="/teams/{teamID}/members" method="get" %}
[OpenAPI api-endpoints-pt-v2](https://raw.githubusercontent.com/discloud/apidoc/refs/heads/main/api-endpoints-pt-v2.openapi.yaml)
{% endopenapi-operation %}

{% openapi-operation spec="api-endpoints-pt-v2" path="/teams/{teamID}/members" method="post" %}
[OpenAPI api-endpoints-pt-v2](https://raw.githubusercontent.com/discloud/apidoc/refs/heads/main/api-endpoints-pt-v2.openapi.yaml)
{% endopenapi-operation %}

{% openapi-operation spec="api-endpoints-pt-v2" path="/teams/{teamID}/members/{memberUserID}" method="delete" %}
[OpenAPI api-endpoints-pt-v2](https://raw.githubusercontent.com/discloud/apidoc/refs/heads/main/api-endpoints-pt-v2.openapi.yaml)
{% endopenapi-operation %}

{% openapi-operation spec="api-endpoints-pt-v2" path="/teams/{teamID}/members/{memberUserID}" method="patch" %}
[OpenAPI api-endpoints-pt-v2](https://raw.githubusercontent.com/discloud/apidoc/refs/heads/main/api-endpoints-pt-v2.openapi.yaml)
{% endopenapi-operation %}

{% openapi-operation spec="api-endpoints-pt-v2" path="/teams/{teamID}/leave" method="post" %}
[OpenAPI api-endpoints-pt-v2](https://raw.githubusercontent.com/discloud/apidoc/refs/heads/main/api-endpoints-pt-v2.openapi.yaml)
{% endopenapi-operation %}
