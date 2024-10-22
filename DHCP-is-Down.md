Setting up DHCP on AD:

Step1 - In server manager add roles and features

Step2 - Roles and Features wizard FS01-(fname) > Role = DHCP Server > Features = DHCP Server Tools (Path: Remote Server Addministration Tools/Role Administration tools) > Install

Setting the scope on the DHCP Server:
- on fs01 enter powershell and andd a new scope via the command: 
- Add-DhcpServerv4Scope -Name "Scope[10.0.5.0]LAN" -StartRange 10.0.5.150 -EndRange 10.0.5.175 -SubnetMask 255.255.255.0 -State Active

Leasing new ip on WKS01:
- in cmd line on wks01