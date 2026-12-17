# Lab 1: Create an Azure Catalyst project and discover a Hyper-V source with the appliance

### Estimated Duration: 90 Minutes

## Lab Overview

Contoso Retail runs its line-of-business workloads on a Hyper-V host. Leadership wants an AI-ready modernization plan, and the first step is to find out what is running today.

In this lab, you will create an **Azure Catalyst** project (Azure Catalyst is the new name for Azure Migrate), prepare the Hyper-V host, deploy the **Azure Catalyst appliance** as a virtual machine on the host, register it with your project, and start discovery of the servers, software, SQL Server instances and dependencies on the host.

## Lab Objectives

In this lab, you will complete the following tasks:

- Task 1: Sign in and review the lab environment
- Task 2: Create an Azure Catalyst project
- Task 3: Prepare the Hyper-V host for discovery
- Task 4: Generate the project key and deploy the appliance
- Task 5: Configure and register the appliance
- Task 6: Start discovery and verify the inventory

## Lab Environment

| Component | Details |
|---|---|
| **LabVM** | Windows Server 2022 Azure VM that is also the **Hyper-V host**. Internal NAT switch **NATSwitch** (`192.168.0.0/24`, host IP `192.168.0.1`). |
| **CON-WEB01** | Windows Server 2019 (Gen2), IIS storefront, `192.168.0.11` |
| **CON-APP01** | Windows Server 2019 (Gen2), IIS order API, `192.168.0.12` |
| **CON-SQL01** | Windows Server 2019, SQL Server 2019 Developer, `192.168.0.13` |
| **CON-LNX01** | Ubuntu Server 22.04, Apache Tomcat, `192.168.0.14` |
| **CON-FS01** | Windows Server 2012 R2 file server (end of support), `192.168.0.15` |
| **Appliance VHD** | Already downloaded and extracted to `C:\LabFiles\CatalystAppliance` |

## Task 1: Sign in and review the lab environment

In this task, you will sign in to the Azure portal and confirm that the Contoso virtual machines are running on the Hyper-V host.

1. On the **LabVM** desktop, open **Microsoft Edge** and go to `https://portal.azure.com`.

2. On the **Sign in to Microsoft Azure** tab, enter the following email, and then select **Next**.

   - **Email/Username:** <inject key="AzureAdUserEmail"></inject>

   ![](media/image1.png)

3. Enter the following password, and then select **Sign in**.

   - **Password:** <inject key="AzureAdUserPassword"></inject>

4. If you see the **Stay signed in?** prompt, select **No**.

5. If the **Welcome to Microsoft Azure** pop-up appears, select **Cancel**.

6. On the LabVM, select **Start**, type **Hyper-V Manager**, and open it.

7. In the left pane of **Hyper-V Manager**, select the **LABVM** host.

8. Confirm that **CON-WEB01**, **CON-APP01**, **CON-SQL01**, **CON-LNX01** and **CON-FS01** show the **Running** state.

   ![](media/image2.png)

9. If any virtual machine is **Off**, right-click it and select **Start**.

10. Keep **Hyper-V Manager** open; you will use it again in Task 4.

## Task 2: Create an Azure Catalyst project

In this task, you will create the project that stores all the discovery, assessment and planning data for Contoso.

1. In the Azure portal search bar, type **Catalyst**, and then select **Azure Catalyst**.

   ![](media/image3.png)

2. From the left menu, select **All projects**.

3. Select **+ Create project**.

4. For **Subscription**, keep the default subscription.

5. For **Resource group**, select **Create new**, enter **catalyst-rg-<inject key="DeploymentID" enableCopy="false"/>**, and select **OK**.

6. For **Project**, enter **contoso-catalyst-<inject key="DeploymentID" enableCopy="false"/>**.

7. For **Geography**, select **United States**.

   ![](media/image4.png)

8. Leave the **Advanced** settings at their defaults, and then select **Create**.

9. Wait 1 to 2 minutes for the project to deploy. The project **Overview** page opens when it's ready.

