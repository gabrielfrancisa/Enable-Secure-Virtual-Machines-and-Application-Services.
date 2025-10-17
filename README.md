# Enable-Secure-Virtual-Machines-and-Application-Services.
As an Administrator for an organisation that needs to secure its Azure® environment.


## In this Project, we will enable secure virtual machines and application services. 
1. First, create a virtual machine, and then you will install the Microsoft Antimalware extension.
2. Next, you will deny RDP traffic for the virtual machine, and then you will enable Azure Disk Encryption.
3. Finally, deploy a Web App, and then you will enable Application Insights for security monitoring.


## 1. Create an Azure virtual machine
>> Sign in to your Azure portal as admin.

>> Create an Azure virtual machine by using the values in the following table. For any property that is not specified, use the default value.

Property ---------	Value
1. Resource group	corp-datalod55553972
2. Virtual machine name	webVM1
3. Image	Windows Server 2019 Datacenter - x64 Gen2
4. Size	Standard_B2ms
5. Username	AzureAdmin
6. Password	Az!55553972!
7. Public inbound ports	Allow selected ports
8. Select inbound ports	RDP (3389)
9. OS disk type	Standard HDD
10. Boot diagnostics	Disable


>> Review the documentation on creating a virtual machine.

>> Ignore any warnings about RDP ports as this virtual machine is being used for testing only.

>> The deployment should take approximately 2-3 minutes. Wait for the deployment to complete before moving on to the next task.


## 2. Enable recommended security features
>> Install the Microsoft Antimalware extension on webVM1 by using the default settings.

>> Delete the RDP inbound security rule in the webVM1-nsg network security group to deny RDP traffic for webVM1.

>> Create an Azure key vault by using the values in the following table. For any property that is not specified, use the default value.

Property --------------	Value
1. Resource group	corp-datalod55553972
2. Key vault name	KV55553972
3. Pricing tier	Standard
4. Enable Access to	Azure Disk Encryption for volume encryption

>> The deployment should take 1-2 minutes.

>> Use Azure Disk Encryption (ADE) to encrypt the OS disk on the webVM1 virtual machine by using a new key named BEK1 in the KV55553972 key vault.

>> Wait for the disk encryption operation to complete. This may take approximately 2-3 minutes.



## 3. Enable Application Insights to monitor security
>> Create an Azure Web App by using the values in the following table. For any property that is not specified, use the default value.

Property -------	Value
1. Resource Group	corp-datalod55553972
2. Name	wa55553972
3. Secure unique default hostname	Off
4. Publish	Code
5. Runtime stack	ASP.NET V4.8
6. Region	East US
7. Windows Plan (East US)(new)	AppPlan1
8. Pricing plan	Basic B1
9. Continuous deployment	Disable
10. Basic authentication	Enable
11. Enable virtual network integration	Off
12. Enable Application Insights	No
13. It is important that you enable Basic authentication; otherwise, you will not be able to deploy code later. In the Web App blade, in Configuration, the setting is named SCM Basic Auth Publishing Credentials.

## You will enable Application Insights in a later task.
1. In a new browser tab, go to the URL for the new Web App at https://wa55553972.azurewebsites.net to verify that it is up and running.
2. You should see a default home page.
3. The Web App default home page


>> Deploy the source code for the wa55553972 Web App by using the values in the following table. For any property that is not specified, use the default value.

Property ------------	Value
1. Source	External Git
2. Repository	https://github.com/LODSContent/LODSOC_app-service-web-dotnet-get-started
3. Branch	main
4. Repository Type	Public
5. You may have to wait 2-3 minutes for the new code to fully deploy.



>> In a new browser tab, go to the URL for the Web App at https://wa55553972.azurewebsites.net to verify that it is up and running.

>> You should see an updated home page. It may take a minute for the home page to display for the first time after code deployment.

>> The updated home page

>> If you do not see the updated page, refresh the browser.

## Enable Application Insights for the wa55553972 Web App by using the new resource name wa55553972 and the laws-55553972 Log Analytics Workspace.
1. You may have to wait 1-2 minutes for Application Insights to fully enable.
2. Display the Applications Insights data, and then open the Live Stream tile to display the Live metrics chart on the Application Dashboard for the wa55553972 Web App.
3. Keep the Live metrics report open. You will use this to display requests in an upcoming task.
4. In a new browser window, go to the URL for the Web App at https://wa55553972.azurewebsites.net, and then refresh the browser a few times to generate valid requests.
5. Generate a failed request for the Web App by using the URL https://wa55553972.azurewebsites.net/default.
6. Return to the Live metrics chart, and then review the successful and failed requests.
7. You should see the successful and failed requests from the last 60 seconds.
8. The Live metrics report




4. Summary
Congratulations,

>> You have accomplished the following:
1. Created an Azure virtual machine.
2. Installed the Microsoft Antimalware extension.
3. Denied RDP access to a virtual machine.
4. Enabled Azure Disk Encryption.
5. Enabled Application Insights to monitor security
