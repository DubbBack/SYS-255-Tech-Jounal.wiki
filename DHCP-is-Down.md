Setting up DHCP on AD:
1. In server manager add roles and features
2. Roles and Features wizard FS01-(fname) > Role = DHCP Server > Features = DHCP Server Tools (Path: Remote Server Addministration Tools/Role Administration tools) > Install

Setting the scope on the DHCP Server:
1. on fs01 enter powershell and add a new scope via the command: 
2. Add-DhcpServerv4Scope -Name "Scope[10.0.5.0]LAN" -StartRange 10.0.5.150 -EndRange 10.0.5.175 -SubnetMask 255.255.255.0 -State Active

Leasing new ip on WKS01:
In cmd line on wks01 enter 
1. ipconfig /release 
2. ipconfig /renew

Checking new lease assignment on fs01:
* Type Get-DhcpServerv4Lease -ScopeID 10.0.5.0
