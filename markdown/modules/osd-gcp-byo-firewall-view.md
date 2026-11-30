{%- set _mod_docs_content_type = "PROCEDURE" %}
# View the firewall rules associated with your cluster {id="osd-gcp-byo-firewall-view_{{ context }}"}

After you create a cluster that uses bring your own (BYO) firewall rules, you can confirm which firewall rule set the cluster uses by viewing the cluster details in {{ cluster_manager }}. {._abstract}

**Prerequisites**

*   You created an {{ product_title }} cluster on {{ gcp_short }} and selected a firewall rule set during cluster creation.
*   You have access to the {{ cluster_manager }} web console.

**Procedure**

1.  Log in to {{ cluster_manager_url }}.
1.  From the **Clusters** list, select your cluster.
1.  Click the **Networking** tab.
1.  In the **VPC Details** card, locate the **Firewall Rules** row:
    *   For a Shared VPC cluster, the **Firewall Rules** row appears in the **Shared VPC** section, alongside **Host project ID** and **DNS Zone**.
    *   For a non-Shared VPC cluster, the **Firewall Rules** row appears in the **VPC Details** section, alongside the VPC name.

**Verification**

*   The **Firewall Rules** row displays the name of the firewall rule set that you selected during cluster creation.


:::note

If the **Firewall Rules** row is not displayed, the cluster does not use BYO firewall rules. In this case, {{ product_title }} creates and manages the firewall rules for the cluster.

:::