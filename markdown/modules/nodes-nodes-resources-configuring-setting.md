{%- set _mod_docs_content_type = "PROCEDURE" %}
# Manually allocating resources for nodes {id="nodes-nodes-resources-configuring-setting_{{ context }}"}

As an administrator, you can manually set `system-reserved` CPU and memory resources for your nodes. Setting these values ensures that your cluster is running efficiently and prevents node failure due to resource starvation of system components. {._abstract}

By default, {{ product_title }} uses a script on each worker node to automatically determine the optimal `system-reserved` CPU and memory resources for nodes associated with a specific machine config pool and update the nodes with those values. The script runs on node start up.


:::important

If you updated your cluster from a version earlier than 4.21, automatic allocation of system resources is disabled by default. 

*   To enable the feature for worker nodes, delete the `50-worker-auto-sizing-disabled` machine config. 
*   To enable the feature for control plane nodes, create a `KubeletConfig` custom resource (CR) to set the `spec.autoSizingReserved` parameter to `true`. Enabling the feature for control plane nodes might cause resource starvation on those nodes. For information on using `KubeletConfig` CRs, see "Configuring MCO-related custom resources".

:::


However, you can manually set these values by using a `KubeletConfig` custom resource (CR) that includes a set of `<resource_type>=<resource_quantity>` pairs (for example, `cpu=200m,memory=512Mi`). You must use the `spec.autoSizingReserved: false` parameter in the `KubeletConfig` CR to override the default {{ product_title }} behavior of automatically setting the `systemReserved` values.

For `memory` and `ephemeral-storage`, you specify the resource quantity in units of bytes, such as `200Ki`, `50Mi`, or `5Gi`. By default, the `system-reserved` CPU is `500m` and `system-reserved` memory is `1Gi`. For the `cpu` type, you specify the resource quantity in units of cores, such as `200m`, `0.5`, or `1`. Note that 1000 millicores is equal to 1CPU/vCPU.


:::important

*   For details on the recommended `system-reserved` values, refer to the [recommended system-reserved values](https://access.redhat.com/solutions/5843241).
*   To manually set resource values, you must use a kubelet configuration. You cannot use a machine config.

:::


**Prerequisites**

*   Obtain the label associated with the static `MachineConfigPool` CRD for the type of node you want to configure by entering the following command:

**Procedure**

1.  Create a custom resource (CR) for your configuration change.
    ```yaml title="Sample configuration for a resource allocation CR"
    apiVersion: machineconfiguration.openshift.io/v1
    kind: KubeletConfig
    metadata:
      name: set-allocatable
    spec:
      autoSizingReserved: false
      machineConfigPoolSelector:
        matchLabels:
          pools.operator.machineconfiguration.openshift.io/worker: ""
      kubeletConfig:
        systemReserved:
          cpu: 1000m
          memory: 4Gi
          ephemeral-storage: 50Mi
    #...
    ```

    `metadata.name`
    :   Specifies a name for the CR.

    `spec.autoSizingReserved`
    :   Specify `false` to override the default {{ product_title }} behavior of automatically setting the `systemReserved` values.

    `spec.machineConfigPoolSelector.matchLabels`
    :   Specifies a label from the machine config pool.

    `spec.kubeletConfig.systemReserved`
    :   Specifies the resources to reserve for the node components and system components.
1.  Run the following command to create the CR:
    ```terminal
    $ oc create -f <file_name>.yaml
    ```

**Verification**

1.  Log in to a node you configured by entering the following command:
    ```terminal
    $ oc debug node/<node_name>
    ```
1.  Set `/host` as the root directory within the debug shell:
    ```terminal
    # chroot /host
    ```
1.  View the `/etc/node-sizing.env` file:
    ```terminal title="Example output"
    SYSTEM_RESERVED_MEMORY=4Gi
    SYSTEM_RESERVED_CPU=1000m
    SYSTEM_RESERVED_ES=50Mi
    ```

    The kubelet uses the `system-reserved` values in the `/etc/node-sizing.env` file.