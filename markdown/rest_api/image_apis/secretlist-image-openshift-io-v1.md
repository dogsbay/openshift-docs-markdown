---
title: "SecretList [image.openshift.io/v1]"
---

{%- set _mod_docs_content_type = "ASSEMBLY" %}
# SecretList [image.openshift.io/v1] {id="secretlist-image-openshift-io-v1"}
{%- set toc = "macro" -%}
{%- set toc_title = true %}


Description
:   SecretList is a list of Secret.


Type
:     `object`


Required
:   *   `items`

## Specification {id="_specification"}

| Property | Type | Description |
| --- | --- | --- |
| `apiVersion` | `string` | APIVersion defines the versioned schema of this representation of an object. Servers should convert recognized schemas to the latest internal value, and may reject unrecognized values. More info: https://git.k8s.io/community/contributors/devel/sig-architecture/api-conventions.md#resources |
| `items` | [`array (Secret)`](/rest_api/security_apis/secret-v1#secret-v1) | Items is a list of secret objects. More info: https://kubernetes.io/docs/concepts/configuration/secret |
| `kind` | `string` | Kind is a string value representing the REST resource this object represents. Servers may infer this from the endpoint the client submits requests to. Cannot be updated. In CamelCase. More info: https://git.k8s.io/community/contributors/devel/sig-architecture/api-conventions.md#types-kinds |
| `metadata` | [`ListMeta`](/rest_api/objects/index#io-k8s-apimachinery-pkg-apis-meta-v1-ListMeta) | Standard list metadata. More info: https://git.k8s.io/community/contributors/devel/sig-architecture/api-conventions.md#types-kinds |

## API endpoints {id="_api_endpoints"}

The following API endpoints are available:

*   `/apis/image.openshift.io/v1/namespaces/{{ namespace }}/imagestreams/{{ name }}/secrets`{minja}
    *   `GET`: read secrets of the specified ImageStream

### /apis/image.openshift.io/v1/namespaces/{{ namespace }}/imagestreams/{{ name }}/secrets {asciidoc-title="/apis/image.openshift.io/v1/namespaces/{{ namespace }}/imagestreams/{{ name }}/secrets"}

**Global path parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `name` | `string` | name of the SecretList |


HTTP method
:     `GET`


Description
:     read secrets of the specified ImageStream

**HTTP responses**

| HTTP code | Reponse body |
| --- | --- |
| 200 - OK | [`SecretList`](/rest_api/image_apis/secretlist-image-openshift-io-v1#secretlist-image-openshift-io-v1) schema |
| 401 - Unauthorized | Empty |