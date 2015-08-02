Welcome to the labbuildr wiki!

Find all Necessairy Information on the next Pages.

#Requirements#

Make sure Powershell is 3 or greater and executionpolicy is unrestricted / bypass
WIndows Management Framework4 with Powershell 4 ( Requires also .Net 4,5 )
http://www.microsoft.com/en-US/download/details.aspx?id=40855
.Net 4.5
http://www.microsoft.com/en-us/download/details.aspx?id=30653
#Installation#
1. Download labbuildr AND the vmxtoolkit from https://community.emc.com/blogs/bottk/2015/03/30/labbuildrbeta
( you may  have to unblock the files after download, Right click and select  unblock )
2. Extract labbuildr to where you want ( eg x:\labbuildr4) ( or your labbuildr dir )
3. Extract vmxtoolkit to that folder, eg x:\labbuildr4\vmxtoolkit ( or your labbuildr dir )
4. If Upgrading, move content from your sources.vhd for a sources folder of your choice ( eg external vhd\sources )
5. Extract a Master to labbuildr4 ( https://my.syncplicity.com/share/tera6jiehfvcrgi/2012R2FallUpdate )
6. Open a powershell
7. Cd to  labbuildr4
8. Run profile.ps1
9. Run build-lab -createshortcut
10. Run build-lab.ps1 –update
11. Run build-lab –dconly  –savedefaults –sourcedir –verbose
12. At pause, ctrl-c.
13. Examine your defaults.xml
14. Run your desired build …