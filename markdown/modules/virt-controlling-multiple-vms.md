{%- set _mod_docs_content_type = "PROCEDURE" %}
# Control the state of multiple VMs {id="virt-controlling-multiple-vms-web_{{ context }}"}

You can start, stop, restart, pause, and unpause several virtual machines (VMs) at once from the {{ product_title }} web console. The action applies to every VM in a project or only to the VMs that you select. {._abstract}

**Procedure**

1.  Navigate to **Virtualization** -> **VirtualMachines** in the web console.
1.  Optional: Enable the **Show only projects with VirtualMachines** option above the tree view to limit the displayed projects.
1.  Select a relevant project from the tree view.
1.  Navigate to the appropriate menu for your use case:
    *   To change the state of all VMs in the selected project:
        1.  Right-click the name of the project in the tree view and select the intended action from the menu.
        1.  If action confirmation is enabled, confirm the action in the confirmation dialog.
    *   To change the state of specific VMs:
        1.  Select a checkbox next to the VMs you want to work with. To select all VMs, click the checkbox in the **VirtualMachines** table header.
        1.  Click **Actions** and select the intended action from the menu.
        1.  If action confirmation is enabled, confirm the action in the confirmation dialog.