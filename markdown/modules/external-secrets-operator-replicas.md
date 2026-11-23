{%- set _mod_docs_content_type = "CONCEPT" %}
# Replicas for external-secrets components {id="external-secrets-operator-replicas_{{ context }}"}

Set the `replicas` field to run more than one pod for each `external-secrets` component in the {{ external_secrets_operator }}. Multiple replicas keep the component available if a pod fails. {._abstract}

The following components support replica settings:

**Components that support replica settings**

| Component name | Description |
| --- | --- |
| `ExternalSecretsCoreController` | Main `external-secrets` controller |
| `Webhook` | `external-secrets` webhook server |
| `CertController` | Certificate controller for webhook Transport Layer Security (TLS) certificates |
| `BitwardenSDKServer` | Bitwarden SDK server plugin |

You can add one configuration entry for each component, for a maximum of four entries.

## Leader election {id="external-secrets-operator-leader-election_{{ context }}"}

Leader election ensures that only one replica of a controller processes changes at a time, even when several replicas are running.

*   For the `ExternalSecretsCoreController` and `CertController` components, the {{ external_secrets_operator }} always sets `--enable-leader-election=true` in the container arguments. Leader election stays enabled even when you set `replicas` to 1. During rolling updates, two pods can briefly run, and only one replica processes changes.
*   For `Webhook` and `BitwardenSDKServer`, neither component uses leader election, regardless of the `replicas` count.