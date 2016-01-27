## Configuration

For control panel to work, you need to provide connection information for Sitecore instance you want to access.
Unicorn Control Panel requires that Unicorn version 2.0.4 or version 3 (rc2 or later) to be installed on the instance. (https://www.nuget.org/packages/Unicorn)

To create new connection follow the steps:

1. Open the Unicorn Control Panel in Visual Studio, "View" -> "Unicorn Control Panel"
1. Click on the "Create New Connection" button to add connection 
1. Specify connection info: Name, Server Url and [Security token/SharedSecret](https://github.com/kamsar/Unicorn#automated-deployment) if needed.
1. Click "Save"

### Unicorn 2.x

Click on install and specify a path to Sitecore webroot folder. Unicorn.Remote.dll and Unicorn.Remote.config will be copied to your Sitecore instance.
If you don't have an access to Webroot folder you can download a package and install it.

### Unicorn 3.x

In Unicorn 3+ remote API is disabled by default, to enable it, remove "disabled" extension from  `App_Config/Include/Unicorn/Unicorn.Remote.config.disabled` file.

### Unicron 3.1 

In this version remote API endpoint (/unicornRemote.aspx) was removed, VS control panel can now access Unicorn directly by it standard endpoint (/unicorn.aspx). 
Please make sure to change it in your settings. (Settings -> EndPoint URL).

