{%- set _mod_docs_content_type = "REFERENCE" %}
# Logging 5.6 API reference {id="logging-5-6-api-ref"}
{%- set toc = true -%}
{%- set toclevels = "4" %}

## ClusterLogForwarder {id="_clusterlogforwarder"}
ClusterLogForwarder is an API to configure forwarding logs.

You configure forwarding by specifying a list of `pipelines`,
which forward from a set of named inputs to a set of named outputs.

There are built-in input names for common log categories, and you can
define custom inputs to do additional filtering.

There is a built-in output name for the default openshift log store, but
you can define your own outputs with a URL and other connection information
to forward logs to other stores or processors, inside or outside the cluster.

For more details see the documentation on the API fields.

| Property | Type | Description |
| --- | --- | --- |
| spec | object | Specification of the desired behavior of ClusterLogForwarder |
| status | object | Status of the ClusterLogForwarder |

### .spec {id="_spec"}
#### Description {id="_description"}
ClusterLogForwarderSpec defines how logs should be forwarded to remote targets.

##### Type {id="_type"}
*   object

| Property | Type | Description |
| --- | --- | --- |
| inputs | array | **(optional)** Inputs are named filters for log messages to be forwarded. |
| outputDefaults | object | **(optional)** DEPRECATED OutputDefaults specify forwarder config explicitly for the default store. |
| outputs | array | **(optional)** Outputs are named destinations for log messages. |
| pipelines | array | Pipelines forward the messages selected by a set of inputs to a set of outputs. |

### .spec.inputs[] {id="_spec_inputs"}
#### Description {id="_description_2"}
InputSpec defines a selector of log messages.

##### Type {id="_type_2"}
*   array

| Property | Type | Description |
| --- | --- | --- |
| application | object | **(optional)** Application, if present, enables named set of `application` logs that |
| name | string | Name used to refer to the input of a `pipeline`. |

### .spec.inputs[].application {id="_spec_inputs_application"}
#### Description {id="_description_3"}
Application log selector.
All conditions in the selector must be satisfied (logical AND) to select logs.

##### Type {id="_type_3"}
*   object

| Property | Type | Description |
| --- | --- | --- |
| namespaces | array | **(optional)** Namespaces from which to collect application logs. |
| selector | object | **(optional)** Selector for logs from pods with matching labels. |

### .spec.inputs[].application.namespaces[] {id="_spec_inputs_application_namespaces"}
#### Description {id="_description_4"}

##### Type {id="_type_4"}
*   array

### .spec.inputs[].application.selector {id="_spec_inputs_application_selector"}
#### Description {id="_description_5"}
A label selector is a label query over a set of resources.

##### Type {id="_type_5"}
*   object

| Property | Type | Description |
| --- | --- | --- |
| matchLabels | object | **(optional)** matchLabels is a map of {key,value} pairs. A single {key,value} in the matchLabels |

### .spec.inputs[].application.selector.matchLabels {id="_spec_inputs_application_selector_matchlabels"}
#### Description {id="_description_6"}

##### Type {id="_type_6"}
*   object

### .spec.outputDefaults {id="_spec_outputdefaults"}
#### Description {id="_description_7"}

##### Type {id="_type_7"}
*   object

| Property | Type | Description |
| --- | --- | --- |
| elasticsearch | object | **(optional)** Elasticsearch OutputSpec default values |

### .spec.outputDefaults.elasticsearch {id="_spec_outputdefaults_elasticsearch"}
#### Description {id="_description_8"}
ElasticsearchStructuredSpec is spec related to structured log changes to determine the elasticsearch index

##### Type {id="_type_8"}
*   object

| Property | Type | Description |
| --- | --- | --- |
| enableStructuredContainerLogs | bool | **(optional)** EnableStructuredContainerLogs enables multi-container structured logs to allow |
| structuredTypeKey | string | **(optional)** StructuredTypeKey specifies the metadata key to be used as name of elasticsearch index |
| structuredTypeName | string | **(optional)** StructuredTypeName specifies the name of elasticsearch schema |

### .spec.outputs[] {id="_spec_outputs"}
#### Description {id="_description_9"}
Output defines a destination for log messages.

##### Type {id="_type_9"}
*   array

<table>
<thead>
<tr>
  <th>Property</th>
  <th>Type</th>
  <th>Description</th>
</tr>
</thead>
<tbody>
<tr>
  <td>syslog</td>
  <td>object</td>
  <td><strong>(optional)</strong></td>
</tr>
<tr>
  <td>fluentdForward</td>
  <td>object</td>
  <td><strong>(optional)</strong></td>
</tr>
<tr>
  <td>elasticsearch</td>
  <td>object</td>
  <td><strong>(optional)</strong></td>
</tr>
<tr>
  <td>kafka</td>
  <td>object</td>
  <td><strong>(optional)</strong></td>
</tr>
<tr>
  <td>cloudwatch</td>
  <td>object</td>
  <td><strong>(optional)</strong></td>
</tr>
<tr>
  <td>loki</td>
  <td>object</td>
  <td><strong>(optional)</strong></td>
</tr>
<tr>
  <td>googleCloudLogging</td>
  <td>object</td>
  <td><strong>(optional)</strong></td>
</tr>
<tr>
  <td>splunk</td>
  <td>object</td>
  <td><strong>(optional)</strong></td>
</tr>
<tr>
  <td>name</td>
  <td>string</td>
  <td>Name used to refer to the output from a <code>pipeline</code>.</td>
</tr>
<tr>
  <td>secret</td>
  <td>object</td>
  <td><strong>(optional)</strong> Secret for authentication.</td>
