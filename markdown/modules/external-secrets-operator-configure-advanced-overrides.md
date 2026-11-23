{%- set _mod_docs_content_type = "PROCEDURE" %}
# Override scheduling, arguments, and resources for external-secrets components {id="external-secrets-operator-configure-advanced-overrides_{{ context }}"}

Customize an `external-secrets` component deployment to meet your scheduling and resource requirements or to change its container arguments. Set the `advancedOverrides` field for the relevant component in the `componentConfigs` list of the `ExternalSecretsConfig` custom resource (CR). {._abstract}

**Prerequisites**

*   You have access to the cluster as a user with the `cluster-admin` role.
*   You have installed the {{ oc_first }}.
*   You have installed `jq`.
*   You have created the `ExternalSecretsConfig` CR.

**Procedure**

1.  Edit the `ExternalSecretsConfig` CR by running the following command:
    ```terminal
    $ oc edit externalsecretsconfigs.operator.openshift.io cluster
    ```
1.  Add the `componentConfigs` field under the `spec.controllerConfig`. Include only the overrides that you need, as in the following example:
    ```yaml
    apiVersion: operator.openshift.io/v1alpha1
    kind: ExternalSecretsConfig
    metadata:
      name: cluster
    spec:
      controllerConfig:
        componentConfigs:
          - componentName: ExternalSecretsCoreController
            advancedOverrides:
              spec:
                template:
                  spec:
                    affinity:
                      podAntiAffinity:
                        preferredDuringSchedulingIgnoredDuringExecution:
                          - weight: 100
                            podAffinityTerm:
                              topologyKey: kubernetes.io/hostname
                              labelSelector:
                                matchLabels:
                                  app: external-secrets
                    topologySpreadConstraints:
                      - maxSkew: 1
                        topologyKey: topology.kubernetes.io/zone
                        whenUnsatisfiable: ScheduleAnyway
                    containers:
                      - name: external-secrets
                        args:
                          - --concurrent=20
                          - --client-burst=200
                          - --client-qps=100
                        resources:
                          requests:
                            cpu: 200m
                            memory: 256Mi
                          limits:
                            cpu: "1"
                            memory: 512Mi
    ```

    where:

    `spec.controllerConfig.componentConfigs.componentName`
    :   Specifies the component to override, such as `ExternalSecretsCoreController`, `Webhook`, `CertController`, or `BitwardenSDKServer`.


`spec.controllerConfig.componentConfigs.advancedOverrides`
:   Specifies the changes to apply to the `Deployment` of the component. Include only the allowed `Deployment` field paths. You can omit `containers[].name`. If you set `containers[].name`, the name must match the component container name.

1.  Save the file.

**Verification**

1.  Verify that the `ExternalSecretsConfig` CR is ready by running the following command:
    ```terminal
    $ oc get externalsecretsconfigs.operator.openshift.io cluster -o jsonpath='{.status.conditions[?(@.type=="Ready")].status}'
    ```

    The output is `True`.
1.  Verify that the `Deployment` uses the `affinity` override by running the following command:
    ```terminal
    $ oc get deployment external-secrets -n external-secrets -o jsonpath='{.spec.template.spec.affinity}' | jq .
    ```
    ```json title="Example output"
    {
      "podAntiAffinity": {
        "preferredDuringSchedulingIgnoredDuringExecution": [
          {
            "podAffinityTerm": {
              "labelSelector": {
                "matchLabels": {
                  "app": "external-secrets"
                }
              },
              "topologyKey": "kubernetes.io/hostname"
            },
            "weight": 100
          }
        ]
      }
    }
    ```
1.  Verify that the `Deployment` uses the `topologySpreadConstraints` override by running the following command:
    ```terminal
    $ oc get deployment external-secrets -n external-secrets -o jsonpath='{.spec.template.spec.topologySpreadConstraints}' | jq .
    ```
    ```json title="Example output"
    [
      {
        "maxSkew": 1,
        "topologyKey": "topology.kubernetes.io/zone",
        "whenUnsatisfiable": "ScheduleAnyway"
      }
    ]
    ```
1.  Verify that the `Deployment` uses the container `resources` override by running the following command:
    ```terminal
    $ oc get deployment external-secrets -n external-secrets -o jsonpath='{.spec.template.spec.containers[?(@.name=="external-secrets")].resources}' | jq .
    ```
    ```json title="Example output"
    {
      "limits": {
        "cpu": "1",
        "memory": "512Mi"
      },
      "requests": {
        "cpu": "200m",
        "memory": "256Mi"
      }
    }
    ```
1.  Verify that the {{ external_secrets_operator_short }} merges the `args` overrides with the default flags by running the following command:
    ```terminal
    $ oc get deployment external-secrets -n external-secrets -o jsonpath='{.spec.template.spec.containers[?(@.name=="external-secrets")].args}' | jq .
    ```
    ```json title="Example output"
    [
      "--concurrent=20",
      "--metrics-addr=:8080",
      "--loglevel=warn",
      "--zap-time-encoding=epoch",
      "--enable-leader-election=true",
      "--enable-push-secret-reconciler=true",
      "--enable-cluster-store-reconciler=true",
      "--enable-cluster-external-secret-reconciler=true",
      "--client-burst=200",
      "--client-qps=100"
    ]
    ```