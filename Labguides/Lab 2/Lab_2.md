# Lab 2: Import inventory, group applications and map dependencies

### Estimated Duration: 75 Minutes

## Lab Overview

The appliance from Lab 1 is discovering Contoso's primary datacenter (DC1). Contoso also has a small secondary datacenter (DC2) where no appliance can be installed, so the team exported a server list from its CMDB.

In this lab, you will import the DC2 server list, tag workloads, group servers into **applications**, and use **dependency analysis** to check which servers talk to each other. Working with applications instead of single servers is what lets Azure Catalyst produce application-aware assessments and business cases in Lab 3.

## Lab Objectives

In this lab, you will complete the following tasks:

- Task 1: Explore the discovered inventory
- Task 2: Import the DC2 inventory from a CSV file
- Task 3: Tag workloads
- Task 4: Create the DC1 applications
- Task 5: Create the DC2 applications
- Task 6: Map dependencies

## Task 1: Explore the discovered inventory

In this task, you will review what the appliance has collected since Lab 1.

1. In the Azure portal, search for **Catalyst**, select **Azure Catalyst** > **All projects**, and open **contoso-catalyst-<inject key="DeploymentID" enableCopy="false"/>**.

2. From the left menu, under **Explore inventory**, select **All inventory**.

3. Review the summary cards at the top of the page and note the number of **servers**, **databases** and **web apps** discovered.

   ![](media/image1.png)

4. Filter **Category** to **Infrastructure**, and confirm that the five **CON-** servers are listed.

5. Filter **Category** to **Database**, and confirm that the SQL Server instance on **CON-SQL01** and its databases **ContosoRetail** and **ContosoInventory** are listed.

   > **Note:** If they aren't listed yet, SQL discovery is still running. Continue and check again in Task 4.

6. Filter **Category** to **Web app**, and review the web apps on **CON-WEB01**, **CON-APP01** and **CON-LNX01**.

7. Clear the filters, and then select **CON-WEB01**.

8. Select **Software inventory**, and confirm that **Web Server (IIS)** is listed.

9. Return to **All inventory**, select **CON-SQL01**, and review its cores, memory and disks.

10. Return to **All inventory** and keep the page open.

## Task 2: Import the DC2 inventory from a CSV file

With import-based discovery, you can add servers without an appliance. Imported servers can be assessed and included in a business case, but they can't be migrated and don't support dependency analysis.

1. In your project, open **Overview**, and in the **Discover** stage, select **Discover**.

2. Select **Using import**, and for **File type**, select **Import using CSV**.

3. Select **Download** to download the template, and save it to `C:\LabFiles`.

   ![](media/image2.png)

4. Open the template in **Notepad** and compare its first line with the first line of `C:\LabFiles\Contoso-DC2-Inventory.csv`.

   > **Note:** The staged file uses the template's headers. If a header has changed, copy the data rows into the downloaded template under the matching columns and import that file instead. Only **Server name**, **Cores**, **Memory (In MB)** and **OS name** are mandatory.

5. Review the six DC2 servers in the file: **dc2-hrweb01**, **dc2-hrsql01**, **dc2-finapp01**, **dc2-findb01**, **dc2-jump01** and **dc2-print01**.

6. Return to the portal. Under **Import the file**, select **Browse**, and select `C:\LabFiles\Contoso-DC2-Inventory.csv`.

7. Select **Import**.

8. Wait for the import status to show **Completed**. Select **Refresh** if it doesn't change after 2 minutes.

   > **Note:** **Completed with warnings** is fine; select **Download warning details .CSV** to see them. If the import **Failed**, download the error file, fix the rows and import again.

9. From the left menu, select **All inventory**, and filter the discovery source to **Import**.

10. Confirm that the six **dc2-** servers are listed.

   ![](media/image3.png)

## Task 3: Tag workloads

Tags add business context that discovery can't infer. You will use them to filter assessments and business cases in Lab 3.

1. In **All inventory**, clear any filters.

2. Select the check boxes for the five **CON-** servers.

3. On the command bar, select **Add or edit tags**.

4. Add the tag **Datacenter** : **DC1**.

5. Add the tag **Environment** : **Production**, and then select **Save**.

   ![](media/image4.png)

6. Select the check boxes for the six **dc2-** servers, and select **Add or edit tags**.

7. Add the tags **Datacenter** : **DC2** and **Environment** : **Production**, and then select **Save**.

8. Select only **dc2-print01**, select **Add or edit tags**, add the tag **Intent** : **Retire**, and then select **Save**.

   > **Note:** Contoso will replace the print server with a cloud print service, so it shouldn't count as a migration candidate.

9. Add a **Tags** filter for **Datacenter : DC2**.

10. Confirm that six servers are returned, and then clear the filter.

## Task 4: Create the DC1 applications

In this task, you will define the Contoso Retail and Contoso Inventory applications so that they are assessed and planned as units.

1. From the left menu, under **Explore applications**, select **Applications**.

2. Select **Add applications** > **Create new application**.

