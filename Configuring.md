## Configuring

For control panel to work, you need to provide connection information for Sitecore instance you want to access.
Unicorn Control Panel requires that Unicorn version 2 to be installed on the instance. (https://www.nuget.org/packages/Unicorn/2.0.4)

First open the Unicorn Control Panel in Visual Studio, with View Menu -> Unicorn Control Panel. Then:

1. Click on the "Create New Connection" button to add connection 
1. Specify connection info such as Name, Url of the server and security token if needed.
1. Click on install and specify a path to sitecore Webroot folder. Installation will copy a Unicorn.Remote.dll and Unicorn.Remote.config.
If you don't have an access to Webroot folder you can download a package and install it.
1. Click "Save"