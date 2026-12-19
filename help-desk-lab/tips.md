shutdown /?
shutdown -i
shutdown -r -> reiniciar

Nombre del server: 	BA-DC01 (Buenos Aires - Domain Controller 01)


BA-01	-> intune
		-> win11

C:\Users\Administrator>whoami
felipe\administrator -> domain controller


C:\Users\Administrator>net user administrator /domain
User name                    Administrator
Full Name
Comment                      Built-in account for administering the computer/domain
User's comment
Country/region code          000 (System Default)
Account active               Yes
Account expires              Never

Password last set            19/12/2026 17:03:51
Password expires             Never
Password changeable          20/12/2026 17:03:51
Password required            Yes
User may change password     Yes

Workstations allowed         All
Logon script
User profile
Home directory
Last logon                   19/12/2026 18:03:06

Logon hours allowed          All

Local Group Memberships      *Administrators
Global Group memberships     *Group Policy Creator *Enterprise Admins
                             *Domain Admins        *Domain Users
                             *Schema Admins
The command completed successfully.


C:\Users\Administrator>systeminfo

Host Name:                 BA-DC01
OS Name:                   Microsoft Windows Server 2022 Standard Evaluation
OS Version:                10.0.20348 N/A Build 20348
OS Manufacturer:           Microsoft Corporation
OS Configuration:          Primary Domain Controller
OS Build Type:             Multiprocessor Free
Registered Owner:          Windows User
Registered Organization:
Product ID:                00454-40000-00001-AA963
Original Install Date:     19/12/2026, 17:03:51
System Boot Time:          19/12/2026, 18:00:16
System Manufacturer:       innotek GmbH
System Model:              VirtualBox
System Type:               x64-based PC
Processor(s):              1 Processor(s) Installed.
                           [01]: Intel64 Family 6 Model 60 Stepping 3 GenuineIntel ~3398 Mhz
BIOS Version:              innotek GmbH VirtualBox, 1/12/2006
Windows Directory:         C:\Windows
System Directory:          C:\Windows\system32
Boot Device:               \Device\HarddiskVolume1
System Locale:             en-us;English (United States)
Input Locale:              es-mx;Spanish (Mexico)
Time Zone:                 (UTC-03:00) City of Buenos Aires
Total Physical Memory:     4.096 MB
Available Physical Memory: 2.546 MB
Virtual Memory: Max Size:  5.504 MB
Virtual Memory: Available: 4.118 MB
Virtual Memory: In Use:    1.386 MB
Page File Location(s):     C:\pagefile.sys
Domain:                    felipe.com
Logon Server:              \\BA-DC01
Hotfix(s):                 3 Hotfix(s) Installed.
                           [01]: KB5008882
                           [02]: KB5011497
                           [03]: KB5010523
Network Card(s):           1 NIC(s) Installed.
                           [01]: Intel(R) PRO/1000 MT Desktop Adapter
                                 Connection Name: Ethernet
                                 DHCP Enabled:    Yes
                                 DHCP Server:     10.0.2.2
                                 IP address(es)
                                 [01]: 10.0.2.15
                                 [02]: fe80::b902:901b:f16:a70f
                                 [03]: fd17:625c:f037:2:b902:901b:f16:a70f
Hyper-V Requirements:      A hypervisor has been detected. Features required for Hyper-V will not be displayed.

Al crear un nuevo usuario en tools-> ADU and Computers -> cd -> users ()->new -> user

C:\Users\Administrator>net user marc /domain
User name                    Marc
Full Name                    Marc
Comment
User's comment
Country/region code          000 (System Default)
Account active               Yes
Account expires              Never

Password last set            19/12/2026 18:49:01
Password expires             30/1/2027 18:49:01
Password changeable          20/12/2026 18:49:01
Password required            Yes
User may change password     Yes

Workstations allowed         All
Logon script
User profile
Home directory
Last logon                   Never

Logon hours allowed          All

Local Group Memberships
Global Group memberships     *Domain Users
The command completed successfully.



