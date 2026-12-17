# Lab 3: Run assessments and build the business case with the Catalyst agent

### Estimated Duration: 75 Minutes

## Lab Overview

Contoso's inventory is now organized into applications. Before the CIO approves the program, the team must answer three questions: **Is each application ready for Azure? Which Azure services should it use? Does the move pay for itself?**

In this lab, you will create application assessments that recommend Azure targets with readiness and cost, build a business case that compares migration strategies, and use the **Azure Catalyst agent** to question the results in plain language.

## Lab Objectives

In this lab, you will complete the following tasks:

- Task 1: Create an assessment for the DC1 applications
- Task 2: Review readiness, targets and cost
- Task 3: Create an assessment for the DC2 applications
- Task 4: Build the business case
- Task 5: Review the business case
- Task 6: Analyze the results with the Catalyst agent

## Task 1: Create an assessment for the DC1 applications

An assessment checks every workload in its scope (servers, SQL Server instances and web apps) against the possible Azure targets.

1. In the Azure portal, open your project **contoso-catalyst-<inject key="DeploymentID" enableCopy="false"/>**.

2. From the left menu, under **Explore applications**, select **Applications**.

3. Select the check boxes for **Contoso-Retail** and **Contoso-Inventory**, and then select **Create assessment**.

4. Enter the assessment name **dc1-apps-assessment**.

5. Select **Review selected workloads**, confirm that the workloads of both applications are listed, and then select **Next**.

   ![](media/image1.png)

6. On the **General** tab, set **Default target location** to **East US**, **Default environment** to **Production** and **Currency** to **US Dollar ($)**.

7. Set **Default savings option** to **3 years reserved** (or **3 year savings plan or 3 year reservation**), and leave **Discount (%)** at **0**.

8. Set **Sizing criteria** to **As on premises**, and set **Azure Hybrid Benefit** to **Yes** for Windows Server and SQL Server.

   > **Note:** You use **As on premises** because the appliance has only a few hours of performance data. In a real project, collect at least a week of data and use **Performance-based** sizing.

9. Select **Next**, keep the defaults on the **Advanced** tab, and then select **Review and create** > **Create**.

10. From the left menu, select **Assessments**, and select **Refresh** until **dc1-apps-assessment** is ready (5 to 10 minutes).

## Task 2: Review readiness, targets and cost

In this task, you will read the assessment and record the recommendations.

1. Select **dc1-apps-assessment** to open it.

2. On the **Overview** page, review the migration strategies that the assessment compares, such as **PaaS preferred** and **Lift and shift**.

   ![](media/image2.png)

3. Note which strategy is marked **Recommended** and its estimated monthly cost.

4. Review the readiness summary. Each workload is **Ready**, **Ready with conditions**, **Not ready** or **Unknown**.

5. Open the workload details and note the recommended target and size for **CON-WEB01** and **CON-APP01**.

6. Note the recommended target for the SQL Server instance on **CON-SQL01** (for example, **Azure SQL Managed Instance**).

7. Note the recommended target for the web apps (for example, **Azure App Service**).

8. Select any workload that is **Ready with conditions** or **Not ready**, and read the issue and the suggested fix.

9. Switch from **PaaS preferred** to **Lift and shift**, and compare the total monthly cost.

10. Record your findings in the table below:

   | Workload | Readiness | Recommended target | Monthly cost |
   |---|---|---|---|
   | CON-WEB01 | | | |
   | CON-APP01 | | | |
   | SQL Server on CON-SQL01 | | | |
   | CON-LNX01 | | | |

## Task 3: Create an assessment for the DC2 applications

Imported servers use the CPU, memory and disk values from the CSV file for performance-based sizing.

1. From the left menu, select **Applications**.

2. Select the check boxes for **Contoso-HR** and **Contoso-Finance**, and then select **Create assessment**.

3. Enter the assessment name **dc2-apps-assessment**.

4. Select **Review selected workloads**, confirm that four **dc2-** servers are listed, and then select **Next**.

5. On the **General** tab, use the same location, environment, currency and savings option as in Task 1.

6. Set **Sizing criteria** to **Performance-based**, and leave **Comfort factor** at its default.

