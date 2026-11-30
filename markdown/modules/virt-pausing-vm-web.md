{%- set _mod_docs_content_type = "PROCEDURE" %}
# Pause a VM {id="virt-pausing-vm-web_{{ context }}"}

You can pause a virtual machine (VM) from the **VirtualMachines** page, the tree view, or the **VirtualMachine details** page of the {{ product_title }} web console. {._abstract}

**Procedure**

1.  Click **Virtualization** -> **VirtualMachines** from the side menu.
1.  In the tree view, select the project that contains the VM that you want to pause.
1.  Navigate to the appropriate menu for your use case:
    *   To stay on this page, where you can perform actions on multiple VMs:
        1.  Click the Options menu {{ kebab }} located at the far right end of the row and click **Control** -> **Pause VirtualMachine**.
        1.  If action confirmation is enabled, click **Pause** in the confirmation dialog.
    *   To pause the VM from the tree view:
        1.  Click the **>** icon next to the project name to open the list of VMs.
        1.  Right-click the name of the VM and select **Control** -> **Pause**.
        1.  If action confirmation is enabled, click **Pause** in the confirmation dialog.
    *   To view comprehensive information about the selected VM before you pause it:
        1.  Access the **VirtualMachine details** page by clicking the name of the VM.
        1.  Click **Actions** -> **Control** -> **Pause**.
        1.  If action confirmation is enabled, click **Pause** in the confirmation dialog.