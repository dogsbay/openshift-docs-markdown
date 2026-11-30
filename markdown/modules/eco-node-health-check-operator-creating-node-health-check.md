{%- set _mod_docs_content_type = "PROCEDURE" %}
# Creating a node health check {id="eco-node-health-check-operator-creating-node-health-check_{{ context }}"}

Using the web console, you can create a node health check to identify unhealthy nodes and specify the remediation type and strategy to fix them. {._abstract}

**Procedure**

1.  From the **Administrator** perspective of the {{ product_title }} web console, click **Compute** -> **NodeHealthChecks** -> **CreateNodeHealthCheck**.
1.  Specify whether to configure the node health check using the **Form view**  or the **YAML view**.
1.  Enter a **Name** for the node health check. The name must consist of lower case, alphanumeric characters, '-' or '.', and must start and end with an alphanumeric character.
1.  Specify the **Remediator** type, and **Self node remediation** or **Other**. The Self node remediation option is part of the Self Node Remediation Operator that is installed with the Node Health Check Operator. Selecting **Other** requires an **API version**, **Kind**, **Name**, and **Namespace** to be entered, which then points to the remediation template resource of a remediator.
1.  Make a **Nodes** selection by specifying the labels of the nodes you want to remediate. The selection matches labels that you want to check. If more than one label is specified, the nodes must contain each label. The default value is empty, which selects both worker and control-plane nodes.

    :::note

    When creating a node health check with the Self Node Remediation Operator, you must select either `node-role.kubernetes.io/worker` or `node-role.kubernetes.io/control-plane` as the value.
    
    :::

1.  Specify the minimum number of healthy nodes, using either a percentage or a number, required for a **NodeHealthCheck** to remediate nodes in the targeted pool. If the number of healthy nodes equals to or exceeds the limit set by **Min healthy**, remediation occurs. The default value is 51%.
1.  Specify a list of **Unhealthy conditions** that if a node meets determines whether the node is considered unhealthy, and requires remediation. You can specify the **Type**, **Status** and **Duration**. You can also create your own custom type.
1.  Click **Create** to create the node health check.

**Verification**

*   Navigate to the **Compute** -> **NodeHealthCheck** page and verify that the corresponding node health check is listed, and their status displayed. Once created, node health checks can be paused, modified, and deleted.