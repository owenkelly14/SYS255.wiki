

DHCP Post Configuration Wizard


Setting the user to authorize DHCP is the AD DS


to get into power shell you just need to type powershell in the terminal


verify that the DHCP server is authorized in Active Directory

Get-DhcpServerInDC


Make a new IPv4 Scope
Add-DhcpServerv4Scope -Name "work stations" -StartRange 10.10.5.150 -EndRange 10.10.5.175 -SubnetMask 255.255.255.0


Get-DhcpServerv4Scope -ComputerName "fs01-owen"


add the DHCP feature to get the DHCP GUI
Make sure its installed on the correct box. I installed it on fs01-owen the first time and that didn't do anything because fs is a command-line interface so I can't access a GUI.

now the DHCP tool is there

Configure DHCP on fs01-owen
add fs01-owen as the new server

