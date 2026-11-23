{%- set _mod_docs_content_type = "REFERENCE" %}
# deploymentConfig {id="eso-deployment-config_{{ context }}"}

The `deploymentConfig` field defines configuration overrides for a Kubernetes Deployment resource. {._abstract}

| Field | Type | Description | Default | Validation |
| --- | --- | --- | --- | --- |
| `revisionHistoryLimit` | _integer_ | `revisionHistoryLimit` specifies the number of old `ReplicaSets` to retain for rollback purposes. This allows rolling back to previous deployment versions using the command `oc rollout undo`. Must be at least 1 to ensure rollback capability. | 10 | The maximum value is 50.<br>The minimum value is 1. |
| `replicas` | _integer_ | `replicas` specifies the desired number of pod replicas for the deployment of this component. The Operator always enables leader election for the `ExternalSecretsCoreController` and `CertController` components, so only one replica process changes at a time.<br> Leader election stays enabled even when `replicas` is 1 because rolling updates can briefly run two pods. The `Webhook` and `BitwardenSDKServer` components do not use leader election, regardless of the replica count. | 1 | The maximum value is 10.<br>The minimum value is 1.<br>Optional |