3. On **Basics**, enter the **Name** **Contoso-Retail**, the **Description** **Customer storefront, order API and order database**, and select the **Type** **Custom**.

4. Select **Link workloads**, filter **Tags** to **Datacenter : DC1**, and select **CON-WEB01**, **CON-APP01** and **CON-SQL01**, including the web apps, SQL Server instance and **ContosoRetail** database under them. Select **Add**.

   > **Note:** Workloads are listed under their server. Expand the chevron next to a server to see them.

   ![](media/image5.png)

5. On **Properties**, set **Business criticality** to **High**, **Complexity** to **Medium**, and **Technology stack** to **.NET, IIS, SQL Server**.

6. On **Tags**, add **Environment** : **Production**.

7. Select **Review**, and then select **Create**.

8. Select **Add applications** > **Create new application** again, and create **Contoso-Inventory** (**Type**: **Custom**) linked to **CON-LNX01** and its Tomcat web app, and the **ContosoInventory** database.

9. Set **Business criticality** to **Medium**, **Complexity** to **Low** and **Technology stack** to **Java, Tomcat**, and then select **Review** > **Create**.

10. Select **Contoso-Retail** to open its **Overview**, and review the workload count and operating system support status.

## Task 5: Create the DC2 applications

Applications can contain imported servers as well as discovered ones. In this task, you will define the two DC2 applications.

1. On the **Applications** page, select **Add applications** > **Create new application**.

2. On **Basics**, enter the **Name** **Contoso-HR**, the **Description** **Internal HR portal**, and select the **Type** **Custom**.

3. Select **Link workloads**, select **dc2-hrweb01.contoso.local** and **dc2-hrsql01.contoso.local**, and then select **Add**.

4. On **Properties**, set **Business criticality** to **Medium** and **Complexity** to **Low**, and then select **Review** > **Create**.

5. Select **Add applications** > **Create new application** again.

6. On **Basics**, enter the **Name** **Contoso-Finance**, the **Description** **Finance reporting and ledger database**, and select the **Type** **Packaged**.

7. Select **Link workloads**, select **dc2-finapp01.contoso.local** and **dc2-findb01.contoso.local**, and then select **Add**.

8. On **Properties**, set **Business criticality** to **High**, **Complexity** to **High** and **Publisher** to **Fabrikam ERP**, and then select **Review** > **Create**.

9. On the **Applications** page, select the **Custom** and **Packaged** summary cards in turn to filter the list.

10. Confirm that you have four applications: **Contoso-Retail**, **Contoso-Inventory** and **Contoso-HR** (**Custom**), and **Contoso-Finance** (**Packaged**).

   ![](media/image6.png)

> **Note:** Azure Catalyst can also propose applications for you with **Add applications** > **Auto discover applications**, which can take up to an hour. To define many applications at once, use **Import** > **Import applications**.

## Task 6: Map dependencies

Dependency analysis shows which servers talk to each other and on which ports, so that you don't move one tier without the others.

> **Important:** Dependency data reaches Azure in 6-hour batches. If the map is empty, complete steps 1 to 3, and use the sample file in step 9 to answer the questions. Return to the map at the end of the day.

1. From the left menu, select **All inventory**, and filter **Tags** to **Datacenter : DC1**.

2. Confirm that the **Dependencies** column shows **View dependencies** for each **CON-** server. Imported **dc2-** servers show **Not supported**, which is expected.

3. Select **Manage Dependencies** on the command bar, review the **Enable**, **Disable** and **Export dependencies** options, and close the pane.

4. From the left menu, under **Dependency analysis**, select **Explore Applications** to open the multi-server map.

   ![](media/image7.png)

5. Select **Zoom to fit**, and then hover over **CON-WEB01** to see its name, OS, IP address and tags.

6. Select **CON-APP01**, open the **Connections** tab in the details pane, and expand the connection to **CON-SQL01**. Note the process and the port (**1433**).

7. In the **Search** box, enter **CON-SQL01**, and note which servers connect to it.

8. Select **Manage Dependencies** > **Export dependencies**, select the appliance **conapp<inject key="DeploymentID" enableCopy="false"/>**, set the interval to **7 days**, select **Generate**, and then **Download** the file to `C:\LabFiles`.

9. Open the export (or `C:\LabFiles\Contoso-Dependencies-Sample.csv` if the export is empty) in **Notepad**.

10. Answer these questions:
   - Which server and port does **CON-WEB01** call?
   - Does **CON-LNX01** (Contoso-Inventory) depend on **CON-SQL01** (Contoso-Retail)?
   - Does **CON-WEB01** depend on **CON-FS01**? If it does, the file share must move with Contoso-Retail or be replaced by **Azure Files** first.

## Summary

In this lab, you have completed the following:

- Explored the infrastructure, database and web app inventory
- Imported servers from a datacenter without an appliance
- Tagged workloads with datacenter, environment and intent
- Grouped workloads into four applications
- Used dependency analysis to confirm application boundaries

### You have successfully completed the lab. Click on **Next >>** to proceed with the next lab.