</tr>
<tr>
  <td>tls</td>
  <td>object</td>
  <td>TLS contains settings for controlling options on TLS client connections.</td>
</tr>
<tr>
  <td>type</td>
  <td>string</td>
  <td>Type of output plugin.</td>
</tr>
<tr>
  <td>url</td>
  <td>string</td>
  <td><strong>(optional)</strong> URL to send log records to.</td>
</tr>
</tbody>
</table>

### .spec.outputs[].secret {id="_spec_outputs_secret"}
#### Description {id="_description_10"}
OutputSecretSpec is a secret reference containing name only, no namespace.

##### Type {id="_type_10"}
*   object

| Property | Type | Description |
| --- | --- | --- |
| name | string | Name of a secret in the namespace configured for log forwarder secrets. |

### .spec.outputs[].tls {id="_spec_outputs_tls"}
#### Description {id="_description_11"}
OutputTLSSpec contains options for TLS connections that are agnostic to the output type.

##### Type {id="_type_11"}
*   object

| Property | Type | Description |
| --- | --- | --- |
| insecureSkipVerify | bool | If InsecureSkipVerify is true, then the TLS client will be configured to ignore errors with certificates. |

### .spec.pipelines[] {id="_spec_pipelines"}
#### Description {id="_description_12"}
PipelinesSpec link a set of inputs to a set of outputs.

##### Type {id="_type_12"}
*   array

| Property | Type | Description |
| --- | --- | --- |
| detectMultilineErrors | bool | **(optional)** DetectMultilineErrors enables multiline error detection of container logs |
| inputRefs | array | InputRefs lists the names (`input.name`) of inputs to this pipeline. |
| labels | object | **(optional)** Labels applied to log records passing through this pipeline. |
| name | string | **(optional)** Name is optional, but must be unique in the `pipelines` list if provided. |
| outputRefs | array | OutputRefs lists the names (`output.name`) of outputs from this pipeline. |
| parse | string | **(optional)** Parse enables parsing of log entries into structured logs |

### .spec.pipelines[].inputRefs[] {id="_spec_pipelines_inputrefs"}
#### Description {id="_description_13"}

##### Type {id="_type_13"}
*   array

### .spec.pipelines[].labels {id="_spec_pipelines_labels"}
#### Description {id="_description_14"}

##### Type {id="_type_14"}
*   object

### .spec.pipelines[].outputRefs[] {id="_spec_pipelines_outputrefs"}
#### Description {id="_description_15"}

##### Type {id="_type_15"}
*   array

### .status {id="_status"}
#### Description {id="_description_16"}
ClusterLogForwarderStatus defines the observed state of ClusterLogForwarder

##### Type {id="_type_16"}
*   object

| Property | Type | Description |
| --- | --- | --- |
| conditions | object | Conditions of the log forwarder. |
| inputs | Conditions | Inputs maps input name to condition of the input. |
| outputs | Conditions | Outputs maps output name to condition of the output. |
| pipelines | Conditions | Pipelines maps pipeline name to condition of the pipeline. |

### .status.conditions {id="_status_conditions"}
#### Description {id="_description_17"}

##### Type {id="_type_17"}
*   object

### .status.inputs {id="_status_inputs"}
#### Description {id="_description_18"}

##### Type {id="_type_18"}
*   Conditions

### .status.outputs {id="_status_outputs"}
#### Description {id="_description_19"}

##### Type {id="_type_19"}
*   Conditions

### .status.pipelines {id="_status_pipelines"}
#### Description {id="_description_20"}

##### Type {id="_type_20"}
*   Conditions== ClusterLogging
A Red Hat OpenShift Logging instance. ClusterLogging is the Schema for the clusterloggings API

| Property | Type | Description |
| --- | --- | --- |
| spec | object | Specification of the desired behavior of ClusterLogging |
| status | object | Status defines the observed state of ClusterLogging |

### .spec {id="_spec_2"}
#### Description {id="_description_21"}
ClusterLoggingSpec defines the desired state of ClusterLogging

##### Type {id="_type_21"}
*   object

| Property | Type | Description |
| --- | --- | --- |
| collection | object | Specification of the Collection component for the cluster |
| curation | object | **(DEPRECATED)** **(optional)** Deprecated. Specification of the Curation component for the cluster |
| forwarder | object | **(DEPRECATED)** **(optional)** Deprecated. Specification for Forwarder component for the cluster |
| logStore | object | **(optional)** Specification of the Log Storage component for the cluster |
| managementState | string | **(optional)** Indicator if the resource is &#39;Managed&#39; or &#39;Unmanaged&#39; by the operator |
| visualization | object | **(optional)** Specification of the Visualization component for the cluster |

### .spec.collection {id="_spec_collection"}
#### Description {id="_description_22"}
This is the struct that will contain information pertinent to Log and event collection

##### Type {id="_type_22"}
*   object

| Property | Type | Description |
| --- | --- | --- |
| resources | object | **(optional)** The resource requirements for the collector |
| nodeSelector | object | **(optional)** Define which Nodes the Pods are scheduled on. |
| tolerations | array | **(optional)** Define the tolerations the Pods will accept |
| fluentd | object | **(optional)** Fluentd represents the configuration for forwarders of type fluentd. |
| logs | object | **(DEPRECATED)** **(optional)** Deprecated. Specification of Log Collection for the cluster |
| type | string | **(optional)** The type of Log Collection to configure |

### .spec.collection.fluentd {id="_spec_collection_fluentd"}
#### Description {id="_description_23"}
FluentdForwarderSpec represents the configuration for forwarders of type fluentd.

