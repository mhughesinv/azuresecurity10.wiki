### Ensure that OS disk are encrypted


Azure Disk Encryption helps protect and safeguard your data to meet your organizational security and compliance commitments. It uses the BitLocker feature of Windows and the DM-Crypt feature of Linux to provide volume encryption for the OS and data disks of Azure virtual machines (VMs). It is also integrated with Azure Key Vault to help you control and manage the disk encryption keys and secrets, and ensures that all data on the VM disks are encrypted at rest while in Azure storage. Azure Disk Encryption for Windows and Linux VMs is in General Availability in all Azure public regions and Azure Government regions for Standard VMs and VMs with Azure Premium Storage.

If you use Azure Security Center (recommended), you're alerted if you have VMs that aren't encrypted.


1.  In the Azure portal search for **KeyVault**.

1.  Select **Key Vault** and click **Create**.

1.  Enter the following details:

      - **Resource Group**: myResourceGroup
      - **Key vault name**: _Enter something unique_
      - **Region**: EastUS
   
     ![Screenshot](../Media/Module-4/54ad236b-4d07-4c4f-90d5-0a86e5f17f90.png)

1.  Select the **Access policy** tab and select **Azure Disk Encryption** for volume encryption.

     ![Screenshot](../Media/Module-4/782c4722-7a36-4ba0-a676-d8008ed8f765.png)

1.  Click **Review + create** then click **Create**.

1.  Wait for the deployment to complete before continuing.

1.  In the Azure portal select **Virtual machines**.

1.  Select **myVM** virtual machine.

3.  Under the **Settings** section select **Disks**.

1.  Notice the disk is not encrypted.

     ![Screenshot](../Media/Module-4/ed2aad5e-275d-42f7-b31e-e67513ff2805.png)

1.  Click **Encryption**.

     ![Screenshot](../Media/Module-4/8b531235-a097-4316-8f88-4b44a6c5f804.png)

5.  Select **OS & data disks** to be encrypted.

1.  Click **Select a key vault and key for encryption** and select your vault and click **Select**.

1.  Click **Save** and click **Yes** to confirm.