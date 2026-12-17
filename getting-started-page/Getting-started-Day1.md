# Implement AI-ready Modernization with Azure Catalyst: Day 1

### Overall Estimated Duration: 4 Hours

## Overview

In this hands-on workshop, you will help Contoso Retail find out what it runs today and decide what to modernize first, using **Azure Catalyst** (the new name for Azure Migrate). You will create a Catalyst project, deploy and register the Azure Catalyst appliance on a Hyper-V host, and discover the servers, software, SQL Server instances and dependencies on the host. You will then import a second datacenter's inventory from a CSV file, group servers into applications, map dependencies, run assessments, and build a business case with the Azure Catalyst agent.

## Objective

By the end of Day 1, you will be able to:

- Create an Azure Catalyst project and discover a Hyper-V source with the appliance.
- Import inventory, group servers into applications and map their dependencies.
- Run assessments and build a business case for the migration.

## Prerequisites

- Basic knowledge of the Azure portal and Azure resource management.
- Familiarity with virtualization and Hyper-V concepts.
- Complete the labs in order. Lab 2 and Lab 3 build on the project and appliance from Lab 1.

## Explanation of Components

- **Azure Catalyst:** The central place to discover, assess, plan and migrate servers, databases and applications.
- **Azure Catalyst appliance:** A lightweight virtual machine that discovers the servers and their software and sends the data to your project.
- **Hyper-V:** The virtualization platform that hosts Contoso's servers in this lab.
- **Applications and dependency analysis:** Group servers into applications and see which servers talk to each other.
- **Assessments and business case:** Estimate the Azure fit, cost and savings for the discovered workloads.

## Getting Started with the lab

Welcome to your workshop. Let's begin by making the most of this experience:

## Accessing Your Lab Environment

Once you're ready to dive in, your virtual machine and **Guide** will be right at your fingertips within your web browser.

![Access Your VM and Lab Guide](../media-gs/gsdguide.png)

## Lab Guide Zoom In/Zoom Out

To adjust the zoom level for the environment page, click the **A↕ : 100%** icon located next to the timer in the lab environment.

![](../media-gs/gi.png)

## Virtual Machine & Lab Guide

Your virtual machine is your workhorse throughout the workshop. The lab guide is your roadmap to success.

## Exploring Your Lab Resources

To get a better understanding of your lab resources and credentials, navigate to the **Environment** tab.

![Explore Lab Resources](../media-gs/gsenv.png)

## Utilizing the Split Window Feature

For convenience, you can open the lab guide in a separate window by selecting the **Split Window** button from the top right corner.

![Use the Split Window Feature](../media-gs/gssplit.png)

## Managing Your Virtual Machine

Feel free to **Start, Stop, or Restart (2)** your virtual machine as needed from the **Resources (1)** tab. Your experience is in your hands!

![Manage Your Virtual Machine](../media-gs/gr.png)

## Let's Get Started with the Azure Portal

1. On your virtual machine, open a browser and go to the Azure portal at `https://portal.azure.com`.

2. You'll see the **Sign in to your account** tab. Here, enter your credentials:

   - **Email/Username:** <inject key="AzureAdUserEmail"></inject>

     ![Enter Your Username](../media-gs/de1s1.png)

   - **Temporary Access Pass:** <inject key="AzureAdUserPassword"></inject>

     ![Enter Your Password](../media-gs/de1s2.png)

3. If **Action required** pop-up window appears, click on **Ask later**.

4. If prompted to **stay signed in**, you can click **No**.

    ![](../media-gs/de1s3.png)

5. If a **Welcome to Microsoft Azure** pop-up window appears, simply click **Cancel** to skip the tour.

## Support Contact

The CloudLabs support team is available 24/7, 365 days a year, via email and live chat to ensure seamless assistance at any time. We offer dedicated support channels tailored specifically for both learners and instructors, ensuring that all your needs are promptly and efficiently addressed.

Learner Support Contacts:

- Email Support: [cloudlabs-support@spektrasystems.com](mailto:cloudlabs-support@spektrasystems.com)
- Live Chat Support: https://cloudlabs.ai/labs-support

Happy learning!!
