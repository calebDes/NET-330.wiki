configure NAT-PAt

define inside/outside IPs

set defualt route example:ip route 0.0.0.0 0.0.0.0 30.0.0.2

create address pool example: R1(config)#ip nat pool test 30.0.0.120 30.0.0.120 netmask 255.0.0.0

create access list example: R1(config)#access-list 1 permit 192.168.0.0 0.0.0.255

assign pool and access rule example: R1(config)#ip nat inside source list 1 pool test overload

show ip nat translations