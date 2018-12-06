Welcome to the PS_Scripts_versions wiki!


DSC 

Desired State Configuration for SQL Server builds. The following builds are supported

Background:
Part of DMTF - Distributed management task force, standard for management and interoperability of infrastructure, supported by HP, Dell, Vmware, Intel, Netapp plus others
Standards include CIM - common information model, extensible schema that defines a common set of objects (such as storage or computers)  
WS-MAN- Web services management, gives interoperability between managed resources and applications, identifies a core set of specifications and usage requirements to a common set of operations for all systems management. - this in fact uses WinRM

DSC - Desired State configuration
A platform which uses PowerShell extensions built on Windows management framework 4. Current version uses 5.1 std with  Ms Windows 2016.

Definitions
As in other features that came out with PowerShell for DSC a few keywords and commands were created that help you develop your server configurations with PowerShell code. I want to touch on a few of the main items in a configuration that will help you understand a bit more of the flow.
Configuration
This keyword is treated like function or workflow is in PowerShell 4.0 and above. If you are writing a basic function in your script you usually specify “function Verb-Noun”, with DSC it is a similar format where you specify “configuration DeployModules”. It does not necessarily have to follow the same format of “verb-noun” but you want it to be a meaningful name. Just like functions you can also parameterize the configurations if you desire, something you would commonly do if you share your code to the public.
One thing to note is just like in a function a configuration does support comment based help. So, you can (and should always) write help for your configurations. This will help your team, or the public understand how to use your code and what it does. They will be able to just run Get-Help DeployModules to retrieve the comment-based help.
Node
This refers to the server that the configuration will be applied against. This can be a single machine or multiple, based on how you build your configuration. In this tip we will focus on applying a configuration to multiple nodes in a dynamic fashion.
MOF File
Managed Object Format file are used to describe CIM classes. They are basically your configuration converted into a format that CIM will understand when the LCM applies it to the given node.

Import-DSCResource
This one is named like a cmdlet, but is referred to as a keyword in DSC. This keyword is used to import the resource(s) you are referencing in your configuration. It can only be used within the context of a configuration.
ConfigurationData
This is a built-in parameter of your configuration and is a hash table type. This parameter allows you to pass in a hash table of values that can be applied to a specific set of nodes, or all of them.
$AllNodes
This is a special variable that refers to the entire collection of nodes (AllNodes) in ConfigurationData. You can use filter methods introduced in PowerShell 4.0 against this object: Foreach() or Where().
$Node
Another special variable that refers to the entry in the AllNodes collection. You can use the same filter methods noted above on this object as well. The hash table you build for a node must contain a key named NodeName and after that can be any key/value pair you want. In my example above the "Features" key is one I made up.
Non-Node Data
You can include any data you may need for your configuration. If you have an external file that has data you need, you can pull that into your hash table and then have access to that for your configuration data.
There is one caveat to this in that your configuration data can be included in the same configuration script, or you can save the configuration data in a psd1 file. Use of the psd1 file requires that data be hard coded, it cannot be dynamic or have references to external data in it. Once you move to the file format the values have to be hard coded.
Local Configuration Manager (LCM)
The LCM is the engine of DSC, it runs on every target node and is responsible for getting the work done. When you build a configuration, and deploy it to a node, the LCM takes that MOF file and applies it to the target.
One special note to make on DSC and the LCM is that execution of your configuration is done in the context of the system account on a given target node. There are options to execute a configuration under another credential, but it takes some special considerations that are beyond what I can discuss directly in this tip.
InstanceName
This is used to uniquely identify the resource ID for each resource in the configuration. Not one you must worry about in the current versions of DSC; a default value is generated so you do not have to utilize this parameter.
DependsOn
If I have a configuration that I need to copy some files from a UNC path to a node, I first need to ensure the destination folder exist. The configuration you put in does not guarantee those operations will be performed. In this situation I would declare that the file copy DependsOn the folder creation, so that folder is created before I try to copy anything into it. You will declare this within your configuration code so use of this parameter is rarely needed.
PsDscRunAsCredential
As noted previously that the LCM runs under the context of the system account on a server, this parameter allows you to pass in a specific credential.
OutputPath
This will be the path the MOF files are generated in. If a path is not provided the MOF files will be created under the current script path.
ConfigurationData
The hash table of data you have defined to utilize within your configuration.
DSC Functions
The following functions are the main ones that you will need to get familiar with to test and deploy your configurations. These are functions within the PSDesiredStateConfiguration module. You can utilize Get-Help or Get-Command to get more details on the functions available and help for each one.
•	Start-DscConfiguration – This function applies the configuration to each specified node, pushes the MOF file in our scenario to the targeted servers.
•	Test-DscConfiguration – This function lets you test a given MOF file or configuration against a targeted node to find out if the given server matches your desired configuration or not.
Now, there are other functions included in the module, but the two above are the most commonly used when you are working with your configurations.



SQL Server any version from 2008 R2 to 2016 
    Single default instance
    Single named instance
    Cluster named instance, active passive, primary and secondary node

All features supported, SQLEngine, RS, AS, IS
Can configure all sql options
Dependencies - .net 3.5 and latest

NOTE: SSIDB not built in IS

TO DO:

Integration test with VRA
Knowledge share with team
Fully test updates
Always on
AG groups
Certificates



