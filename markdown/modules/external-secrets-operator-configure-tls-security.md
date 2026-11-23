{%- set _mod_docs_content_type = "PROCEDURE" %}
# Configure the Transport Layer Security profile {id="external-secrets-operator-configure-tls-security_{{ context }}"}

Align secure connections with your cluster policy by configuring the Transport Layer Security (TLS) profile for the {{ external_secrets_operator }}. Enable `StrictAllComponents` adherence in the `APIServer` custom resource (CR). {._abstract}

**Prerequisites**

*   You have access to the cluster with `cluster-admin` privileges.
*   You have installed the {{ oc_first }}.
*   You have installed `jq`.
*   You have installed the {{ external_secrets_operator }}.
*   You have created an `ExternalSecretsConfig` CR and confirmed that the `external-secrets` operand `Deployment` is available.

**Procedure**

1.  Edit the cluster `APIServer` CR by running the following command:
    ```terminal
    $ oc edit apiserver cluster
    ```
1.  Set the `spec.tlsSecurityProfile` field to the profile you require.

    The profile can be `Old`, `Intermediate`, `Modern`, or `Custom`. If you omit this field, the platform default is `Intermediate`.
1.  Set the `spec.tlsAdherence` field to `StrictAllComponents` to apply the cluster TLS security profile to the {{ external_secrets_operator_short }} and the operands. The following example shows the resulting configuration with the `Intermediate` profile and cluster-wide adherence:
    ```yaml
    apiVersion: config.openshift.io/v1
    kind: APIServer
    metadata:
      name: cluster
    spec:
      tlsSecurityProfile:
        type: Intermediate
        intermediate: {}
      tlsAdherence: StrictAllComponents
    ```

    where:

    `spec.tlsAdherence`
    :   If you omit this field or select `LegacyAdheringComponentsOnly`, the {{ external_secrets_operator_short }} and the operands use the default TLS settings.
    Explicit operand argument overrides take precedence over TLS arguments derived from the cluster profile.

1.  Save your changes.

**Verification**

1.  Verify the TLS security profile on the `APIServer` CR by running the following command:
    ```terminal
    $ oc get apiserver cluster -o jsonpath='{.spec.tlsSecurityProfile}' | jq .
    ```
    ```json title="Example output"
    {
      "intermediate": {},
      "type": "Intermediate"
    }
    ```
1.  Verify that the {{ external_secrets_operator_short }} pod logged that the cluster TLS profile is in use by running the following command:
    ```terminal
    $ oc logs -n external-secrets-operator deploy/external-secrets-operator-controller-manager -c manager | grep -i 'cluster TLS'
    ```
    ```terminal title="Example output"
    I1116 14:38:46.710262       1 main.go:315] "cluster TLS profile will be used for both operator and operands" logger="setup" profileType="Intermediate"
    ```
1.  Verify that the `external-secrets` operand `Deployment` includes the TLS arguments by running the following command:
    ```terminal
    $ oc get deployment external-secrets -n external-secrets -o jsonpath='{.spec.template.spec.containers[?(@.name=="external-secrets")].args}' | jq .
    ```
    ```json title="Example output"
    [
      "--concurrent=1",
      "--metrics-addr=:8080",
      "--loglevel=warn",
      "--zap-time-encoding=epoch",
      "--enable-leader-election=true",
      "--enable-push-secret-reconciler=true",
      "--enable-cluster-store-reconciler=true",
      "--enable-cluster-external-secret-reconciler=true",
      "--tls-min-version=1.2",
      "--tls-ciphers=TLS_AES_128_GCM_SHA256,TLS_AES_256_GCM_SHA384,TLS_CHACHA20_POLY1305_SHA256,TLS_ECDHE_ECDSA_WITH_AES_128_GCM_SHA256,TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256,TLS_ECDHE_ECDSA_WITH_AES_256_GCM_SHA384,TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384,TLS_ECDHE_ECDSA_WITH_CHACHA20_POLY1305_SHA256,TLS_ECDHE_RSA_WITH_CHACHA20_POLY1305_SHA256"
    ]
    ```
1.  Optional: Check the webhook `Deployment` by running the following command:
    ```terminal
    $ oc get deployment external-secrets-webhook -n external-secrets -o jsonpath='{.spec.template.spec.containers[?(@.name=="webhook")].args}' | jq .
    ```
    ```json title="Example output"
    [
      "webhook",
      "--dns-name=external-secrets-webhook.external-secrets.svc",
      "--port=10250",
      "--cert-dir=/tmp/certs",
      "--check-interval=5m0s",
      "--metrics-addr=:8080",
      "--healthz-addr=:8081",
      "--loglevel=warn",
      "--zap-time-encoding=epoch",
      "--tls-min-version=1.2",
      "--tls-ciphers=TLS_AES_128_GCM_SHA256,TLS_AES_256_GCM_SHA384,TLS_CHACHA20_POLY1305_SHA256,TLS_ECDHE_ECDSA_WITH_AES_128_GCM_SHA256,TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256,TLS_ECDHE_ECDSA_WITH_AES_256_GCM_SHA384,TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384,TLS_ECDHE_ECDSA_WITH_CHACHA20_POLY1305_SHA256,TLS_ECDHE_RSA_WITH_CHACHA20_POLY1305_SHA256"
    ]
    ```