10. On the **Overview** page, review the four stages of the guided journey: **Discover**, **Decide**, **Plan** and **Execute**.

   ![](media/image5.png)

## Task 3: Prepare the Hyper-V host for discovery

The appliance reads the host's virtual machines over WinRM (port 5985). In this task, you will enable PowerShell remoting on the host and check the guests' Integration Services.

1. On the LabVM, right-click **Start**, and then select **Terminal (Admin)**. Select **Yes** on the **User Account Control** prompt.

2. Run the following command to enable PowerShell remoting:

   ```powershell
   Enable-PSRemoting -Force -SkipNetworkProfileCheck
   ```

3. Run the following command to allow WinRM from the NAT network, where the appliance will run:

   ```powershell
   New-NetFirewallRule -DisplayName "Allow WinRM from Catalyst appliance" -Direction Inbound -Protocol TCP -LocalPort 5985 -RemoteAddress 192.168.0.0/24 -Action Allow
   ```

4. Run the following command to confirm that WinRM responds:

   ```powershell
   Test-WSMan -ComputerName localhost
   ```

5. Confirm that the output includes **ProductVendor : Microsoft Corporation**.

   ![](media/image6.png)

6. Run the following command to check the Integration Services that the appliance relies on:

   ```powershell
   Get-VM | Get-VMIntegrationService | Where-Object Name -in 'Heartbeat','Key-Value Pair Exchange' | Format-Table VMName, Name, Enabled, PrimaryStatusDescription
   ```

7. Confirm that every row shows **Enabled** as **True** and **PrimaryStatusDescription** as **OK**.

8. If a row shows **False**, run `Enable-VMIntegrationService -VMName <VMName> -Name "<ServiceName>"` for that row, and then run the check again.

9. Run the following command to list the guests' IP addresses:

   ```powershell
   Get-VM | Select-Object Name, @{n='IP';e={$_.NetworkAdapters.IPAddresses -join ', '}}
   ```

10. Confirm that the addresses match the **Lab Environment** table, and keep the terminal open.

## Task 4: Generate the project key and deploy the appliance

In this task, you will generate the key that links the appliance to your project, and then import the appliance VHD as a virtual machine.

1. In the Azure portal, open your project. On the **Overview** page, in the **Discover** stage, select **Discover**.

2. Select **Using appliance**, and for **Are your servers virtualized?**, select **Yes, with Hyper-V**.

   ![](media/image7.png)

3. Under **1: Generate project key**, enter the appliance name **conapp<inject key="DeploymentID" enableCopy="false"/>**, and then select **Generate key**.

   > **Note:** Generating the key creates supporting resources such as a key vault. It takes 3 to 5 minutes. Keep the page open.

4. When the key appears, select the **Copy** icon, open **Notepad** on the LabVM, paste the key, and keep Notepad open.

   > **Note:** You don't need to download the VHD in step **2**. It's already extracted to `C:\LabFiles\CatalystAppliance`.

5. In **Hyper-V Manager**, in the **Actions** pane, select **Import Virtual Machine...**, and then select **Next**.

6. On **Locate Folder**, browse to `C:\LabFiles\CatalystAppliance`, and then select **Next** twice.

7. On **Choose Import Type**, select **Copy the virtual machine (create a new unique ID)**, and then select **Next**.

8. On **Choose Folders for Virtual Machine Files**, select **Store the virtual machine in a different location**, set all three paths to `F:\VMs\CON-APPLIANCE`, and then select **Next**. On the next page, set the disk path to `F:\VMs\CON-APPLIANCE\Virtual Hard Disks`, and select **Next**.

9. On **Connect Network**, select **NATSwitch**, select **Next**, and then select **Finish**. The copy takes 5 to 10 minutes.

   ![](media/image8.png)

10. When the import finishes, right-click the new virtual machine, rename it to **CON-APPLIANCE**, right-click it again, and select **Start**.

## Task 5: Configure and register the appliance

In this task, you will finish the appliance setup and register it with your project.