7. Select **Next**, and then select **Review and create** > **Create**.

8. When the assessment is ready, open it.

9. Compare the recommended size for **dc2-hrsql01** (8 cores, 32 GB, 38% CPU) with its on-premises size.

10. Note how much it was downsized, and check the readiness of **dc2-findb01** (Red Hat Enterprise Linux 8).

## Task 4: Build the business case

A business case compares the on-premises cost with Azure across migration paths and shows savings, return on investment and sustainability impact.

1. From the left menu, under **Decide**, select **Business case**, and then select **Create business case**.

2. Enter the name **contoso-modernization-bc**.

3. Under **Business case details**, select **Define configuration**.

4. On the **Basics** tab, for **Scope**, select **Select workloads or applications**.

5. Select the four Contoso applications, and also select **CON-FS01** and **dc2-jump01**. Don't select **dc2-print01**, because it will be retired.

   ![](media/image3.png)

6. On the **General** tab, set **Default target location** to **East US**, **Default environment** to **Production** and **Migration preference** to **Modernize**.

7. Set **Currency** to **US Dollar ($)** and **Default savings option** to **3 year savings plan or 3 year reservation**.

8. Set **Azure Hybrid Benefit** to **Yes** for Windows Server and Enterprise Linux, and set **Include Microsoft Defender for Cloud** to **Yes**.

9. Keep the defaults on the **Advanced** tab, and select **Save**.

10. Select **Create business case**. It takes 10 to 20 minutes; you can start Task 6, steps 1 to 5, while you wait.

## Task 5: Review the business case

1. From the left menu, select **Business case**, and select **Refresh** until **contoso-modernization-bc** is ready.

2. Open **contoso-modernization-bc**.

3. Review the migration paths compared side by side: **PaaS preferred**, **Lift and shift to Azure**, and **Migrate to Azure VMware Solution**.

   ![](media/image4.png)

4. Note which path is **Recommended**.

5. Record the **on-premises cost**, **Azure cost** and **annual savings** for the recommended path.

6. Review the **year-over-year cash flow** chart, and note the year when the cumulative savings become positive.

7. Review the savings from **Azure Hybrid Benefit** and from avoiding **Extended Security Updates** for the Windows Server 2012 R2 servers.

8. Review the **sustainability** section and note the estimated emissions reduction.

9. Review the **discovery insights**, including the operating system support status and the suggested quick wins.

10. Write down the three numbers that you would show the CIO: annual savings, payback year and emissions reduction.

## Task 6: Analyze the results with the Catalyst agent

The Catalyst agent uses your project's inventory, applications, assessments and business case to answer questions. Its answers are generated by AI, so wording and numbers can vary; check important figures against the portal.

1. On your project's **Overview** page, select **View summary** to open the Catalyst agent.

   > **Note:** You can also select **Copilot** in the portal header, select **New chat** > **Catalyst agent**, and choose your project.

   ![](media/image5.png)

2. Enter the prompt: `Summarize my discovered inventory.`

3. Enter the prompt: `Show workloads that are running end-of-support operating systems.` Confirm that **CON-FS01**, **dc2-jump01** and **dc2-print01** are returned.

4. Enter the prompt: `Show applications with high criticality.` Confirm that **Contoso-Retail** and **Contoso-Finance** are returned.

5. Enter the prompt: `Show me the readiness breakdown for dc1-apps-assessment.`

6. Enter the prompt: `List the not ready servers and their blockers.`

7. When the business case is ready, enter: `Compare the migration strategies in my business case side by side.`

8. Enter: `Which strategy provides the best return on investment, and why?`

9. Compare the agent's figures with the values you recorded in Task 5.

10. Enter: `Write a five-bullet summary of the Contoso business case for the CIO.` Copy the answer into **Notepad** and save it as `C:\LabFiles\Contoso-BC-Summary.txt`.

## Summary

In this lab, you have completed the following:

- Created assessments for appliance-discovered and imported applications
- Reviewed readiness, recommended Azure targets and cost
- Built and reviewed a business case scoped to the workloads that will move
- Used the Catalyst agent to query inventory, readiness and ROI

### You have successfully completed the labs for Day 1. Click on **Next >>** to proceed with the next lab.
