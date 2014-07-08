Group Policy is a technology that allows organisations to centrally manage and configure all Windows Based computers. Group Policy is applied via Group Policy Objects (GPOs). These are applied directly to an <abbr title="Essentially a Folder">Organisational Unit (OU)</abbr> in '''Active Directory'''. You can further customise how group policy is applied in the gpos filtering (apply to individual users, groups or computers).

GPOs can be edited and assigned either on Domain Controllers or PCs with a Group Policy Editor installed, if you are editing GPOs on the domain.

==Policy Definition Locations==
===Local Computer===
If the computer is not on a domain (or it is but you only want to install the gpo locally), to install the gpo, place the admx / adml into:
 C:\Windows\PolicyDefinitions
 C:\Windows\PolicyDefinitions\en-US

The local policy should be available immediately to the local machine

Domain Policy (Group Policy created on the Domain level) will always be applied in preference of the local policy.

===Domain Computer===
All '''Domain Controllers''' are Group Policy Servers. You can connect to any Domain Controller and edit/view Group Policy. 

To install a group policy into a domain, place the admx and adml into 
 \\domain.local\SYSVOL\<domain name>\Policies\PolicyDefinitions
 \\domain.local\SYSVOL\<domain name>\Policies\PolicyDefinitions\en-US

The domain policy may take some time to affect your client computers. The Group Policy client operates on a "pull" model - every so often (a randomized delay of between 60 and 120 minutes, although this offset is configurable via Group Policy) it will collect the list of GPOs appropriate to the machine and logged on user (if any). The Group Policy client will then apply those GPOs which will thereafter affect the behaviour of policy-enabled operating system components.

A Windows Client can be forced to update its group policy with the following command:
 gpupdate /force