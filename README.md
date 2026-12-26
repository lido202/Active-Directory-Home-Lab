Active Directory & Windows Server 2025 Home Lab
I built this personal virtual lab to develop hands-on IT support, systems administration, identity management, network troubleshooting, and security skills. The project simulates a small organization with departmental users, security groups, shared resources, and centralized Windows policies.
Lab environment
Component	Configuration
Virtualization	Oracle VirtualBox
Domain controller	Windows Server 2025 (DC01)
Client	Windows 11
Current domain	homelab.com
NetBIOS name	HOMELAB
Host-only network	192.168.56.0/24
DC01 host-only IP	192.168.56.10
Windows 11 host-only IP at time of testing	192.168.56.20
DNS server configured on client	192.168.56.10
This is a personal learning environment using fictional accounts, not a production network. Selected screenshots are shown in project order; some were taken during different stages of the lab.
Project walkthrough: 20 screenshots
Lab infrastructure and domain services
01. VirtualBox lab environment
I created separate Windows Server 2025 and Windows 11 virtual machines using Oracle VirtualBox. The server VM is configured with 8 GB RAM, two virtual processors, and a NAT adapter. This screenshot establishes the virtual lab infrastructure before the guests are started.
![VirtualBox lab environment](screenshots/01_VirtualBox_Lab_Environment.png)
02. Active Directory Domain Services installation
I installed the Active Directory Domain Services (AD DS) role on DC01 through Server Manager. The installation succeeded, and Server Manager prompted me to promote the server to a domain controller. Installing the role prepares the server for centralized identity and directory services.
![Active Directory Domain Services installation](screenshots/02_AD_DS_Role_Installation_Success.png)
03. Domain controller and IP verification
I verified that Server Manager identifies the server as DC01 in the homelab.com domain. Ethernet 2 displays the lab address 192.168.56.10, confirming the later domain and host-only network configuration.
![Domain controller and IP verification](screenshots/03_DC01_Domain_And_IP_Verification.png)
Networking and DNS troubleshooting
04. Windows 11 client network configuration
I configured the Windows 11 host-only adapter with the static IPv4 address 192.168.56.20, subnet mask 255.255.255.0, and preferred DNS server 192.168.56.10. The client uses DC01 to resolve internal domain names and reach Active Directory services.
![Windows 11 client network configuration](screenshots/04_Windows11_Static_IP_And_DNS.png)
05. DNS connectivity and name resolution
I verified TCP connectivity to DNS port 53 on DC01 and successfully queried dc01.homelab.com using Resolve-DnsName and nslookup. The results returned both the host-only address and a NAT address. Although nslookup labeled the responding DNS server Unknown, it still returned answers; this is an observation for follow-up, not proof of a DNS failure. This screenshot does not isolate UDP transport.
![DNS connectivity and name resolution](screenshots/05_DNS_Connectivity_And_Resolution.png)
Active Directory user and group management
06. Department organizational units (OUs)
I created organizational units for IT, HR, Finance, Sales, and Workstations in Active Directory Users and Computers. This structure simulates a small organization and allows policies and directory management to be targeted appropriately.
![Department organizational units (OUs)](screenshots/06_Department_Organizational_Units.png)
07. User and security group membership
I created a fictional Lab User and added the account to the IT Support security group. The Members tab verifies the assignment. Managing access through security groups makes permissions easier to administer than assigning them individually.
![User and security group membership](screenshots/07_IT_Support_Group_Membership.png)
Departmental file sharing and access control
08. Department network share
I created departmental folders on DC01 and configured the Finance network share. The Sharing tab confirms the path \DC01\Finance. This screenshot verifies the shared resource, not the individual share-permission entries or successful client access.
![Department network share](screenshots/08_Finance_Network_Share.png)
09. HR folder NTFS permissions
I reviewed the security entries for C:\SharedFolders\HR, which lists SYSTEM, HR-Staff, and Administrators. The selected SYSTEM entry has Full Control. This demonstrates the group-based permissions structure; a separate screenshot with HR-Staff selected would verify its configured Modify permission.
![HR folder NTFS permissions](screenshots/09_HR_NTFS_Access_Control.png)
10. Authorized access test
While testing as the authorized HR employee, I accessed the HR subfolder over the network and created the HR_Test text document. This records successful write access during the test. The breadcrumb shows an HR subfolder inside the original HR share; the final direct share path should be checked before repeating the test.
![Authorized access test](screenshots/10_HR_Authorized_File_Access.png)
11. Unauthorized access test
I tested access to the HR share with a user from another department. Windows denied access to \DC01\HR, showing that the user in this test did not have the required permissions. This demonstrates testing the principle of least privilege, not a complete audit of all departmental shares.
![Unauthorized access test](screenshots/11_HR_Unauthorized_Access_Denied.png)
Group Policy and automatic drive mapping
12. Linking Group Policy objects to HR
I created separate HR policies for Control Panel restrictions and network drive mapping, then linked both to the HR OU. The console shows that both links are enabled. This demonstrates applying user policies to a specific department rather than making unnecessary changes across the domain.
![Linking Group Policy objects to HR](screenshots/12_HR_Organizational_Unit_GPO_Links.png)
13. Configuring a user restriction policy
I enabled Prohibit access to Control Panel and PC settings in the HR Control Panel Restriction GPO under User Configuration > Policies > Administrative Templates > Control Panel. This is an example of centrally administering Windows settings for the targeted HR users.
![Configuring a user restriction policy](screenshots/13_Control_Panel_Restriction_Configured.png)
14. Refreshing Group Policy on the client
On Windows 11, I ran gpupdate /force while using the fictional HR employee account. Both the computer and user policy updates completed successfully, confirming that policy processing finished. I then tested the individual restriction rather than relying on the refresh message alone.
![Refreshing Group Policy on the client](screenshots/14_Group_Policy_Refresh_Success.png)
15. Verifying the Control Panel restriction
After the policy refresh, I attempted to open Control Panel on Windows 11 as the HR test account. Windows displayed an administrator restriction message. This confirms the functional outcome of the Group Policy exercise.
![Verifying the Control Panel restriction](screenshots/15_Control_Panel_Restriction_Verified.png)
16. Automatic network drive mapping
I used Group Policy Preferences under User Configuration > Preferences > Windows Settings > Drive Maps to configure H: with the Update action and the UNC path \DC01\HR. The configuration automates access to departmental resources. The screenshot shows the GPO mapping entry; client-side H: and final IT drive verification are separate checks.
![Automatic network drive mapping](screenshots/16_HR_Automatic_Drive_Mapping.png)
Account lockout and security log investigation
17. Configuring the account lockout policy
I configured a domain-level lab policy with a threshold of five invalid sign-in attempts, a 15-minute lockout duration, and a 15-minute counter-reset interval. Administrator lockout was enabled in the editor, but I tested with a regular fictional account, not the administrator. These settings are for this controlled lab exercise.
![Configuring the account lockout policy](screenshots/17_Account_Lockout_Policy_Configured.png)
18. Verifying the effective lockout policy
I used Get-ADDefaultDomainPasswordPolicy in PowerShell to verify the actual domain policy. The output confirms LockoutThreshold 5, LockoutDuration 00:15:00, and LockoutObservationWindow 00:15:00. This is evidence of effective settings, not simply what was configured in the editor.
![Verifying the effective lockout policy](screenshots/18_Effective_Account_Lockout_Policy.png)
19. Reproducing the account lockout
I used the fictional HR employee account to reproduce an account lockout by intentionally entering incorrect credentials in the personal lab. Windows displayed the locked-account message. This verifies the expected security behavior and establishes the symptom a Help Desk technician would investigate.
![Reproducing the account lockout](screenshots/19_Account_Lockout_Verified.png)
20. Investigating account lockout in Event Viewer
I filtered the domain controller's Security log for Event ID 4740. The matching event identifies the fictional account sjohnson and the caller computer associated with the lockout. Reviewing security logs helps IT Support and security teams correlate the affected account and source workstation during troubleshooting.
![Investigating account lockout in Event Viewer](screenshots/20_Security_Event_4740_Investigation.png)
Hands-on troubleshooting results
Diagnosed external DNS resolution during a domain join and corrected client DNS configuration. Subsequently joined Windows 11 to the domain and verified a regular domain-user login.
Tested departmental access control using a fictional authorized HR employee and a user who was denied access.
Configured an HR Control Panel restriction and confirmed it blocked the application after a policy refresh.
Investigated a missing automatic IT network drive using `gpresult`, `net use`, manual path tests, and Group Policy Drive Maps Event 4098. Manual connectivity worked; the exact cause and final automatic I: mapping evidence are not conclusively established.
Reviewed a conflict in account lockout policies, checked the GPO link order, refreshed policy, verified the effective domain values in PowerShell, reproduced a lockout, and identified the security event in Event Viewer.
Help Desk documentation (simulated cases)
The following are practice case records written from my lab troubleshooting. I have not yet built a separate ticketing-system lab, and these are not production tickets.
HD-001 — Account lockout
HD-002 — Missing mapped network drive
Verification and next steps
Confirm that the HR share directly targets C:\SharedFolders\HR. The initial share and its test file show an HR subfolder within a parent share; the selected images document that test, not final verification for every share.
Capture a current client domain-membership screen or `whoami` for a fictional domain account, and client-side mapped-drive and post-unlock login verification.
Build a dedicated ticketing-system lab and document its workflow separately.
Technical skills
Windows Server administration · Oracle VirtualBox · Active Directory Domain Services · DNS and TCP/IP · Organizational units · Account provisioning · Security groups · SMB file sharing · NTFS permissions · Group Policy · PowerShell · Event Viewer · IT support troubleshooting · Technical documentation
