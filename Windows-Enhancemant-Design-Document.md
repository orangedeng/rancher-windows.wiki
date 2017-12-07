
## Target

* Support container networking across hosts.
* Support metadata service and DNS service.
* Download all the executable resource from the rancher server.
* Adding Host Labels & Specify the Agent IP of Windows Host.

## Rancher Disabled Feature list on Windows Environment 

The following features is still not available.

* Stack
	* Add load balancer 
* Service 
	* Volume 
	* Network
		* Requested IP
		* Retain IP 
		* Resolving Servers 
		* Search Domains 
	* Security/Host **[Different Features from Docker for Linux]**
	* Healthcheck 
* Host
	* Add Host
		* Machine drivers 
* API
	* Webhook 
* Infrastructure Service
	* Healthcheck 
	* Scheduler 
	* CNI 

## Network Model for Windows Environment
Use Per-host-subnet as following network model.

![image](https://github.com/orangedeng/rancher-windows/raw/master/per-host-subnet.jpg)

It needs two NICs for this network model. One is for NAT, all the traffic will be SNAT when coming out of this NIC. One is for route, all the traffic between containers on different hosts will though this NIC.

## Required labels When Adding Windows Host
Because we are using specific network model, we will need additional labels:

* `io.rancher.network.per_host_subnet.subnet` : For setting up subnet in Host.
* `io.rancher.network.per_host_subnet.router_ip` : For indentifying the host-gw router adapter. The router rules for each host will be configured on this IP.