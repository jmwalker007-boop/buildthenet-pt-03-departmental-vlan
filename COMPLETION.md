# Departmental VLAN Network

BuildTheNet · Verified

Created three VLANs with meaningful names for three departments.

## Objective

Create three VLANs with meaningful names for three departments.
Assign access ports to the right VLAN on both switches.
Trunk the inter-switch link and carry all three VLANs.
Set a non-default native VLAN on the trunk.

## Starting state

Pemberton Logistics shares one wiring closet between Sales, Engineering and HR, and HR has asked why payroll broadcasts reach every desk. Split the two floor switches into three named VLANs, put each department's ports in its own, and carry all three between the switches.

## Commands and actions

    Router-1> enable
    Router-1# show interfaces
    Router-1# show vlan brief
    Switch-1> enable
    Switch-1# configure terminal
    Switch-1(config)# vlan10
    Switch-1(config)# vlan 10
    Switch-1(config-vlan)# name slaes
    Switch-1(config-vlan)# name sales
    Switch-1(config)# vlan 20
    Switch-1(config-vlan)# name Engineering
    Switch-1(config)# vlan 30
    Switch-1(config-vlan)# Name HR
    Switch-1(config-vlan)# exit
    Switch-1> enable
    Switch-1# interface fastthernet0/1
    Switch-1# configure terminal
    Switch-1(config)# interface fastethernet0/1
    Switch-1(config-if)# switchport mode access
    Switch-1(config-if)# switchport vlan 10
    Switch-1(config-if)# switchport mode access
    Switch-1(config-if)# switchport vlan 20
    Switch-1(config-if)# switchport mode access
    Switch-1(config-if)# switchport vlan 30
    Switch-1(config-if)# exit
    Switch-1> enable
    Switch-1# configure terminal
    Switch-1(config)# interface FastEthernet0/1
    Switch-1(config-if)# switchport mode access
    Switch-1(config-if)# switchport access vlan 10
    Switch-1(config-if)# interface FastEthernet0/2
    Switch-1(config-if)# switchport mode access
    Switch-1(config-if)# switchport access vlan 20
    Switch-1(config-if)# interface FastEthernet0/3
    Switch-1(config-if)# switchport mode access
    Switch-1(config-if)# switchport access vlan 30
    Switch-1(config-if)# exit
    Switch-1> enable
    Switch-1# configure terminal
    Switch-1(config)# interface fastethernet0/24
    Switch-1(config-if)# switchport mode trunk
    Switch-1(config-if)# switchport allowed vlan 10,20,30
    Switch-1(config-if)# end
    Switch-1# write memory
    Switch-1> nable
    Switch-1> configure terminal
    Switch-1> vlan 10
    Switch-1> name Sales
    Switch-1> vlan 20
    Switch-1> name Engineering
    Switch-1> vlan 30
    Switch-1> name HR
    Switch-1> exit
    Switch-1> show vlan brief
    Switch-1> enable
    Switch-1# onfigure terminal
    Switch-1# interface FastEthernet0/3
    Switch-1(config-if)# no switchport access vlan
    Switch-1(config-if)# switchport mode trunk
    Switch-1(config-if)# switchport trunk allowed vlan 10,20,30
    Switch-1(config-if)# end
    Switch-1# write memory
    Switch-1# configure terminal
    Switch-1(config)# interface FastEthernet0/3
    Switch-1(config-if)# no switchport access vlan
    Switch-1(config-if)# switchport mode trunk
    Switch-1(config-if)# switchport trunk allowed vlan 10,20,30
    Switch-1(config-if)# end
    Switch-1# write memory
    Switch-1> enable
    Switch-1# configure terminal
    Switch-1(config)# interface FastEthernet0/24
    Switch-1(config-if)# switchport mode trunk
    Switch-1(config-if)# switchport trunk allowed vlan 10,20,30
    Switch-1(config-if)# end
    Switch-1# write memory
    Switch-1> enable
    Switch-1# configure terminal
    Switch-1(config)# interface FastEthernet0/3
    Switch-1(config-if)# no switchport access vlan
    Switch-1(config-if)# switchport mode trunk
    Switch-1(config-if)# switchport trunk allowed vlan 10,20,30
    Switch-1(config-if)# no shutdown
    Switch-1(config-if)# end
    Switch-1> enable
    Switch-1# configure terminal
    Switch-1(config)# vlan 10
    Switch-1(config-vlan)# name Sales
    Switch-1(config)# vlan 20
    Switch-1(config-vlan)# name Engineering
    Switch-1(config)# vlan 30
    Switch-1(config-vlan)# name HR
    Switch-1(config-vlan)# exit
    Switch-1(config)# interface FastEthernet0/1
    Switch-1(config-if)# switchport mode access
    Switch-1(config-if)# switchport access vlan 10
    Switch-1(config-if)# no shutdown
    Switch-1(config-if)# interface FastEthernet0/2
    Switch-1(config-if)# switchport mode access
    Switch-1(config-if)# switchport access vlan 20
    Switch-1(config-if)# no shutdown
    Switch-1(config-if)# interface FastEthernet0/5
    Switch-1(config-if)# switchport mode access
    Switch-1(config-if)# switchport access vlan 30
    Switch-1(config-if)# no shutdown
    Switch-1(config-if)# end
    Switch-1# write memory
    Switch-1# enable 
    Switch-1# show vlan brief
    Switch-1# show interfaces
    Switch-1> enable
    Switch-1# configure terminal
    Switch-1(config)# interface FastEthernet0/3
    Switch-1(config-if)# no switchport access vlan
    Switch-1(config-if)# switchport mode trunk
    Switch-1(config-if)# switchport trunk allowed vlan 10,20,30
    Switch-1(config-if)# end
    Switch-1# write memory
    Switch-1> enable
    Switch-1# configure terminal
    Switch-1(config)# interface FastEthernet0/4
    Switch-1(config-if)# switchport mode access
    Switch-1(config-if)# switchport access vlan 30
    Switch-1(config-if)# no shutdown
    Switch-1(config-if)# end
    Switch-1# write memory
    Switch-1> enable
    Switch-1# configure terminal
    Switch-1(config)# interface FastEthernet0/1
    Switch-1(config-if)# switchport mode access
    Switch-1(config-if)# switchport access vlan 10
    Switch-1(config-if)# interface FastEthernet0/2
    Switch-1(config-if)# switchport mode access
    Switch-1(config-if)# switchport access vlan 20
    Switch-1(config-if)# interface FastEthernet0/4
    Switch-1(config-if)# switchport mode access
    Switch-1(config-if)# switchport access vlan 30
    Switch-1(config-if)# end
    Switch-1# write memory
    Switch-1> enable
    Switch-1# configure terminal
    Switch-1(config)# interface range FastEthernet0/6 - 24
    Switch-1(config-if)# shutdown
    Switch-1(config-if)# exit
    Switch-1(config)# interface range GigabitEthernet0/1 - 2
    Switch-1(config-if)# shutdown
    Switch-1(config-if)# end
    Switch-1# write memory
    Switch-1# nable
    Switch-1# configure terminal
    Switch-1(config)# no vlan 4-9
    Switch-1(config)# no vlan 11-19
    Switch-1(config)# no vlan 21-27
    Switch-1(config)# end
    Switch-1# write memory
    Switch-1> enable
    Switch-1# onfigure terminal
    Switch-1# interface range FastEthernet0/6 - 24
    Switch-1(config-if)# shutdown
    Switch-1(config-if)# exit
    Switch-1(config)# interface range GigabitEthernet0/1 - 2
    Switch-1(config-if)# shutdown
    Switch-1(config-if)# end
    Switch-1# write memory
    Switch-1> nable
    Switch-1> configure terminal
    Switch-1> interface FastEthernet0/6
    Switch-1> switchport mode access
    Switch-1> switchport access vlan 30
    Switch-1> no shutdown
    Switch-1> end
    Switch-1# write memory
    Switch-1# enable
    Switch-1# nable
    Switch-1# configure terminal
    Switch-1(config)# interface FastEthernet0/6
    Switch-1(config-if)# switchport mode access
    Switch-1(config-if)# switchport access vlan 30
    Switch-1(config-if)# no shutdown
    Switch-1(config-if)# end
    Switch-1# write memory
    Switch-1> enable
    Switch-1# configure terminal
    Switch-1(config)# interface range FastEthernet0/4 - 6
    Switch-1(config-if)# shutdown
    Switch-1(config-if)# end
    Switch-1# write memory
    Switch-1> enable
    Switch-1# config terminal
    Switch-1(config)# switchport mode trunk
    Switch-1(config)# switchport trunk
    Switch-1(config)# switchport trunk check allowed list
    Switch-1(config)# end
    Switch-1# enable
    Switch-1# congif terminal
    Switch-1# switchport mode trunk
    Switch-1# switchport switchport allowed vlan 10,20,30
    Switch-1# switchport trunk allowed vlan 10,20,30
    Switch-1> enable
    Switch-1# configure interface
    Switch-1# configure termonal
    Switch-1# exit
    Switch-1> end
    Switch-1# enable
    Switch-1# config terminal
    Switch-1(config)# interface fastethernet0/3
    Switch-1(config-if)# no switchport access vlan
    Switch-1(config)# switchmodeport trunk
    Switch-1(config)# switchport mode trunk
    Switch-1(config)# switchport mode trunk
    Switch-1(config)# switchport trunk allowed vlan 10,20,30
    Switch-1(config)# no shutdown
    Switch-1(config)# end
    Switch-1# show interface trunk
    Switch-1> write memory
    Switch-1> enable cdp neighbors
    Switch-1# show cdp neighbors
    Switch-1> enable
    Switch-1# configure terminal
    Switch-1(config)# interface FastEthernet0/2
    Switch-1(config-if)# no switchport access vlan
    Switch-1(config-if)# switchport mode trunk
    Switch-1(config-if)# switchport trunk allowed vlan 10,20,30
    Switch-1(config-if)# end
    Switch-1# write memory
    Switch-1# enable
    Switch-1# configure terminal
    Switch-1(config)# interface FastEthernet0/5
    Switch-1(config-if)# switchport mode access
    Switch-1(config-if)# switchport access vlan 20
    Switch-1(config-if)# end
    Switch-1> enable
    Switch-1# configure terminal
    Switch-1(config)# no vlan 2
    Switch-1(config)# end
    Switch-1# write memory
    Switch-1# enable
    Switch-1# configure terminal
    Switch-1(config)# interface FastEthernet0/3
    Switch-1(config-if)# switchport trunk allowed vlan add 2
    Switch-1(config-if)# end
    Switch-1# write memory
    Switch-1> show vlan brief
    Switch-1> enable
    Switch-1# configure terminal
    Switch-1(config)# interface FastEthernet0/6
    Switch-1(config-if)# switchport mode access
    Switch-1(config-if)# switchport access vlan 10
    Switch-1(config-if)# no shutdown
    Switch-1(config-if)# exit
    Switch-1(config)# no vlan 11
    Switch-1(config)# no vlan 12
    Switch-1(config)# no vlan 13
    Switch-1(config)# no vlan 21
    Switch-1(config)# no vlan 28
    Switch-1(config)# no vlan 29
    Switch-1(config)# no vlan 31
    Switch-1(config)# no vlan 120
    Switch-1(config)# no vlan 130
    Switch-1(config)# no vlan 301
    Switch-1(config)# end
    Switch-1# write memory
    Switch-1> enable
    Switch-1# configure terminal
    Switch-1(config)# vlan 99
    Switch-1(config-vlan)# name Native
    Switch-1(config-vlan)# exit
    Switch-1(config)# interface FastEthernet0/3
    Switch-1(config-if)# switchport trunk native vlan 99
    Switch-1(config-if)# switchport trunk allowed vlan add 99
    Switch-1(config-if)# end
    Switch-1# write memory
    Switch-1> configure terminal
    Switch-1> interface FastEthernet0/2
    Switch-1> switchport trunk native vlan 99
    Switch-1> switchport trunk allowed vlan add 99
    Switch-1> end
    Switch-1# write memory
    Switch-1# enable
    Switch-1# configure terminal
    Switch-1(config)# interface FastEthernet0/2
    Switch-1(config-if)# switchport trunk native vlan 99
    Switch-1(config-if)# switchport trunk allowed vlan add 99
    Switch-1(config-if)# end
    Switch-1# write memory
    Switch-2> enble
    Switch-2> enable
    Switch-2# cinfigure terminal
    Switch-2# configure terminal
    Switch-2(config)# vlan 10
    Switch-2(config-vlan)# name sales
    Switch-2(config)# vlan 20 
    Switch-2(config-vlan)# name Engineering
    Switch-2(config)# vlan 30
    Switch-2(config-vlan)# name HR
    Switch-2(config-vlan)# exit
    Switch-2> enable
    Switch-2# configure terminal
    Switch-2(config)# interface fastethernet0/1
    Switch-2(config-if)# switchport mode access
    Switch-2(config-if)# switchport access vlan 10
    Switch-2(config-if)# switchport mode access
    Switch-2(config-if)# switchport access vlan 20
    Switch-2(config-if)# switchport mode access
    Switch-2(config-if)# switchport access vlan 30
    Switch-2(config-if)# exit
    Switch-2> enable
    Switch-2# config terminal
    Switch-2(config)# interface FastEthernet0/1
    Switch-2(config-if)# switchport mode access
    Switch-2(config-if)# switchport access vlan 10
    Switch-2(config-if)# interface FastEthernet0/2
    Switch-2(config-if)# switchport mode access
    Switch-2(config-if)# switchport access vlan 20
    Switch-2(config-if)# interface FastEthernet0/3
    Switch-2(config-if)# switchport mode access
    Switch-2(config-if)# switchport access vlan 30
    Switch-2(config-if)# exit
    Switch-2> sow interfaces
    Switch-2> enable show interfaces
    Switch-2> show vlan broef
    Switch-2> enable
    Switch-2# configure terminal
    Switch-2(config)# interface FastEthernet0/3
    Switch-2(config-if)# no switchport access vlan
    Switch-2(config-if)# switchport mode trunk
    Switch-2(config-if)# switchport trunk allowed vlan 10,20,30
    Switch-2(config-if)# end
    Switch-2# write memory
    Switch-2# enable
    Switch-2# configure terminal
    Switch-2(config)# interface FastEthernet0/24
    Switch-2(config-if)# switchport mode trunk
    Switch-2(config-if)# switchport trunk allowed vlan 10,20,30
    Switch-2(config-if)# end
    Switch-2# write memory
    Switch-2> enable
    Switch-2# configure terminal
    Switch-2(config)# vlan 10
    Switch-2(config-vlan)# name Sales
    Switch-2(config-vlan)# end
    Switch-2# write memory
    Switch-2# enable
    Switch-2# configure terminal
    Switch-2(config)# interface FastEthernet0/3
    Switch-2(config-if)# no switchport access vlan
    Switch-2(config-if)# switchport mode trunk
    Switch-2(config-if)# switchport trunk allowed vlan 10,20,30
    Switch-2(config-if)# no shutdown
    Switch-2(config-if)# end
    Switch-2> enable
    Switch-2# configure terminal
    Switch-2(config)# interface FastEthernet0/4
    Switch-2(config-if)# shutdown
    Switch-2(config-if)# end
    Switch-2# enable
    Switch-2# configure terminal
    Switch-2(config)# interface FastEthernet0/3
    Switch-2(config-if)# no switchport access vlan
    Switch-2(config-if)# switchport mode trunk
    Switch-2(config-if)# switchport trunk allowed vlan 10,20,30
    Switch-2(config-if)# end
    Switch-2# write memory
    Switch-2> enable
    Switch-2# configure terminal
    Switch-2(config)# interface FastEthernet0/4
    Switch-2(config-if)# switchport mode access
    Switch-2(config-if)# switchport access vlan 30
    Switch-2(config-if)# no shutdown
    Switch-2(config-if)# end
    Switch-2# write memory
    Switch-2> enable
    Switch-2# configure terminal
    Switch-2(config)# interface FastEthernet0/5
    Switch-2(config-if)# switchport mode access
    Switch-2(config-if)# switchport access vlan 30
    Switch-2(config-if)# no shutdown
    Switch-2(config-if)# end
    Switch-2# write memory
    Switch-2> nable
    Switch-2> configure terminal
    Switch-2> no vlan 4-9
    Switch-2> no vlan 11-19
    Switch-2> no vlan 21-27
    Switch-2> end
    Switch-2# write memory
    Switch-2> onfigure terminal
    Switch-2> interface range FastEthernet0/6 - 24
    Switch-2> shutdown
    Switch-2> exit
    Switch-2> interface range GigabitEthernet0/1 - 2
    Switch-2> shutdown
    Switch-2> end
    Switch-2# write memory
    Switch-2> enable
    Switch-2# configure terminal
    Switch-2(config)# interface FastEthernet0/6
    Switch-2(config-if)# switchport mode access
    Switch-2(config-if)# switchport access vlan 30
    Switch-2(config-if)# no shutdown
    Switch-2(config-if)# end
    Switch-2# write memory
    Switch-2> enable
    Switch-2# configure terminal
    Switch-2(config)# interface range FastEthernet0/4 - 6
    Switch-2(config-if)# shutdown
    Switch-2(config-if)# end
    Switch-2# write memory
    Switch-2# enable
    Switch-2# configure terminal
    Switch-2(config)# interface range fastethernet0/4 - 24
    Switch-2(config-if)# shutdown
    Switch-2(config-if)# end
    Switch-2# write memory
    Switch-2> enable
    Switch-2# sonfig terminal
    Switch-2# config terminal
    Switch-2(config)# switchport trunk allowed vlan 10,20,30
    Switch-2> switchport mode trunk
    Switch-2> enable 
    Switch-2# scnfig terminal
    Switch-2# config terminal
    Switch-2(config)# interface fastethernet0/3
    Switch-2(config)# no switch port access vlan
    Switch-2(config-if)# switchport mode trunk
    Switch-2(config-if)# switchport allowed vlan10,20,30
    Switch-2(config)# no shut down
    Switch-2(config-if)# end
    Switch-2# write memory
    Switch-2# show interfaces
    Switch-2> enable
    Switch-2# config terminal
    Switch-2(config)# interface fastethernet0/4
    Switch-2(config-if)# no switchport access vlan
    Switch-2(config-if)# shutdown
    Switch-2(config-if)# end
    Switch-2# write memory
    Switch-2> enable
    Switch-2# configure terminal
    Switch-2(config)# interface fastethernet0/2
    Switch-2(config-if)# no switchport access vlan
    Switch-2(config-if)# switchport mode trunk
    Switch-2(config-if)# switchport trunk allowed vlan 10,20,30
    Switch-2(config-if)# end
    Switch-2# write memory
    Switch-2> enable
    Switch-2# configure terminal
    Switch-2(config)# interface FastEthernet0/5
    Switch-2(config-if)# switchport mode access
    Switch-2(config-if)# switchport access vlan 20
    Switch-2(config-if)# end
    Switch-2# enable
    Switch-2# configure terminal
    Switch-2(config)# no vlan 2
    Switch-2(config)# end
    Switch-2# write memory
    Switch-2> enable
    Switch-2# configure terminal
    Switch-2(config)# interface FastEthernet0/3
    Switch-2(config-if)# switchport trunk allowed vlan add 2
    Switch-2(config-if)# end
    Switch-2# write memory
    Switch-2> show vlan brief
    Switch-2> enable
    Switch-2# configure terminal
    Switch-2(config)# vlan 99
    Switch-2(config-vlan)# name Native
    Switch-2(config-vlan)# exit
    Switch-2(config)# interface FastEthernet0/3
    Switch-2(config-if)# switchport trunk native vlan 99
    Switch-2(config-if)# switchport trunk allowed vlan add 99
    Switch-2(config-if)# end
    Switch-2# write memory
    Switch-2# configure terminal
    Switch-2(config)# interface FastEthernet0/2
    Switch-2(config-if)# switchport trunk native vlan 99
    Switch-2(config-if)# switchport trunk allowed vlan add 99
    Switch-2(config-if)# end
    Switch-2# write memory

## Final verified state

- Passed — Create three VLANs with meaningful names for three departments.
- Passed — Assign access ports to the right VLAN on both switches.
- Passed — Trunk the inter-switch link and carry all three VLANs.
- Passed — Set a non-default native VLAN on the trunk.

Skills practiced — VLANs, 802.1Q Trunking, Access Ports, Broadcast Domains

https://www.buildthenet.io/projects/proj-pt-03-departmental-vlan
