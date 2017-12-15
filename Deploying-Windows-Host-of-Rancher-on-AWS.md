## Requirement

* Host
	* At least 1 core cpu
	* At least 2GB memory (At least 1GB if using nano server)
	* System OS: Windows Server 2016
	* Windows Feature `RemoteAccess` and `Routing` installed
	* Two NIC with network connected
* Docker 
	* Version >= Docker-EE 17.06
* Rancher
	* Rancher Version >= 1.16.13-rc3

## Steps to Create Rancher Windows Environment on AWS

1. Create a VPC
2. Create 2 subnet in this VPC. In the following steps, we can them as subnet A and subnet B.
3. Start a new instance of Rancher Server with subnet A. Run Rancher server and add a Windows environment.
4. Create a new instance of Windows with subnet A. Wait for success and log in it with Remote Desktop. Subnet will have a public IP for internet.
5. Add a new network interface in subnet B. Attach it into the Windows instance we just create.
6. We can see two network interfaces with `ipconfig` and two IPs on them.
7. Because Only one public IP can be assigned to an instance, we need to set the default route on the interface that has public IP. In this case, we need to use the interface from subnet A as default route interface. Use `get-netadapter` to find out the subnet A's and subnet B's interface indexs. 
8. Set static ip of subnet B instead of DHCP. It will ensure that the route metric of subnet B will be greater than subnet B's.
```
$ip=Get-NetIPAddress -ipaddress <subnet-B-ipaddress>
set-NetIPInterface -ifIndex $ip.ifindex -AddressFamily $ip.addressfamily -Dhcp Disabled
Remove-NetIPAddress -ifIndex $ip.ifIndex -AddressFamily $ip.AddressFamily -Confirm:$false
$ip | New-NetIPAddress
```
9. Following the guide from `Add host` page.
	* Install latest version of Windows.
	* Install Windows features of `RemoteAccess` and `Routing`.
	* This two installations require to restart your Windows host.
	* Set the subnet you what to set to this Windows instance.
	* Set the route ip for this instance. In this case, you need to set the IP of subnet B.
	* Optional Set Agent IP
	* Optional Set labels of host
	* Click copy and run the powershell commands in Windows host.
10. After a while, this host will be shown in hosts page.
11. Metadata and DNS service will run on it automatically.

**Play attention to following things:**

1. Setp 8 will be required after you restart the windows host. That is the side effect of two network interfaces attached in one instance.
2. After the host is ready, you will need to check the agent and per-host-subnet service with following powershell command in Windows host. `Get-service rancher-agent` and `Get-service rancher-per-host-subnet`
3. Check for docker network has been set up `docekr network inspect transparent`.
4. Check for the IP of transparent NIC with `ipconfig`. The IP of transparent NIC should be in the host subnet.
5. Check for the metadata route in the host with this powershell command `get-netroute 169.254.169.250/32`. This route will be on transparent NIC.
6. Check for nat setting with `netsh routing ip nat show interface`. It should including all the physical network adapter you have.


## Steps to Remove Windows Hosts.

1. Deacitvate and delete the host in Rancher UI.
2. Run following commands to unreigster services and stop them in windows.
```
& "c:\program files\rancher\agent.exe --unregister-service"
& "c:\program files\rancher\per-host-subnet.exe --unregister-service"
stop-service rancher-agent
stop-service rancher-per-host-subnet
```
3. Remove containers in transparent network.
4. Remove transparent network in docker with docker command `docker network rm transparent`.
5. Use `devcon.exe` to uninstall virtual NIC. `& "c:\program files\rancher\devcon.exe remove *MSLOOP"`
6. Remove rancher folders. 
```
rm "c:\program files\rancher"
rm "c:\programdata\rancher"
```
