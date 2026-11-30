---
title: "BrokerTemplateInstance [template.openshift.io/v1]"
---

{%- set _mod_docs_content_type = "ASSEMBLY" %}
# BrokerTemplateInstance [template.openshift.io/v1] {id="brokertemplateinstance-template-openshift-io-v1"}
{%- set toc = "macro" -%}
{%- set toc_title = true %}


Description
:   BrokerTemplateInstance holds the service broker-related state associated with a TemplateInstance.  BrokerTemplateInstance is part of an experimental API.


    Compatibility level 1: Stable within a major release for a minimum of 12 months or 3 minor releases (whichever is longer).


Type
:     `object`


Required
:   *   `spec`

## Specification {id="_specification"}

| Property | Type | Description |
| --- | --- | --- |
| `apiVersion` | `string` | APIVersion defines the versioned schema of this representation of an object. Servers should convert recognized schemas to the latest internal value, and may reject unrecognized values. More info: https://git.k8s.io/community/contributors/devel/sig-architecture/api-conventions.md#resources |
| `kind` | `string` | Kind is a string value representing the REST resource this object represents. Servers may infer this from the endpoint the client submits requests to. Cannot be updated. In CamelCase. More info: https://git.k8s.io/community/contributors/devel/sig-architecture/api-conventions.md#types-kinds |
| `metadata` | [`ObjectMeta`](/rest_api/objects/index#io-k8s-apimachinery-pkg-apis-meta-v1-ObjectMeta) | metadata is the standard object's metadata. More info: https://git.k8s.io/community/contributors/devel/sig-architecture/api-conventions.md#metadata |
| `spec` | `object` | BrokerTemplateInstanceSpec describes the state of a BrokerTemplateInstance. |

### .spec {id="_spec"}

Description
:   BrokerTemplateInstanceSpec describes the state of a BrokerTemplateInstance.


Type
:     `object`


Required
:   *   `templateInstance`
    *   `secret`

| Property | Type | Description |
| --- | --- | --- |
| `bindingIDs` | `array (string)` | bindingIDs is a list of 'binding_id's provided during successive bind calls to the template service broker. |
| `secret` | [`ObjectReference`](/rest_api/objects/index#io-k8s-api-core-v1-ObjectReference) | secret is a reference to a Secret object residing in a namespace, containing the necessary template parameters. |
| `templateInstance` | [`ObjectReference`](/rest_api/objects/index#io-k8s-api-core-v1-ObjectReference) | templateInstance is a reference to a TemplateInstance object residing in a namespace. |

## API endpoints {id="_api_endpoints"}

The following API endpoints are available:

*   `/apis/template.openshift.io/v1/brokertemplateinstances`
    *   `DELETE`: delete collection of BrokerTemplateInstance
    *   `GET`: list or watch objects of kind BrokerTemplateInstance
    *   `POST`: create a BrokerTemplateInstance
*   `/apis/template.openshift.io/v1/watch/brokertemplateinstances`
    *   `GET`: watch individual changes to a list of BrokerTemplateInstance. deprecated: use the &#x27;watch&#x27; parameter with a list operation instead.
*   `/apis/template.openshift.io/v1/brokertemplateinstances/{{ name }}`{minja}
    *   `DELETE`: delete a BrokerTemplateInstance
    *   `GET`: read the specified BrokerTemplateInstance
    *   `PATCH`: partially update the specified BrokerTemplateInstance
    *   `PUT`: replace the specified BrokerTemplateInstance
*   `/apis/template.openshift.io/v1/watch/brokertemplateinstances/{{ name }}`{minja}
    *   `GET`: watch changes to an object of kind BrokerTemplateInstance. deprecated: use the &#x27;watch&#x27; parameter with a list operation instead, filtered to a single item with the &#x27;fieldSelector&#x27; parameter.

### /apis/template.openshift.io/v1/brokertemplateinstances {id="_apistemplate_openshift_iov1brokertemplateinstances"}


HTTP method
:     `DELETE`


Description
:     delete collection of BrokerTemplateInstance

**Query parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `dryRun` | `string` | When present, indicates that modifications should not be persisted. An invalid or unrecognized dryRun directive will result in an error response and no further processing of the request. Valid values are: - All: all dry run stages will be processed |

**HTTP responses**

| HTTP code | Reponse body |
| --- | --- |
| 200 - OK | [`Status_v2`](/rest_api/objects/index#io-k8s-apimachinery-pkg-apis-meta-v1-Status_v2) schema |
| 401 - Unauthorized | Empty |


HTTP method
:     `GET`


Description
:     list or watch objects of kind BrokerTemplateInstance

**HTTP responses**

| HTTP code | Reponse body |
| --- | --- |
| 200 - OK | [`BrokerTemplateInstanceList`](/rest_api/objects/index#com-github-openshift-api-template-v1-BrokerTemplateInstanceList) schema |
| 401 - Unauthorized | Empty |


HTTP method
:     `POST`


Description
:     create a BrokerTemplateInstance

**Query parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `dryRun` | `string` | When present, indicates that modifications should not be persisted. An invalid or unrecognized dryRun directive will result in an error response and no further processing of the request. Valid values are: - All: all dry run stages will be processed |
| `fieldValidation` | `string` | fieldValidation instructs the server on how to handle objects in the request (POST/PUT/PATCH) containing unknown or duplicate fields. Valid values are: - Ignore: This will ignore any unknown fields that are silently dropped from the object, and will ignore all but the last duplicate field that the decoder encounters. This is the default behavior prior to v1.23. - Warn: This will send a warning via the standard warning response header for each unknown field that is dropped from the object, and for each duplicate field that is encountered. The request will still succeed if there are no other errors, and will only persist the last of any duplicate fields. This is the default in v1.23+ - Strict: This will fail the request with a BadRequest error if any unknown fields would be dropped from the object, or if any duplicate fields are present. The error returned from the server will contain all unknown and duplicate fields encountered. |

**Body parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `body` | [`BrokerTemplateInstance`](/rest_api/template_apis/brokertemplateinstance-template-openshift-io-v1#brokertemplateinstance-template-openshift-io-v1) schema |  |

**HTTP responses**

| HTTP code | Reponse body |
| --- | --- |
| 200 - OK | [`BrokerTemplateInstance`](/rest_api/template_apis/brokertemplateinstance-template-openshift-io-v1#brokertemplateinstance-template-openshift-io-v1) schema |
| 201 - Created | [`BrokerTemplateInstance`](/rest_api/template_apis/brokertemplateinstance-template-openshift-io-v1#brokertemplateinstance-template-openshift-io-v1) schema |
| 202 - Accepted | [`BrokerTemplateInstance`](/rest_api/template_apis/brokertemplateinstance-template-openshift-io-v1#brokertemplateinstance-template-openshift-io-v1) schema |
| 401 - Unauthorized | Empty |

### /apis/template.openshift.io/v1/watch/brokertemplateinstances {id="_apistemplate_openshift_iov1watchbrokertemplateinstances"}


HTTP method
:     `GET`


Description
:     watch individual changes to a list of BrokerTemplateInstance. deprecated: use the &#x27;watch&#x27; parameter with a list operation instead.

**HTTP responses**

| HTTP code | Reponse body |
| --- | --- |
| 200 - OK | [`WatchEvent`](/rest_api/objects/index#io-k8s-apimachinery-pkg-apis-meta-v1-WatchEvent) schema |
| 401 - Unauthorized | Empty |

### /apis/template.openshift.io/v1/brokertemplateinstances/{{ name }} {asciidoc-title="/apis/template.openshift.io/v1/brokertemplateinstances/{{ name }}"}

**Global path parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `name` | `string` | name of the BrokerTemplateInstance |


HTTP method
:     `DELETE`


Description
:     delete a BrokerTemplateInstance

**Query parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `dryRun` | `string` | When present, indicates that modifications should not be persisted. An invalid or unrecognized dryRun directive will result in an error response and no further processing of the request. Valid values are: - All: all dry run stages will be processed |

**HTTP responses**

| HTTP code | Reponse body |
| --- | --- |
| 200 - OK | [`Status_v2`](/rest_api/objects/index#io-k8s-apimachinery-pkg-apis-meta-v1-Status_v2) schema |
| 202 - Accepted | [`Status_v2`](/rest_api/objects/index#io-k8s-apimachinery-pkg-apis-meta-v1-Status_v2) schema |
| 401 - Unauthorized | Empty |


HTTP method
:     `GET`


Description
:     read the specified BrokerTemplateInstance

**HTTP responses**

| HTTP code | Reponse body |
| --- | --- |
| 200 - OK | [`BrokerTemplateInstance`](/rest_api/template_apis/brokertemplateinstance-template-openshift-io-v1#brokertemplateinstance-template-openshift-io-v1) schema |
| 401 - Unauthorized | Empty |


HTTP method
:     `PATCH`


Description
:     partially update the specified BrokerTemplateInstance

**Query parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `dryRun` | `string` | When present, indicates that modifications should not be persisted. An invalid or unrecognized dryRun directive will result in an error response and no further processing of the request. Valid values are: - All: all dry run stages will be processed |
| `fieldValidation` | `string` | fieldValidation instructs the server on how to handle objects in the request (POST/PUT/PATCH) containing unknown or duplicate fields. Valid values are: - Ignore: This will ignore any unknown fields that are silently dropped from the object, and will ignore all but the last duplicate field that the decoder encounters. This is the default behavior prior to v1.23. - Warn: This will send a warning via the standard warning response header for each unknown field that is dropped from the object, and for each duplicate field that is encountered. The request will still succeed if there are no other errors, and will only persist the last of any duplicate fields. This is the default in v1.23+ - Strict: This will fail the request with a BadRequest error if any unknown fields would be dropped from the object, or if any duplicate fields are present. The error returned from the server will contain all unknown and duplicate fields encountered. |

**HTTP responses**

| HTTP code | Reponse body |
| --- | --- |
| 200 - OK | [`BrokerTemplateInstance`](/rest_api/template_apis/brokertemplateinstance-template-openshift-io-v1#brokertemplateinstance-template-openshift-io-v1) schema |
| 201 - Created | [`BrokerTemplateInstance`](/rest_api/template_apis/brokertemplateinstance-template-openshift-io-v1#brokertemplateinstance-template-openshift-io-v1) schema |
| 401 - Unauthorized | Empty |


HTTP method
:     `PUT`


Description
:     replace the specified BrokerTemplateInstance

**Query parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `dryRun` | `string` | When present, indicates that modifications should not be persisted. An invalid or unrecognized dryRun directive will result in an error response and no further processing of the request. Valid values are: - All: all dry run stages will be processed |
| `fieldValidation` | `string` | fieldValidation instructs the server on how to handle objects in the request (POST/PUT/PATCH) containing unknown or duplicate fields. Valid values are: - Ignore: This will ignore any unknown fields that are silently dropped from the object, and will ignore all but the last duplicate field that the decoder encounters. This is the default behavior prior to v1.23. - Warn: This will send a warning via the standard warning response header for each unknown field that is dropped from the object, and for each duplicate field that is encountered. The request will still succeed if there are no other errors, and will only persist the last of any duplicate fields. This is the default in v1.23+ - Strict: This will fail the request with a BadRequest error if any unknown fields would be dropped from the object, or if any duplicate fields are present. The error returned from the server will contain all unknown and duplicate fields encountered. |

**Body parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `body` | [`BrokerTemplateInstance`](/rest_api/template_apis/brokertemplateinstance-template-openshift-io-v1#brokertemplateinstance-template-openshift-io-v1) schema |  |

**HTTP responses**

| HTTP code | Reponse body |
| --- | --- |
| 200 - OK | [`BrokerTemplateInstance`](/rest_api/template_apis/brokertemplateinstance-template-openshift-io-v1#brokertemplateinstance-template-openshift-io-v1) schema |
| 201 - Created | [`BrokerTemplateInstance`](/rest_api/template_apis/brokertemplateinstance-template-openshift-io-v1#brokertemplateinstance-template-openshift-io-v1) schema |
| 401 - Unauthorized | Empty |

### /apis/template.openshift.io/v1/watch/brokertemplateinstances/{{ name }} {asciidoc-title="/apis/template.openshift.io/v1/watch/brokertemplateinstances/{{ name }}"}

**Global path parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `name` | `string` | name of the BrokerTemplateInstance |


HTTP method
:     `GET`


Description
:     watch changes to an object of kind BrokerTemplateInstance. deprecated: use the &#x27;watch&#x27; parameter with a list operation instead, filtered to a single item with the &#x27;fieldSelector&#x27; parameter.

**HTTP responses**

| HTTP code | Reponse body |
| --- | --- |
| 200 - OK | [`WatchEvent`](/rest_api/objects/index#io-k8s-apimachinery-pkg-apis-meta-v1-WatchEvent) schema |
| 401 - Unauthorized | Empty |