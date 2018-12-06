Welcome to the PS_Scripts_versions wiki!


DSC 

Desired State Configuration for SQL Server builds. The following builds are supported

Background:
Part of DMTF - Distributed management task force, standard for management and interoperability of infrastructure, supported by HO, Dell, Vmware, Intel, Netapp plus others
Standards include CIM - common information model, extensible schema that defines a common set of objects (such as storage or computers)  
WS-MAN- Web services management, gives interoperability between managed resources and applications, identifies a core set of specifications and usage requirements to a common set of operations for all systems management. - this in fact use WinRM

SQL Server any version from 2008r2 to 2016 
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



