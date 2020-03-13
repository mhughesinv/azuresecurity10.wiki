# Module 1: Lab 7: Azure Policy
In this lab, you will learn to use Azure Policy to do some of the more common tasks related to creating, assigning, and managing policies across your organization, such as:

Assign a policy to enforce a condition for resources you create in the future
## Exercise 1: Using Azure Policy
In this exercise, you will learn the basics of using Azure Policy. You will use a built-in policy to restrict which Azure regions can be used. You will then verify that the policy is working.

### Task 1: Create an Azure Policy Assignment
In this task, you will first browse the built-in policy definitions using the Azure portal. You will then create a policy assignment using one of the built-in definitions to restrict which Azure Regions can be used. This policy will be scoped to the Test-RG resource group.

![](https://github.com/MicrosoftLearning/AZ-500-Azure-Security/blob/master/Instructions/Labs/Media/Module-1/2019-12-30_18-18-29.png)

Log in to the Azure portal at https://portal.azure.com using your Azure subscription credentials.

Open the Cloud Shell in PowerShell Mode and run the following command to create a Resource Group in the UK South region.

New-AzResourceGroup -Name myResourceGroup -Location UKSouth
Screenshot

In the Hub menu, click o