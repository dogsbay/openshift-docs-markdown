---
title: "EgressRouter [network.operator.openshift.io/v1]"
---

{%- set _mod_docs_content_type = "ASSEMBLY" %}
# EgressRouter [network.operator.openshift.io/v1] {id="egressrouter-network-operator-openshift-io-v1"}
{%- set toc = "macro" -%}
{%- set toc_title = true %}


Description
:   EgressRouter is a feature allowing the user to define an egress router
    that acts as a bridge between pods and external systems. The egress router runs
    a service that redirects egress traffic originating from a pod or a group of
    pods to a remote external system or multiple destinations as per configuration.


    It is consumed by the cluster-network-operator.
    More specifically, given an EgressRouter CR with &lt;name>, the CNO will create and manage:
    *   A service called &lt;name>
    *   An egress pod called &lt;name>
    *   A NAD called &lt;name>


    Compatibility level 1: Stable within a major release for a minimum of 12 months or 3 minor releases (whichever is longer).


    EgressRouter is a single egressrouter pod configuration object.


Type
:     `object`


Required
:   *   `spec`

## Specification {id="_specification"}

| Property | Type | Description |
| --- | --- | --- |
| `apiVersion` | `string` | APIVersion defines the versioned schema of this representation of an object. Servers should convert recognized schemas to the latest internal value, and may reject unrecognized values. More info: https://git.k8s.io/community/contributors/devel/sig-architecture/api-conventions.md#resources |
| `kind` | `string` | Kind is a string value representing the REST resource this object represents. Servers may infer this from the endpoint the client submits requests to. Cannot be updated. In CamelCase. More info: https://git.k8s.io/community/contributors/devel/sig-architecture/api-conventions.md#types-kinds |
| `metadata` | [`ObjectMeta`](/rest_api/objects/index#io-k8s-apimachinery-pkg-apis-meta-v1-ObjectMeta) | Standard object's metadata. More info: https://git.k8s.io/community/contributors/devel/sig-architecture/api-conventions.md#metadata |
| `spec` | `object` | Specification of the desired egress router. |
| `status` | `object` | Observed status of EgressRouter. |

### .spec {id="_spec"}

Description
:   Specification of the desired egress router.


Type
:     `object`


Required
:   *   `addresses`
    *   `mode`
    *   `networkInterface`

| Property | Type | Description |
| --- | --- | --- |
| `addresses` | `array` | List of IP addresses to configure on the pod's secondary interface. |
| `addresses[]` | `object` | EgressRouterAddress contains a pair of IP CIDR and gateway to be configured on the router's interface |
| `mode` | `string` | mode depicts the mode that is used for the egress router. The default mode is "Redirect" and is the only supported mode currently. |
| `networkInterface` | `object` | Specification of interface to create/use. The default is macvlan. Currently only macvlan is supported. |
| `redirect` | `object` | redirect represents the configuration parameters specific to redirect mode. |

### .spec.addresses {id="_spec_addresses"}

Description
:   List of IP addresses to configure on the pod's secondary interface.


Type
:     `array`

### .spec.addresses[] {id="_spec_addresses_2"}

Description
:   EgressRouterAddress contains a pair of IP CIDR and gateway to be configured on the router's interface


Type
:     `object`


Required
:   *   `ip`

| Property | Type | Description |
| --- | --- | --- |
| `gateway` | `string` | IP address of the next-hop gateway, if it cannot be automatically determined. Can be IPv4 or IPv6. |
| `ip` | `string` | ip is the address to configure on the router's interface. Can be IPv4 or IPv6. |

### .spec.networkInterface {id="_spec_networkinterface"}

Description
:   Specification of interface to create/use. The default is macvlan.
    Currently only macvlan is supported.


Type
:     `object`

| Property | Type | Description |
| --- | --- | --- |
| `macvlan` | `object` | Arguments specific to the interfaceType macvlan |

### .spec.networkInterface.macvlan {id="_spec_networkinterface_macvlan"}

Description
:   Arguments specific to the interfaceType macvlan


Type
:     `object`


Required
:   *   `mode`

| Property | Type | Description |
| --- | --- | --- |
| `master` | `string` | Name of the master interface. Need not be specified if it can be inferred from the IP address. |
| `mode` | `string` | mode depicts the mode that is used for the macvlan interface; one of Bridge\|Private\|VEPA\|Passthru. The default mode is "Bridge". |

### .spec.redirect {id="_spec_redirect"}

Description
:   redirect represents the configuration parameters specific to redirect mode.


Type
:     `object`

| Property | Type | Description |
| --- | --- | --- |
| `fallbackIP` | `string` | fallbackIP specifies the remote destination's IP address. Can be IPv4 or IPv6. If no redirect rules are specified, all traffic from the router are redirected to this IP. If redirect rules are specified, then any connections on any other port (undefined in the rules) on the router will be redirected to this IP. If redirect rules are specified and no fallback IP is provided, connections on other ports will simply be rejected. |
| `redirectRules` | `array` | List of L4RedirectRules that define the DNAT redirection from the pod to the destination in redirect mode. |
| `redirectRules[]` | `object` | L4RedirectRule defines a DNAT redirection from a given port to a destination IP and port. |

### .spec.redirect.redirectRules {id="_spec_redirect_redirectrules"}

Description
:   List of L4RedirectRules that define the DNAT redirection from the pod to the destination in redirect mode.


Type
:     `array`

### .spec.redirect.redirectRules[] {id="_spec_redirect_redirectrules_2"}

Description
:   L4RedirectRule defines a DNAT redirection from a given port to a destination IP and port.


Type
:     `object`


Required
:   *   `destinationIP`
    *   `port`
    *   `protocol`

| Property | Type | Description |
| --- | --- | --- |
| `destinationIP` | `string` | IP specifies the remote destination's IP address. Can be IPv4 or IPv6. |
| `port` | `integer` | port is the port number to which clients should send traffic to be redirected. |
| `protocol` | `string` | protocol can be TCP, SCTP or UDP. |
| `targetPort` | `integer` | targetPort allows specifying the port number on the remote destination to which the traffic gets redirected to. If unspecified, the value from "Port" is used. |

### .status {id="_status"}

Description
:   Observed status of EgressRouter.


Type
:     `object`


Required
:   *   `conditions`

| Property | Type | Description |
| --- | --- | --- |
| `conditions` | `array` | Observed status of the egress router |
| `conditions[]` | `object` | EgressRouterStatusCondition represents the state of the egress router's managed and monitored components. |

### .status.conditions {id="_status_conditions"}

Description
:   Observed status of the egress router


Type
:     `array`

### .status.conditions[] {id="_status_conditions_2"}

Description
:   EgressRouterStatusCondition represents the state of the egress router's
    managed and monitored components.


Type
:     `object`


Required
:   *   `status`
    *   `type`

| Property | Type | Description |
| --- | --- | --- |
| `lastTransitionTime` | `` | lastTransitionTime is the time of the last update to the current status property. |
| `message` | `string` | message provides additional information about the current condition. This is only to be consumed by humans.  It may contain Line Feed characters (U+000A), which should be rendered as new lines. |
| `reason` | `string` | reason is the CamelCase reason for the condition's current status. |
| `status` | `string` | status of the condition, one of True, False, Unknown. |
| `type` | `string` | type specifies the aspect reported by this condition; one of Available, Progressing, Degraded |

## API endpoints {id="_api_endpoints"}

The following API endpoints are available:

*   `/apis/network.operator.openshift.io/v1/egressrouters`
    *   `GET`: list objects of kind EgressRouter
*   `/apis/network.operator.openshift.io/v1/namespaces/{{ namespace }}/egressrouters`{minja}
    *   `DELETE`: delete collection of EgressRouter
    *   `GET`: list objects of kind EgressRouter
    *   `POST`: create an EgressRouter
*   `/apis/network.operator.openshift.io/v1/namespaces/{{ namespace }}/egressrouters/{{ name }}`{minja}
    *   `DELETE`: delete an EgressRouter
    *   `GET`: read the specified EgressRouter
    *   `PATCH`: partially update the specified EgressRouter
    *   `PUT`: replace the specified EgressRouter
*   `/apis/network.operator.openshift.io/v1/namespaces/{{ namespace }}/egressrouters/{{ name }}/status`{minja}
    *   `GET`: read status of the specified EgressRouter
    *   `PATCH`: partially update status of the specified EgressRouter
    *   `PUT`: replace status of the specified EgressRouter

### /apis/network.operator.openshift.io/v1/egressrouters {id="_apisnetwork_operator_openshift_iov1egressrouters"}


HTTP method
:     `GET`


Description
:     list objects of kind EgressRouter

**HTTP responses**

| HTTP code | Reponse body |
| --- | --- |
| 200 - OK | [`EgressRouterList`](/rest_api/objects/index#io-openshift-operator-network-v1-EgressRouterList) schema |
| 401 - Unauthorized | Empty |

### /apis/network.operator.openshift.io/v1/namespaces/{{ namespace }}/egressrouters {asciidoc-title="/apis/network.operator.openshift.io/v1/namespaces/{{ namespace }}/egressrouters"}


HTTP method
:     `DELETE`


Description
:     delete collection of EgressRouter

**HTTP responses**

| HTTP code | Reponse body |
| --- | --- |
| 200 - OK | [`Status`](/rest_api/objects/index#io-k8s-apimachinery-pkg-apis-meta-v1-Status) schema |
| 401 - Unauthorized | Empty |


HTTP method
:     `GET`


Description
:     list objects of kind EgressRouter

**HTTP responses**

| HTTP code | Reponse body |
| --- | --- |
| 200 - OK | [`EgressRouterList`](/rest_api/objects/index#io-openshift-operator-network-v1-EgressRouterList) schema |
| 401 - Unauthorized | Empty |


HTTP method
:     `POST`


Description
:     create an EgressRouter

**Query parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `dryRun` | `string` | When present, indicates that modifications should not be persisted. An invalid or unrecognized dryRun directive will result in an error response and no further processing of the request. Valid values are: - All: all dry run stages will be processed |
| `fieldValidation` | `string` | fieldValidation instructs the server on how to handle objects in the request (POST/PUT/PATCH) containing unknown or duplicate fields. Valid values are: - Ignore: This will ignore any unknown fields that are silently dropped from the object, and will ignore all but the last duplicate field that the decoder encounters. This is the default behavior prior to v1.23. - Warn: This will send a warning via the standard warning response header for each unknown field that is dropped from the object, and for each duplicate field that is encountered. The request will still succeed if there are no other errors, and will only persist the last of any duplicate fields. This is the default in v1.23+ - Strict: This will fail the request with a BadRequest error if any unknown fields would be dropped from the object, or if any duplicate fields are present. The error returned from the server will contain all unknown and duplicate fields encountered. |

**Body parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `body` | [`EgressRouter`](/rest_api/network_apis/egressrouter-network-operator-openshift-io-v1#egressrouter-network-operator-openshift-io-v1) schema |  |

**HTTP responses**

| HTTP code | Reponse body |
| --- | --- |
| 200 - OK | [`EgressRouter`](/rest_api/network_apis/egressrouter-network-operator-openshift-io-v1#egressrouter-network-operator-openshift-io-v1) schema |
| 201 - Created | [`EgressRouter`](/rest_api/network_apis/egressrouter-network-operator-openshift-io-v1#egressrouter-network-operator-openshift-io-v1) schema |
| 202 - Accepted | [`EgressRouter`](/rest_api/network_apis/egressrouter-network-operator-openshift-io-v1#egressrouter-network-operator-openshift-io-v1) schema |
| 401 - Unauthorized | Empty |

### /apis/network.operator.openshift.io/v1/namespaces/{{ namespace }}/egressrouters/{{ name }} {asciidoc-title="/apis/network.operator.openshift.io/v1/namespaces/{{ namespace }}/egressrouters/{{ name }}"}

**Global path parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `name` | `string` | name of the EgressRouter |


HTTP method
:     `DELETE`


Description
:     delete an EgressRouter

**Query parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `dryRun` | `string` | When present, indicates that modifications should not be persisted. An invalid or unrecognized dryRun directive will result in an error response and no further processing of the request. Valid values are: - All: all dry run stages will be processed |

**HTTP responses**

| HTTP code | Reponse body |
| --- | --- |
| 200 - OK | [`Status`](/rest_api/objects/index#io-k8s-apimachinery-pkg-apis-meta-v1-Status) schema |
| 202 - Accepted | [`Status`](/rest_api/objects/index#io-k8s-apimachinery-pkg-apis-meta-v1-Status) schema |
| 401 - Unauthorized | Empty |


HTTP method
:     `GET`


Description
:     read the specified EgressRouter

**HTTP responses**

| HTTP code | Reponse body |
| --- | --- |
| 200 - OK | [`EgressRouter`](/rest_api/network_apis/egressrouter-network-operator-openshift-io-v1#egressrouter-network-operator-openshift-io-v1) schema |
| 401 - Unauthorized | Empty |


HTTP method
:     `PATCH`


Description
:     partially update the specified EgressRouter

**Query parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `dryRun` | `string` | When present, indicates that modifications should not be persisted. An invalid or unrecognized dryRun directive will result in an error response and no further processing of the request. Valid values are: - All: all dry run stages will be processed |
| `fieldValidation` | `string` | fieldValidation instructs the server on how to handle objects in the request (POST/PUT/PATCH) containing unknown or duplicate fields. Valid values are: - Ignore: This will ignore any unknown fields that are silently dropped from the object, and will ignore all but the last duplicate field that the decoder encounters. This is the default behavior prior to v1.23. - Warn: This will send a warning via the standard warning response header for each unknown field that is dropped from the object, and for each duplicate field that is encountered. The request will still succeed if there are no other errors, and will only persist the last of any duplicate fields. This is the default in v1.23+ - Strict: This will fail the request with a BadRequest error if any unknown fields would be dropped from the object, or if any duplicate fields are present. The error returned from the server will contain all unknown and duplicate fields encountered. |

**HTTP responses**

| HTTP code | Reponse body |
| --- | --- |
| 200 - OK | [`EgressRouter`](/rest_api/network_apis/egressrouter-network-operator-openshift-io-v1#egressrouter-network-operator-openshift-io-v1) schema |
| 401 - Unauthorized | Empty |


HTTP method
:     `PUT`


Description
:     replace the specified EgressRouter

**Query parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `dryRun` | `string` | When present, indicates that modifications should not be persisted. An invalid or unrecognized dryRun directive will result in an error response and no further processing of the request. Valid values are: - All: all dry run stages will be processed |
| `fieldValidation` | `string` | fieldValidation instructs the server on how to handle objects in the request (POST/PUT/PATCH) containing unknown or duplicate fields. Valid values are: - Ignore: This will ignore any unknown fields that are silently dropped from the object, and will ignore all but the last duplicate field that the decoder encounters. This is the default behavior prior to v1.23. - Warn: This will send a warning via the standard warning response header for each unknown field that is dropped from the object, and for each duplicate field that is encountered. The request will still succeed if there are no other errors, and will only persist the last of any duplicate fields. This is the default in v1.23+ - Strict: This will fail the request with a BadRequest error if any unknown fields would be dropped from the object, or if any duplicate fields are present. The error returned from the server will contain all unknown and duplicate fields encountered. |

**Body parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `body` | [`EgressRouter`](/rest_api/network_apis/egressrouter-network-operator-openshift-io-v1#egressrouter-network-operator-openshift-io-v1) schema |  |

**HTTP responses**

| HTTP code | Reponse body |
| --- | --- |
| 200 - OK | [`EgressRouter`](/rest_api/network_apis/egressrouter-network-operator-openshift-io-v1#egressrouter-network-operator-openshift-io-v1) schema |
| 201 - Created | [`EgressRouter`](/rest_api/network_apis/egressrouter-network-operator-openshift-io-v1#egressrouter-network-operator-openshift-io-v1) schema |
| 401 - Unauthorized | Empty |

### /apis/network.operator.openshift.io/v1/namespaces/{{ namespace }}/egressrouters/{{ name }}/status {asciidoc-title="/apis/network.operator.openshift.io/v1/namespaces/{{ namespace }}/egressrouters/{{ name }}/status"}

**Global path parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `name` | `string` | name of the EgressRouter |


HTTP method
:     `GET`


Description
:     read status of the specified EgressRouter

**HTTP responses**

| HTTP code | Reponse body |
| --- | --- |
| 200 - OK | [`EgressRouter`](/rest_api/network_apis/egressrouter-network-operator-openshift-io-v1#egressrouter-network-operator-openshift-io-v1) schema |
| 401 - Unauthorized | Empty |


HTTP method
:     `PATCH`


Description
:     partially update status of the specified EgressRouter

**Query parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `dryRun` | `string` | When present, indicates that modifications should not be persisted. An invalid or unrecognized dryRun directive will result in an error response and no further processing of the request. Valid values are: - All: all dry run stages will be processed |
| `fieldValidation` | `string` | fieldValidation instructs the server on how to handle objects in the request (POST/PUT/PATCH) containing unknown or duplicate fields. Valid values are: - Ignore: This will ignore any unknown fields that are silently dropped from the object, and will ignore all but the last duplicate field that the decoder encounters. This is the default behavior prior to v1.23. - Warn: This will send a warning via the standard warning response header for each unknown field that is dropped from the object, and for each duplicate field that is encountered. The request will still succeed if there are no other errors, and will only persist the last of any duplicate fields. This is the default in v1.23+ - Strict: This will fail the request with a BadRequest error if any unknown fields would be dropped from the object, or if any duplicate fields are present. The error returned from the server will contain all unknown and duplicate fields encountered. |

**HTTP responses**

| HTTP code | Reponse body |
| --- | --- |
| 200 - OK | [`EgressRouter`](/rest_api/network_apis/egressrouter-network-operator-openshift-io-v1#egressrouter-network-operator-openshift-io-v1) schema |
| 401 - Unauthorized | Empty |


HTTP method
:     `PUT`


Description
:     replace status of the specified EgressRouter

**Query parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `dryRun` | `string` | When present, indicates that modifications should not be persisted. An invalid or unrecognized dryRun directive will result in an error response and no further processing of the request. Valid values are: - All: all dry run stages will be processed |
| `fieldValidation` | `string` | fieldValidation instructs the server on how to handle objects in the request (POST/PUT/PATCH) containing unknown or duplicate fields. Valid values are: - Ignore: This will ignore any unknown fields that are silently dropped from the object, and will ignore all but the last duplicate field that the decoder encounters. This is the default behavior prior to v1.23. - Warn: This will send a warning via the standard warning response header for each unknown field that is dropped from the object, and for each duplicate field that is encountered. The request will still succeed if there are no other errors, and will only persist the last of any duplicate fields. This is the default in v1.23+ - Strict: This will fail the request with a BadRequest error if any unknown fields would be dropped from the object, or if any duplicate fields are present. The error returned from the server will contain all unknown and duplicate fields encountered. |

**Body parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| `body` | [`EgressRouter`](/rest_api/network_apis/egressrouter-network-operator-openshift-io-v1#egressrouter-network-operator-openshift-io-v1) schema |  |

**HTTP responses**

| HTTP code | Reponse body |
| --- | --- |
| 200 - OK | [`EgressRouter`](/rest_api/network_apis/egressrouter-network-operator-openshift-io-v1#egressrouter-network-operator-openshift-io-v1) schema |
| 201 - Created | [`EgressRouter`](/rest_api/network_apis/egressrouter-network-operator-openshift-io-v1#egressrouter-network-operator-openshift-io-v1) schema |
| 401 - Unauthorized | Empty |