##### Type {id="_type_23"}
*   object

| Property | Type | Description |
| --- | --- | --- |
| buffer | object |  |
| inFile | object |  |

### .spec.collection.fluentd.buffer {id="_spec_collection_fluentd_buffer"}
#### Description {id="_description_24"}
FluentdBufferSpec represents a subset of fluentd buffer parameters to tune
the buffer configuration for all fluentd outputs. It supports a subset of
parameters to configure buffer and queue sizing, flush operations and retry
flushing.

For general parameters refer to:
https://docs.fluentd.org/configuration/buffer-section#buffering-parameters

For flush parameters refer to:
https://docs.fluentd.org/configuration/buffer-section#flushing-parameters

For retry parameters refer to:
https://docs.fluentd.org/configuration/buffer-section#retries-parameters

##### Type {id="_type_24"}
*   object

| Property | Type | Description |
| --- | --- | --- |
| chunkLimitSize | string | **(optional)** ChunkLimitSize represents the maximum size of each chunk. Events will be |
| flushInterval | string | **(optional)** FlushInterval represents the time duration to wait between two consecutive flush |
| flushMode | string | **(optional)** FlushMode represents the mode of the flushing thread to write chunks. The mode |
| flushThreadCount | int | **(optional)** FlushThreadCount reprents the number of threads used by the fluentd buffer |
| overflowAction | string | **(optional)** OverflowAction represents the action for the fluentd buffer plugin to |
| retryMaxInterval | string | **(optional)** RetryMaxInterval represents the maximum time interval for exponential backoff |
| retryTimeout | string | **(optional)** RetryTimeout represents the maximum time interval to attempt retries before giving up |
| retryType | string | **(optional)** RetryType represents the type of retrying flush operations. Flush operations can |
| retryWait | string | **(optional)** RetryWait represents the time duration between two consecutive retries to flush |
| totalLimitSize | string | **(optional)** TotalLimitSize represents the threshold of node space allowed per fluentd |

### .spec.collection.fluentd.inFile {id="_spec_collection_fluentd_infile"}
#### Description {id="_description_25"}
FluentdInFileSpec represents a subset of fluentd in-tail plugin parameters
to tune the configuration for all fluentd in-tail inputs.

For general parameters refer to:
https://docs.fluentd.org/input/tail#parameters

##### Type {id="_type_25"}
*   object

| Property | Type | Description |
| --- | --- | --- |
| readLinesLimit | int | **(optional)** ReadLinesLimit represents the number of lines to read with each I/O operation |

### .spec.collection.logs {id="_spec_collection_logs"}
#### Description {id="_description_26"}

##### Type {id="_type_26"}
*   object

| Property | Type | Description |
| --- | --- | --- |
| fluentd | object | Specification of the Fluentd Log Collection component |
| type | string | The type of Log Collection to configure |

### .spec.collection.logs.fluentd {id="_spec_collection_logs_fluentd"}
#### Description {id="_description_27"}
CollectorSpec is spec to define scheduling and resources for a collector

##### Type {id="_type_27"}
*   object

| Property | Type | Description |
| --- | --- | --- |
| nodeSelector | object | **(optional)** Define which Nodes the Pods are scheduled on. |
| resources | object | **(optional)** The resource requirements for the collector |
| tolerations | array | **(optional)** Define the tolerations the Pods will accept |

### .spec.collection.logs.fluentd.nodeSelector {id="_spec_collection_logs_fluentd_nodeselector"}
#### Description {id="_description_28"}

##### Type {id="_type_28"}
*   object

### .spec.collection.logs.fluentd.resources {id="_spec_collection_logs_fluentd_resources"}
#### Description {id="_description_29"}

##### Type {id="_type_29"}
*   object

| Property | Type | Description |
| --- | --- | --- |
| limits | object | **(optional)** Limits describes the maximum amount of compute resources allowed. |
| requests | object | **(optional)** Requests describes the minimum amount of compute resources required. |

### .spec.collection.logs.fluentd.resources.limits {id="_spec_collection_logs_fluentd_resources_limits"}
#### Description {id="_description_30"}

##### Type {id="_type_30"}
*   object

### .spec.collection.logs.fluentd.resources.requests {id="_spec_collection_logs_fluentd_resources_requests"}
#### Description {id="_description_31"}

##### Type {id="_type_31"}
*   object

### .spec.collection.logs.fluentd.tolerations[] {id="_spec_collection_logs_fluentd_tolerations"}
#### Description {id="_description_32"}

##### Type {id="_type_32"}
*   array

