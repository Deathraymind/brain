![[Pasted image 20260915191230.png]]
![[Pasted image 20260915191309.png]]
![[Pasted image 20260915191334.png]]
![[Pasted image 20260915191357.png]]

How to add a new vlan to openwrt with basic dhcp and trusted internet accsess. 

![[Pasted image 20260915192318.png]]

![[Pasted image 20260915192431.png]]
![[Pasted image 20260915192456.png]]
![[Pasted image 20260915192550.png]]
![[Pasted image 20260915192622.png]]
![[Pasted image 20260915192645.png]]
![[Pasted image 20260915192704.png]]
To add the vlan to a netgear switch login to the switches interface ip using Chromium NOT FIREFOX
![[Pasted image 20260916163711.png]]

Create the VLAN and add it like above

![[Pasted image 20260916163758.png]]
make all interface untagged on vlan 1 
![[Pasted image 20260916164312.png]]
then select the vlan you want acceisble to that port and tag it and select apply, you make tag any port with as many vlans as needed and it will act as a trunk port. Any device plugged into these will need to have a vlan interface created for it otherwise it will default to 1. 

Make sure that on the openwrt side that the interface that the switch is plugged into is also tagged with the vlans you want acsscible. 