1. In **Hyper-V Manager**, right-click **CON-APPLIANCE** and select **Connect**.

2. Complete the Windows setup screens: accept the license terms and set the **Administrator** password to <inject key="VMAdminPassword"></inject>.

3. Select the **Ctrl+Alt+Delete** button on the connection toolbar, and sign in as **Administrator**.

4. Wait for the **Azure Catalyst Appliance Configuration Manager** to open in the browser. If it doesn't open, browse to `https://localhost:44368`.

5. Accept the **license terms**, and wait for the **Connectivity** and **Time sync** prerequisite checks to show green check marks.

   > **Note:** If the connectivity check fails, confirm in Hyper-V Manager that the appliance is connected to **NATSwitch**, and then select **Rerun prerequisites**.

6. In **Check latest updates and register appliance**, paste the project key from Notepad, and then select **Verify**. Wait for the appliance to install any updates.

   > **Note:** If paste doesn't work, use **Clipboard** > **Type clipboard text** on the **Virtual Machine Connection** menu.

   ![](media/image9.png)

7. Select **Login**, and then select **Copy code & Login**.

8. On the new tab, paste the code, select **Next**, and sign in with <inject key="AzureAdUserEmail"></inject> and <inject key="AzureAdUserPassword"></inject>.

9. Close the sign-in tab when you see that you've signed in, and return to the configuration manager.

10. Wait until you see **Appliance has been successfully registered**, and then select **View details** to confirm that the project name is **contoso-catalyst-<inject key="DeploymentID" enableCopy="false"/>**.

   ![](media/image10.png)

## Task 6: Start discovery and verify the inventory

In this task, you will give the appliance the host and guest credentials, start discovery, and check the results in the portal. Guest credentials enable software inventory, SQL Server discovery and dependency analysis, which you will use in Lab 2.

1. In the configuration manager, under **Step 1: Provide Hyper-V host credentials**, select **Add credentials**, enter the friendly name **hyperv-host-cred**, the username <inject key="VMAdminUsername"></inject> and the password <inject key="VMAdminPassword"></inject>, and then select **Save**.

2. Under **Step 2: Provide Hyper-V host/cluster details**, select **Add discovery source** > **Add single item**. Enter **192.168.0.1**, map **hyperv-host-cred**, and then select **Save**.

3. Wait for the status to show **Validation successful**.

   > **Note:** If validation fails, select **Validation failed** to see the error. The usual cause is the WinRM firewall rule from Task 3.

4. Under **Step 3: Provide server credentials**, keep the slider **On**, select **Add credentials**, and add a **Windows (Non-domain)** credential named **windows-guest-cred** with the username **Administrator** and the password <inject key="GuestVMPassword"></inject>. Select **Save**.

5. Select **Add more**, and add a **Linux (Password-based)** credential named **linux-guest-cred** with the username **contosoadmin** and the password <inject key="GuestVMPassword"></inject>. Select **Save**.

   ![](media/image11.png)

6. Select **Start discovery**, and wait until the status shows that discovery was initiated.

7. In the Azure portal, open your project, and from the left menu, under **Explore inventory**, select **All inventory**.

8. Select **Refresh** until all five **CON-** servers appear. This can take up to 15 minutes.

   ![](media/image12.png)

9. Select **Columns**, add **Operating system license support status**, and then select **Submit**. Confirm that **CON-FS01** shows **Out of support**.

10. Review the **Dependencies** column. Each server shows **Validation in progress** at first and then **View dependencies** once the guest credentials are validated.

> **Note:** Dependency data is sent to Azure every 6 hours, so you will see it in Lab 2 only if enough time has passed. **Leave CON-APPLIANCE and all guest VMs running for the rest of Day 1.**

## Summary

In this lab, you have completed the following:

- Created an Azure Catalyst project for Contoso
- Prepared the Hyper-V host for agentless discovery
- Deployed, configured and registered the Azure Catalyst appliance
- Started discovery and verified the five Contoso servers in the portal

### You have successfully completed the lab. Click on **Next >>** to proceed with the next lab.