| Property | Type | Description |
| --- | --- | --- |
| effect | string | **(optional)** Effect indicates the taint effect to match. Empty means match all taint effects. |
| key | string | **(optional)** Key is the taint key that the toleration applies to. Empty means match all taint keys. |
| operator | string | **(optional)** Operator represents a key&#39;s relationship to the value. |
| tolerationSeconds | int | **(optional)** TolerationSeconds represents the period of time the toleration (which must be |
| value | string | **(optional)** Value is the taint value the toleration matches to. |

### .spec.collection.logs.fluentd.tolerations[].tolerationSeconds {id="_spec_collection_logs_fluentd_tolerations_tolerationseconds"}
#### Description {id="_description_33"}

##### Type {id="_type_33"}
*   int

### .spec.curation {id="_spec_curation"}
#### Description {id="_description_34"}
This is the struct that will contain information pertinent to Log curation (Curator)

##### Type {id="_type_34"}
*   object

| Property | Type | Description |
| --- | --- | --- |
| curator | object | The specification of curation to configure |
| type | string | The kind of curation to configure |

### .spec.curation.curator {id="_spec_curation_curator"}
#### Description {id="_description_35"}

##### Type {id="_type_35"}
*   object

| Property | Type | Description |
| --- | --- | --- |
| nodeSelector | object | Define which Nodes the Pods are scheduled on. |
| resources | object | **(optional)** The resource requirements for Curator |
| schedule | string | The cron schedule that the Curator job is run. Defaults to &#34;30 3 * * *&#34; |
| tolerations | array |  |

### .spec.curation.curator.nodeSelector {id="_spec_curation_curator_nodeselector"}
#### Description {id="_description_36"}

##### Type {id="_type_36"}
*   object

### .spec.curation.curator.resources {id="_spec_curation_curator_resources"}
#### Description {id="_description_37"}

##### Type {id="_type_37"}
*   object

| Property | Type | Description |
| --- | --- | --- |
| limits | object | **(optional)** Limits describes the maximum amount of compute resources allowed. |
| requests | object | **(optional)** Requests describes the minimum amount of compute resources required. |

### .spec.curation.curator.resources.limits {id="_spec_curation_curator_resources_limits"}
#### Description {id="_description_38"}

##### Type {id="_type_38"}
*   object

### .spec.curation.curator.resources.requests {id="_spec_curation_curator_resources_requests"}
#### Description {id="_description_39"}

##### Type {id="_type_39"}
*   object

### .spec.curation.curator.tolerations[] {id="_spec_curation_curator_tolerations"}
#### Description {id="_description_40"}

##### Type {id="_type_40"}
*   array

| Property | Type | Description |
| --- | --- | --- |
| effect | string | **(optional)** Effect indicates the taint effect to match. Empty means match all taint effects. |
| key | string | **(optional)** Key is the taint key that the toleration applies to. Empty means match all taint keys. |
| operator | string | **(optional)** Operator represents a key&#39;s relationship to the value. |
| tolerationSeconds | int | **(optional)** TolerationSeconds represents the period of time the toleration (which must be |
| value | string | **(optional)** Value is the taint value the toleration matches to. |

### .spec.curation.curator.tolerations[].tolerationSeconds {id="_spec_curation_curator_tolerations_tolerationseconds"}
#### Description {id="_description_41"}

##### Type {id="_type_41"}
*   int

### .spec.forwarder {id="_spec_forwarder"}
#### Description {id="_description_42"}
ForwarderSpec contains global tuning parameters for specific forwarder implementations.
This field is not required for general use, it allows performance tuning by users
familiar with the underlying forwarder technology.
Currently supported: `fluentd`.

##### Type {id="_type_42"}
*   object

| Property | Type | Description |
| --- | --- | --- |
| fluentd | object |  |

### .spec.forwarder.fluentd {id="_spec_forwarder_fluentd"}
#### Description {id="_description_43"}
FluentdForwarderSpec represents the configuration for forwarders of type fluentd.

##### Type {id="_type_43"}
*   object

| Property | Type | Description |
| --- | --- | --- |
| buffer | object |  |
| inFile | object |  |

### .spec.forwarder.fluentd.buffer {id="_spec_forwarder_fluentd_buffer"}
#### Description {id="_description_44"}
FluentdBufferSpec represents a subset of fluentd buffer parameters to tune
the buffer configuration for all fluentd outputs. It supports a subset of
parameters to configure buffer and queue sizing, flush operations and retry
flushing.

For general parameters refer to:
https://docs.fluentd.org/configuration/buffer-section#buffering-parameters

For flush parameters refer to:
https://docs.fluentd.org/configuration/buffer-section#flushing-parameters

For retry parameters refer to:
https://docs.fluentd.org/configuration/buffer-section#retries-parameters

##### Type {id="_type_44"}
*   object

| Property | Type | Description |
| --- | --- | --- |
| chunkLimitSize | string | **(optional)** ChunkLimitSize represents the maximum size of each chunk. Events will be |
| flushInterval | string | **(optional)** FlushInterval represents the time duration to wait between two consecutive flush |
| flushMode | string | **(optional)** FlushMode represents the mode of the flushing thread to write chunks. The mode |
| flushThreadCount | int | **(optional)** FlushThreadCount reprents the number of threads used by the fluentd buffer |
| overflowAction | string | **(optional)** OverflowAction represents the action for the fluentd buffer plugin to |
| retryMaxInterval | string | **(optional)** RetryMaxInterval represents the maximum time interval for exponential backoff |
| retryTimeout | string | **(optional)** RetryTimeout represents the maximum time interval to attempt retries before giving up |
| retryType | string | **(optional)** RetryType represents the type of retrying flush operations. Flush operations can |
| retryWait | string | **(optional)** RetryWait represents the time duration between two consecutive retries to flush |
| totalLimitSize | string | **(optional)** TotalLimitSize represents the threshold of node space allowed per fluentd |

### .spec.forwarder.fluentd.inFile {id="_spec_forwarder_fluentd_infile"}
#### Description {id="_description_45"}
FluentdInFileSpec represents a subset of fluentd in-tail plugin parameters
to tune the configuration for all fluentd in-tail inputs.

For general parameters refer to:
https://docs.fluentd.org/input/tail#parameters

##### Type {id="_type_45"}
*   object

| Property | Type | Description |
| --- | --- | --- |
| readLinesLimit | int | **(optional)** ReadLinesLimit represents the number of lines to read with each I/O operation |

### .spec.logStore {id="_spec_logstore"}
#### Description {id="_description_46"}
The LogStoreSpec contains information about how logs are stored.

##### Type {id="_type_46"}
*   object

| Property | Type | Description |
| --- | --- | --- |
| elasticsearch | object | Specification of the Elasticsearch Log Store component |
| lokistack | object | LokiStack contains information about which LokiStack to use for log storage if Type is set to LogStoreTypeLokiStack. |
| retentionPolicy | object | **(optional)** Retention policy defines the maximum age for an index after which it should be deleted |
| type | string | The Type of Log Storage to configure. The operator currently supports either using ElasticSearch |

### .spec.logStore.elasticsearch {id="_spec_logstore_elasticsearch"}
#### Description {id="_description_47"}

##### Type {id="_type_47"}
*   object

| Property | Type | Description |
| --- | --- | --- |
| nodeCount | int | Number of nodes to deploy for Elasticsearch |
| nodeSelector | object | Define which Nodes the Pods are scheduled on. |
| proxy | object | Specification of the Elasticsearch Proxy component |
| redundancyPolicy | string | **(optional)** |
| resources | object | **(optional)** The resource requirements for Elasticsearch |
| storage | object | **(optional)** The storage specification for Elasticsearch data nodes |
| tolerations | array |  |

### .spec.logStore.elasticsearch.nodeSelector {id="_spec_logstore_elasticsearch_nodeselector"}
#### Description {id="_description_48"}

##### Type {id="_type_48"}
*   object

### .spec.logStore.elasticsearch.proxy {id="_spec_logstore_elasticsearch_proxy"}
#### Description {id="_description_49"}

##### Type {id="_type_49"}
*   object

| Property | Type | Description |
| --- | --- | --- |
| resources | object |  |

### .spec.logStore.elasticsearch.proxy.resources {id="_spec_logstore_elasticsearch_proxy_resources"}
#### Description {id="_description_50"}

##### Type {id="_type_50"}
*   object

| Property | Type | Description |
| --- | --- | --- |
| limits | object | **(optional)** Limits describes the maximum amount of compute resources allowed. |
| requests | object | **(optional)** Requests describes the minimum amount of compute resources required. |

### .spec.logStore.elasticsearch.proxy.resources.limits {id="_spec_logstore_elasticsearch_proxy_resources_limits"}
#### Description {id="_description_51"}

##### Type {id="_type_51"}
*   object

### .spec.logStore.elasticsearch.proxy.resources.requests {id="_spec_logstore_elasticsearch_proxy_resources_requests"}
#### Description {id="_description_52"}

##### Type {id="_type_52"}
*   object

### .spec.logStore.elasticsearch.resources {id="_spec_logstore_elasticsearch_resources"}
#### Description {id="_description_53"}

##### Type {id="_type_53"}
*   object

| Property | Type | Description |
| --- | --- | --- |
| limits | object | **(optional)** Limits describes the maximum amount of compute resources allowed. |
| requests | object | **(optional)** Requests describes the minimum amount of compute resources required. |

### .spec.logStore.elasticsearch.resources.limits {id="_spec_logstore_elasticsearch_resources_limits"}
#### Description {id="_description_54"}

##### Type {id="_type_54"}
*   object

### .spec.logStore.elasticsearch.resources.requests {id="_spec_logstore_elasticsearch_resources_requests"}
#### Description {id="_description_55"}

##### Type {id="_type_55"}
*   object

### .spec.logStore.elasticsearch.storage {id="_spec_logstore_elasticsearch_storage"}
#### Description {id="_description_56"}

##### Type {id="_type_56"}
*   object

| Property | Type | Description |
| --- | --- | --- |
| size | object | The max storage capacity for the node to provision. |
| storageClassName | string | **(optional)** The name of the storage class to use with creating the node&#39;s PVC. |

### .spec.logStore.elasticsearch.storage.size {id="_spec_logstore_elasticsearch_storage_size"}
#### Description {id="_description_57"}

##### Type {id="_type_57"}
*   object

| Property | Type | Description |
| --- | --- | --- |
| Format | string | Change Format at will. See the comment for Canonicalize for |
| d | object | d is the quantity in inf.Dec form if d.Dec != nil |
| i | int | i is the quantity in int64 scaled form, if d.Dec == nil |
| s | string | s is the generated value of this quantity to avoid recalculation |

### .spec.logStore.elasticsearch.storage.size.d {id="_spec_logstore_elasticsearch_storage_size_d"}
#### Description {id="_description_58"}

##### Type {id="_type_58"}
*   object

| Property | Type | Description |
| --- | --- | --- |
| Dec | object |  |

### .spec.logStore.elasticsearch.storage.size.d.Dec {id="_spec_logstore_elasticsearch_storage_size_d_dec"}
#### Description {id="_description_59"}

##### Type {id="_type_59"}
*   object

| Property | Type | Description |
| --- | --- | --- |
| scale | int |  |
| unscaled | object |  |

### .spec.logStore.elasticsearch.storage.size.d.Dec.unscaled {id="_spec_logstore_elasticsearch_storage_size_d_dec_unscaled"}
#### Description {id="_description_60"}

##### Type {id="_type_60"}
*   object

| Property | Type | Description |
| --- | --- | --- |
| abs | Word | sign |
| neg | bool |  |

### .spec.logStore.elasticsearch.storage.size.d.Dec.unscaled.abs {id="_spec_logstore_elasticsearch_storage_size_d_dec_unscaled_abs"}
#### Description {id="_description_61"}

##### Type {id="_type_61"}
*   Word

### .spec.logStore.elasticsearch.storage.size.i {id="_spec_logstore_elasticsearch_storage_size_i"}
#### Description {id="_description_62"}

##### Type {id="_type_62"}
*   int

| Property | Type | Description |
| --- | --- | --- |
| scale | int |  |
| value | int |  |

### .spec.logStore.elasticsearch.tolerations[] {id="_spec_logstore_elasticsearch_tolerations"}
#### Description {id="_description_63"}

##### Type {id="_type_63"}
*   array

| Property | Type | Description |
| --- | --- | --- |
| effect | string | **(optional)** Effect indicates the taint effect to match. Empty means match all taint effects. |
| key | string | **(optional)** Key is the taint key that the toleration applies to. Empty means match all taint keys. |
| operator | string | **(optional)** Operator represents a key&#39;s relationship to the value. |
| tolerationSeconds | int | **(optional)** TolerationSeconds represents the period of time the toleration (which must be |
| value | string | **(optional)** Value is the taint value the toleration matches to. |

### .spec.logStore.elasticsearch.tolerations[].tolerationSeconds {id="_spec_logstore_elasticsearch_tolerations_tolerationseconds"}
#### Description {id="_description_64"}

##### Type {id="_type_64"}
*   int

### .spec.logStore.lokistack {id="_spec_logstore_lokistack"}
#### Description {id="_description_65"}
LokiStackStoreSpec is used to set up cluster-logging to use a LokiStack as logging storage.
It points to an existing LokiStack in the same namespace.

##### Type {id="_type_65"}
*   object

| Property | Type | Description |
| --- | --- | --- |
| name | string | Name of the LokiStack resource. |

### .spec.logStore.retentionPolicy {id="_spec_logstore_retentionpolicy"}
#### Description {id="_description_66"}

##### Type {id="_type_66"}
*   object

<table>
<thead>
<tr>
  <th>Property</th>
  <th>Type</th>
  <th>Description</th>
</tr>
</thead>
<tbody>
<tr>
  <td>application</td>
  <td>object</td>
  <td></td>
</tr>
<tr>
  <td>audit</td>
  <td>object</td>
  <td></td>
</tr>
<tr>
  <td>infra</td>
  <td>object</td>
  <td></td>
</tr>
</tbody>
</table>

### .spec.logStore.retentionPolicy.application {id="_spec_logstore_retentionpolicy_application"}
#### Description {id="_description_67"}

##### Type {id="_type_67"}
*   object

| Property | Type | Description |
| --- | --- | --- |
| diskThresholdPercent | int | **(optional)** The threshold percentage of ES disk usage that when reached, old indices should be deleted (e.g. 75) |
| maxAge | string | **(optional)** |
| namespaceSpec | array | **(optional)** The per namespace specification to delete documents older than a given minimum age |
| pruneNamespacesInterval | string | **(optional)** How often to run a new prune-namespaces job |

### .spec.logStore.retentionPolicy.application.namespaceSpec[] {id="_spec_logstore_retentionpolicy_application_namespacespec"}
#### Description {id="_description_68"}

##### Type {id="_type_68"}
*   array

| Property | Type | Description |
| --- | --- | --- |
| minAge | string | **(optional)** Delete the records matching the namespaces which are older than this MinAge (e.g. 1d) |
| namespace | string | Target Namespace to delete logs older than MinAge (defaults to 7d) |

### .spec.logStore.retentionPolicy.audit {id="_spec_logstore_retentionpolicy_audit"}
#### Description {id="_description_69"}

##### Type {id="_type_69"}
*   object

| Property | Type | Description |
| --- | --- | --- |
| diskThresholdPercent | int | **(optional)** The threshold percentage of ES disk usage that when reached, old indices should be deleted (e.g. 75) |
| maxAge | string | **(optional)** |
| namespaceSpec | array | **(optional)** The per namespace specification to delete documents older than a given minimum age |
| pruneNamespacesInterval | string | **(optional)** How often to run a new prune-namespaces job |

### .spec.logStore.retentionPolicy.audit.namespaceSpec[] {id="_spec_logstore_retentionpolicy_audit_namespacespec"}
#### Description {id="_description_70"}

##### Type {id="_type_70"}
*   array

| Property | Type | Description |
| --- | --- | --- |
| minAge | string | **(optional)** Delete the records matching the namespaces which are older than this MinAge (e.g. 1d) |
| namespace | string | Target Namespace to delete logs older than MinAge (defaults to 7d) |

### .spec.logStore.retentionPolicy.infra {id="_spec_logstore_retentionpolicy_infra"}
#### Description {id="_description_71"}

##### Type {id="_type_71"}
*   object

| Property | Type | Description |
| --- | --- | --- |
| diskThresholdPercent | int | **(optional)** The threshold percentage of ES disk usage that when reached, old indices should be deleted (e.g. 75) |
| maxAge | string | **(optional)** |
| namespaceSpec | array | **(optional)** The per namespace specification to delete documents older than a given minimum age |
| pruneNamespacesInterval | string | **(optional)** How often to run a new prune-namespaces job |

### .spec.logStore.retentionPolicy.infra.namespaceSpec[] {id="_spec_logstore_retentionpolicy_infra_namespacespec"}
#### Description {id="_description_72"}

##### Type {id="_type_72"}
*   array

| Property | Type | Description |
| --- | --- | --- |
| minAge | string | **(optional)** Delete the records matching the namespaces which are older than this MinAge (e.g. 1d) |
| namespace | string | Target Namespace to delete logs older than MinAge (defaults to 7d) |

### .spec.visualization {id="_spec_visualization"}
#### Description {id="_description_73"}
This is the struct that will contain information pertinent to Log visualization (Kibana)

##### Type {id="_type_73"}
*   object

<table>
<thead>
<tr>
  <th>Property</th>
  <th>Type</th>
  <th>Description</th>
</tr>
</thead>
<tbody>
<tr>
  <td>kibana</td>
  <td>object</td>
  <td>Specification of the Kibana Visualization component</td>
</tr>
<tr>
  <td>type</td>
  <td>string</td>
  <td>The type of Visualization to configure</td>
</tr>
</tbody>
</table>

### .spec.visualization.kibana {id="_spec_visualization_kibana"}
#### Description {id="_description_74"}

##### Type {id="_type_74"}
*   object

| Property | Type | Description |
| --- | --- | --- |
| nodeSelector | object | Define which Nodes the Pods are scheduled on. |
| proxy | object | Specification of the Kibana Proxy component |
| replicas | int | Number of instances to deploy for a Kibana deployment |
| resources | object | **(optional)** The resource requirements for Kibana |
| tolerations | array |  |

### .spec.visualization.kibana.nodeSelector {id="_spec_visualization_kibana_nodeselector"}
#### Description {id="_description_75"}

##### Type {id="_type_75"}
*   object

### .spec.visualization.kibana.proxy {id="_spec_visualization_kibana_proxy"}
#### Description {id="_description_76"}

##### Type {id="_type_76"}
*   object

| Property | Type | Description |
| --- | --- | --- |
| resources | object |  |

### .spec.visualization.kibana.proxy.resources {id="_spec_visualization_kibana_proxy_resources"}
#### Description {id="_description_77"}

##### Type {id="_type_77"}
*   object

| Property | Type | Description |
| --- | --- | --- |
| limits | object | **(optional)** Limits describes the maximum amount of compute resources allowed. |
| requests | object | **(optional)** Requests describes the minimum amount of compute resources required. |

### .spec.visualization.kibana.proxy.resources.limits {id="_spec_visualization_kibana_proxy_resources_limits"}
#### Description {id="_description_78"}

##### Type {id="_type_78"}
*   object

### .spec.visualization.kibana.proxy.resources.requests {id="_spec_visualization_kibana_proxy_resources_requests"}
#### Description {id="_description_79"}

##### Type {id="_type_79"}
*   object

### .spec.visualization.kibana.replicas {id="_spec_visualization_kibana_replicas"}
#### Description {id="_description_80"}

##### Type {id="_type_80"}
*   int

### .spec.visualization.kibana.resources {id="_spec_visualization_kibana_resources"}
#### Description {id="_description_81"}

##### Type {id="_type_81"}
*   object

| Property | Type | Description |
| --- | --- | --- |
| limits | object | **(optional)** Limits describes the maximum amount of compute resources allowed. |
| requests | object | **(optional)** Requests describes the minimum amount of compute resources required. |

### .spec.visualization.kibana.resources.limits {id="_spec_visualization_kibana_resources_limits"}
#### Description {id="_description_82"}

##### Type {id="_type_82"}
*   object

### .spec.visualization.kibana.resources.requests {id="_spec_visualization_kibana_resources_requests"}
#### Description {id="_description_83"}

##### Type {id="_type_83"}
*   object

### .spec.visualization.kibana.tolerations[] {id="_spec_visualization_kibana_tolerations"}
#### Description {id="_description_84"}

##### Type {id="_type_84"}
*   array

| Property | Type | Description |
| --- | --- | --- |
| effect | string | **(optional)** Effect indicates the taint effect to match. Empty means match all taint effects. |
| key | string | **(optional)** Key is the taint key that the toleration applies to. Empty means match all taint keys. |
| operator | string | **(optional)** Operator represents a key&#39;s relationship to the value. |
| tolerationSeconds | int | **(optional)** TolerationSeconds represents the period of time the toleration (which must be |
| value | string | **(optional)** Value is the taint value the toleration matches to. |

### .spec.visualization.kibana.tolerations[].tolerationSeconds {id="_spec_visualization_kibana_tolerations_tolerationseconds"}
#### Description {id="_description_85"}

##### Type {id="_type_85"}
*   int

### .status {id="_status_2"}
#### Description {id="_description_86"}
ClusterLoggingStatus defines the observed state of ClusterLogging

##### Type {id="_type_86"}
*   object

| Property | Type | Description |
| --- | --- | --- |
| collection | object | **(optional)** |
| conditions | object | **(optional)** |
| curation | object | **(optional)** |
| logStore | object | **(optional)** |
| visualization | object | **(optional)** |

### .status.collection {id="_status_collection"}
#### Description {id="_description_87"}

##### Type {id="_type_87"}
*   object

| Property | Type | Description |
| --- | --- | --- |
| logs | object | **(optional)** |

### .status.collection.logs {id="_status_collection_logs"}
#### Description {id="_description_88"}

##### Type {id="_type_88"}
*   object

| Property | Type | Description |
| --- | --- | --- |
| fluentdStatus | object | **(optional)** |

### .status.collection.logs.fluentdStatus {id="_status_collection_logs_fluentdstatus"}
#### Description {id="_description_89"}

##### Type {id="_type_89"}
*   object

| Property | Type | Description |
| --- | --- | --- |
| clusterCondition | object | **(optional)** |
| daemonSet | string | **(optional)** |
| nodes | object | **(optional)** |
| pods | string | **(optional)** |

### .status.collection.logs.fluentdStatus.clusterCondition {id="_status_collection_logs_fluentdstatus_clustercondition"}
#### Description {id="_description_90"}
`operator-sdk generate crds` does not allow map-of-slice, must use a named type.

##### Type {id="_type_90"}
*   object

### .status.collection.logs.fluentdStatus.nodes {id="_status_collection_logs_fluentdstatus_nodes"}
#### Description {id="_description_91"}

##### Type {id="_type_91"}
*   object

### .status.conditions {id="_status_conditions_2"}
#### Description {id="_description_92"}

##### Type {id="_type_92"}
*   object

### .status.curation {id="_status_curation"}
#### Description {id="_description_93"}

##### Type {id="_type_93"}
*   object

| Property | Type | Description |
| --- | --- | --- |
| curatorStatus | array | **(optional)** |

### .status.curation.curatorStatus[] {id="_status_curation_curatorstatus"}
#### Description {id="_description_94"}

##### Type {id="_type_94"}
*   array

| Property | Type | Description |
| --- | --- | --- |
| clusterCondition | object | **(optional)** |
| cronJobs | string | **(optional)** |
| schedules | string | **(optional)** |
| suspended | bool | **(optional)** |

### .status.curation.curatorStatus[].clusterCondition {id="_status_curation_curatorstatus_clustercondition"}
#### Description {id="_description_95"}
`operator-sdk generate crds` does not allow map-of-slice, must use a named type.

##### Type {id="_type_95"}
*   object

### .status.logStore {id="_status_logstore"}
#### Description {id="_description_96"}

##### Type {id="_type_96"}
*   object

| Property | Type | Description |
| --- | --- | --- |
| elasticsearchStatus | array | **(optional)** |

### .status.logStore.elasticsearchStatus[] {id="_status_logstore_elasticsearchstatus"}
#### Description {id="_description_97"}

##### Type {id="_type_97"}
*   array

| Property | Type | Description |
| --- | --- | --- |
| cluster | object | **(optional)** |
| clusterConditions | object | **(optional)** |
| clusterHealth | string | **(optional)** |
| clusterName | string | **(optional)** |
| deployments | array | **(optional)** |
| nodeConditions | object | **(optional)** |
| nodeCount | int | **(optional)** |
| pods | object | **(optional)** |
| replicaSets | array | **(optional)** |
| shardAllocationEnabled | string | **(optional)** |
| statefulSets | array | **(optional)** |

### .status.logStore.elasticsearchStatus[].cluster {id="_status_logstore_elasticsearchstatus_cluster"}
#### Description {id="_description_98"}

##### Type {id="_type_98"}
*   object

| Property | Type | Description |
| --- | --- | --- |
| activePrimaryShards | int | The number of Active Primary Shards for the Elasticsearch Cluster |
| activeShards | int | The number of Active Shards for the Elasticsearch Cluster |
| initializingShards | int | The number of Initializing Shards for the Elasticsearch Cluster |
| numDataNodes | int | The number of Data Nodes for the Elasticsearch Cluster |
| numNodes | int | The number of Nodes for the Elasticsearch Cluster |
| pendingTasks | int |  |
| relocatingShards | int | The number of Relocating Shards for the Elasticsearch Cluster |
| status | string | The current Status of the Elasticsearch Cluster |
| unassignedShards | int | The number of Unassigned Shards for the Elasticsearch Cluster |

### .status.logStore.elasticsearchStatus[].clusterConditions {id="_status_logstore_elasticsearchstatus_clusterconditions"}
#### Description {id="_description_99"}

##### Type {id="_type_99"}
*   object

### .status.logStore.elasticsearchStatus[].deployments[] {id="_status_logstore_elasticsearchstatus_deployments"}
#### Description {id="_description_100"}

##### Type {id="_type_100"}
*   array

### .status.logStore.elasticsearchStatus[].nodeConditions {id="_status_logstore_elasticsearchstatus_nodeconditions"}
#### Description {id="_description_101"}

##### Type {id="_type_101"}
*   object

### .status.logStore.elasticsearchStatus[].pods {id="_status_logstore_elasticsearchstatus_pods"}
#### Description {id="_description_102"}

##### Type {id="_type_102"}
*   object

### .status.logStore.elasticsearchStatus[].replicaSets[] {id="_status_logstore_elasticsearchstatus_replicasets"}
#### Description {id="_description_103"}

##### Type {id="_type_103"}
*   array

### .status.logStore.elasticsearchStatus[].statefulSets[] {id="_status_logstore_elasticsearchstatus_statefulsets"}
#### Description {id="_description_104"}

##### Type {id="_type_104"}
*   array

### .status.visualization {id="_status_visualization"}
#### Description {id="_description_105"}

##### Type {id="_type_105"}
*   object

| Property | Type | Description |
| --- | --- | --- |
| kibanaStatus | array | **(optional)** |

### .status.visualization.kibanaStatus[] {id="_status_visualization_kibanastatus"}
#### Description {id="_description_106"}

##### Type {id="_type_106"}
*   array

| Property | Type | Description |
| --- | --- | --- |
| clusterCondition | object | **(optional)** |
| deployment | string | **(optional)** |
| pods | string | **(optional)** The status for each of the Kibana pods for the Visualization component |
| replicaSets | array | **(optional)** |
| replicas | int | **(optional)** |

### .status.visualization.kibanaStatus[].clusterCondition {id="_status_visualization_kibanastatus_clustercondition"}
#### Description {id="_description_107"}

##### Type {id="_type_107"}
*   object

### .status.visualization.kibanaStatus[].replicaSets[] {id="_status_visualization_kibanastatus_replicasets"}
#### Description {id="_description_108"}

##### Type {id="_type_108"}
*   array