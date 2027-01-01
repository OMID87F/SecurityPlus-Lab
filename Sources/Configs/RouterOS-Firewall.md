# 0
```sh
/system/identity
	set name=RouterOS-Firewall

/ip/service
	set ftp disabled=yes
	set telnet disabled=yes
	set www disabled=yes
	set api disabled=yes
	set api-ssl disabled=yes

/user/
	[admin@RouterOS-Firewall] > add name=omid password=omidpass group=full comment="Absolute Admin"
	[omid@RouterOS-Firewall] > remove admin


/interface/ethernet
	set [ find default-name=ether1 ] name="ether1 -> WAN"
	set [ find default-name=ether2 ] name="ether2 -> LAN"

/ip/dhcp-client
	add interface="ether1 -> WAN"

/interface/vlan
	add interface="ether2 -> LAN" name=Guests vlan-id=30
	add interface="ether2 -> LAN" name=Management vlan-id=99
	add interface="ether2 -> LAN" name=Servers vlan-id=10
	add interface="ether2 -> LAN" name=Staff vlan-id=20

/ip/address
	add address=10.0.99.1/28 interface=Management network=10.0.99.0
	add address=10.0.10.1/29 interface=Servers network=10.0.10.0
	add address=10.0.20.1/26 interface=Staff network=10.0.20.0
	add address=10.0.30.1/26 interface=Guests network=10.0.30.0

/ip/pool
	add name=dhcp_pool0 ranges=10.0.99.5-10.0.99.14
	add name=dhcp_pool1 ranges=10.0.20.2-10.0.20.62
	add name=dhcp_pool2 ranges=10.0.30.2-10.0.30.62
	
/ip/dhcp-server
	add address-pool=dhcp_pool0 interface=Management name=99
	add address-pool=dhcp_pool1 interface=Staff name=20
	add address-pool=dhcp_pool2 interface=Guests name=30
	
/ip/dhcp-server network
	add address=10.0.20.0/26 dns-server=8.8.8.8 gateway=10.0.20.1
	add address=10.0.30.0/26 dns-server=9.9.9.9 gateway=10.0.30.1
	add address=10.0.99.0/28 dns-server=1.1.1.1 gateway=10.0.99.1

```



# 2
```sh
#Statefull Firewall + Egress Filtering + Default Deny:
/ip/firewall/address-list
	add list=INTERNAL-NETWORKS address=10.0.10.0/29 comment="VLAN10-Server"
	add list=INTERNAL-NETWORKS address=10.0.20.0/27 comment="VLAN20-Staff"
	add list=INTERNAL-NETWORKS address=10.0.30.0/27 comment="VLAN30-Guest"
	add list=INTERNAL-NETWORKS address=10.0.99.0/28 comment="VLAN99-Management"
	add list=LAN-SUBNETS address=10.0.10.0/29
	add list=LAN-SUBNETS address=10.0.20.0/27
	add list=LAN-SUBNETS address=10.0.30.0/27
	add list=LAN-SUBNETS address=10.0.99.0/28
	
/ip/firewall/filter
	add chain=forward action=accept connection-state=established,related comment="Allow Established and Related"
	
	add chain=forward action=drop connection-state=invalid comment="Drop Invalid"
	
	add chain=forward action=accept src-address=10.0.99.0/28 dst-address-list=INTERNAL-NETWORKS comment="Admin to Internal Networks"
	
	add chain=forward action=accept src-address=10.0.20.0/27 dst-address=10.0.10.0/29 comment="Staff to Server"
	
	add chain=forward action=accept src-address-list=LAN-SUBNETS out-interface="ether1 -> WAN" protocol=udp dst-port=53 connection-state=new comment="Allow DNS UDP"
	
	add chain=forward action=accept src-address-list=LAN-SUBNETS out-interface="ether1 -> WAN" protocol=tcp dst-port=53 connection-state=new comment="Allow DNS TCP"
	
	add chain=forward action=accept src-address-list=LAN-SUBNETS out-interface="ether1 -> WAN" protocol=tcp dst-port=80,443 connection-state=new comment="Allow HTTP/HTTPS"
	
	add chain=forward action=accept src-address-list=LAN-SUBNETS out-interface="ether1 -> WAN" protocol=udp dst-port=443 connection-state=new comment="Allow QUIC"
	
	add chain=forward action=accept src-address-list=LAN-SUBNETS out-interface="ether1 -> WAN" protocol=udp dst-port=123 connection-state=new comment="Allow NTP"
	
	add chain=forward action=accept src-address-list=LAN-SUBNETS out-interface="ether1 -> WAN" protocol=icmp connection-state=new comment="Allow ICMP"
	
	add chain=forward action=drop comment="Default Deny Forward"

#NAT:
/ip/firewall/nat
	add chain=srcnat  src-address-list=LAN-SUBNETS out-interface="ether1 -> WAN" action=masquerade comment="NAT - LAN-SUNETS -> WAN"	

#Input chain hardening:
/ip/firewall/filter/
	add chain=input action=accept protocol=tcp port=8291,22 src-address=10.0.99.0/28
	
	add chain=input action=accept protocol=icmp comment="Accept ICMP from any"
	
	add chain=input action=accept protocol=udp port=67 src-address=10.0.20.0/27 comment="Accept DHCP requests form VLAN20"
	
	add chain=input action=accept protocol=udp port=67 src-address=10.0.30.0/27 comment="Accept DHCP requests form VLAN30"
	
	add chain=input action=accept connection-state=established,related src-address-list=LAN-SUBNETS comment="Accept established & related"

	add chain=input action=drop  connection-state=invalid comment="Drop invalid"
	
	add chain=input action=drop comment="Default Deny Input"
```



# 
```RouterOS

```