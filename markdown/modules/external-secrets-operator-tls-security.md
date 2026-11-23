{%- set _mod_docs_content_type = "CONCEPT" %}
# Transport Layer Security profile support {id="external-secrets-operator-tls-security_{{ context }}"}

Control secure connections for the {{ external_secrets_operator }} through the cluster Transport Layer Security (TLS) profile. The profile determines the minimum TLS version and cipher suites for the Operator and its operands. {._abstract}

The cluster defines the profile in the `apiserver.config.openshift.io/cluster` `APIServer` custom resource (CR). When the profile is in effect, the {{ external_secrets_operator_short }} applies it to the following components:

*   The secure serving endpoints of the {{ external_secrets_operator_short }} for metrics and the webhook.
*   The `external-secrets`, `external-secrets-webhook`, and `external-secrets-cert-controller` operand `Deployment` objects.
*   The `bitwarden-sdk-server` operand `Deployment`, when you enable it.

The {{ external_secrets_operator_short }} injects the following operand container arguments, derived from the cluster TLS security profile:

*   `--tls-min-version=<version>`
*   `--tls-ciphers=<cipher_list>`

When the minimum TLS version is 1.3, such as with the `Modern` profile, the {{ external_secrets_operator_short }} omits the `--tls-ciphers` argument.

## Transport Layer Security adherence {id="external-secrets-operator-tls-adherence_{{ context }}"}

To apply the cluster TLS security profile to the {{ external_secrets_operator_short }}, set the `spec.tlsAdherence` field to `StrictAllComponents` in the `APIServer` CR. This setting requires cluster-wide adherence.

If you leave the `spec.tlsAdherence` field unset or select `LegacyAdheringComponentsOnly`, the {{ external_secrets_operator_short }} and the operands retain their default TLS settings.

When the TLS security profile or the adherence policy changes, the {{ external_secrets_operator_short }} restarts. The restart reloads the new settings and reconciles operand `Deployment` objects.