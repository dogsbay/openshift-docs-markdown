{%- set _mod_docs_content_type = "PROCEDURE" %}
# Configure replicas for external-secrets components {id="external-secrets-operator-configure-replicas_{{ context }}"}

Run more than one pod of an `external-secrets` component in the {{ external_secrets_operator_short }} by setting the `replicas` field in the `ExternalSecretsConfig` custom resource (CR). {._abstract}

**Prerequisites**

*   You have access to the cluster with `cluster-admin` privileges.
*   You have installed the {{ oc_first }}.
*   You have created the `ExternalSecretsConfig` CR.

**Procedure**

1.  Edit the `ExternalSecretsConfig` CR by running the following command:
    ```terminal
    $ oc edit externalsecretsconfigs.operator.openshift.io cluster
    ```
1.  Add the `componentConfigs` field under `spec.controllerConfig` as follows:
    ```yaml
    apiVersion: operator.openshift.io/v1alpha1
    kind: ExternalSecretsConfig
    metadata:
      name: cluster
    spec:
      controllerConfig:
        componentConfigs:
          - componentName: ExternalSecretsCoreController
            deploymentConfigs:
              replicas: 2
          - componentName: Webhook
            deploymentConfigs:
              replicas: 2
    ```

    where:

    `spec.controllerConfig.componentConfigs.componentName.deploymentConfigs.replicas`
    :   Specifies the desired number of pod replicas for the component deployment. The value must be at least 1. The maximum value is 10. If you do not specify a value, the default is 1.

1.  Save the file.

**Verification**

1.  Verify that the deployment uses the `replicas` value by running the following command:
    ```terminal
    $ oc get deployment external-secrets -n external-secrets -o jsonpath='{.spec.replicas}'
    ```

    The output displays the `replicas` value you configured.
1.  Verify that the `ExternalSecretsCoreController` component uses leader election by running the following command:
    ```terminal
    $ oc get deployment external-secrets -n external-secrets -o jsonpath='{.spec.template.spec.containers[?(@.name=="external-secrets")].args}'
    ```

    The output includes `--enable-leader-election=true`.
1.  Optional: Verify that a replica holds a leader election lease in the operand namespace by running the following command:
    ```terminal
    $ oc get lease -n external-secrets
    ```

    The output lists a lease with a non-empty holder identity for the active leader.
1.  Optional: If the cluster runs the `CertController` component, verify that the component uses leader election by running the following command:
    ```terminal
    $ oc get deployment external-secrets-cert-controller -n external-secrets -o jsonpath='{.spec.template.spec.containers[?(@.name=="cert-controller")].args}'
    ```

    The output includes `--enable-leader-election=true`.